---
name: systemic-typescript
description: Write TypeScript/JavaScript that scales from short scripts to long-running systems. Use when writing or reviewing non-trivial TS/JS, designing modules, handling errors, defining types at I/O boundaries, modeling stateful components, or refactoring code that has outgrown its original script shape. Covers tagged-union error handling, closure factories, runtime validation at boundaries, scoped resource ownership, type/function module separation, JSON wire-vs-domain shapes, and async machine-tree composition.
license: MIT
metadata:
  author: hitunes
  version: "2.0"
---

# Systemic TypeScript

A style for writing TS/JS that holds up as code crosses the boundary from *scriptic* (short-lived, single-author, throw-and-retry) into *systemic* (long-running, multi-component, must self-regulate). The practices below cost ~10% more upfront and prevent the rewrite that scripts-grown-into-systems otherwise demand.

The practices are not equal. They are grouped by how universally they apply: **Foundation** (every TS codebase, every time), **Strong defaults** (right ~90% of the time), **Situational** (matters when it matters, otherwise overhead), and **Mindset** (lenses, not rules).

## Scriptic is OK

Before anything else: a 30-line build script, a one-off data migration, a 5-line helper — these don't need this skill. Throw-and-retry is correct for code that lives for one invocation. The cost of the systemic style is real; pay it when the code's lifetime, surface area, or shared-ownership justifies it. Signals that you've crossed the line:

- Code is imported by more than one module.
- Code runs longer than one process invocation, or is part of a long-running process.
- Failures need to be communicated rather than retried by a human.
- Data crosses a serialization boundary (network, storage, IPC).
- More than one person will read or modify the code.

Two or more signals → apply the foundation practices. All signals → apply everything.

---

# Foundation

These three apply to every non-trivial TS/JS codebase, always. Skipping them creates pain that scales with the codebase, never less.

## Tagged-union errors (no throw for known failures)

### The rule

Known failures return a tagged union. `throw` is reserved for things that should crash the process: invariant violations, unreachable branches, programmer bugs.

### Why

Throwing untyped errors makes function signatures lie. A function typed `Promise<User>` looks total; callers can't tell it might fail without reading the implementation and everything it transitively calls. `catch (e)` gives you `unknown` — typos like `e.message === "cannot connect to servr"` go undetected. A `catch` block can itself throw on `e.message` if `e` is `null`/`undefined`/a `Symbol`. The pattern compounds and forces every intermediate function to either care about errors or pretend they don't exist.

### The pattern

```ts
type Result<T, E> =
  | { tag: "ok"; value: T }
  | { tag: "err"; error: E };

const ok = <T>(value: T): Result<T, never> => ({ tag: "ok", value });
const err = <E>(error: E): Result<never, E> => ({ tag: "err", error });
```

Error types are unions of objects with a `kind` discriminant — never strings, never `Error` subclasses for known errors:

```ts
type GetUserError =
  | { kind: "not-found"; id: string }
  | { kind: "network"; cause: unknown }
  | { kind: "invalid-response"; cause: unknown }
  | { kind: "unauthorized" };

async function getUser(id: string): Promise<Result<User, GetUserError>> {
  const fetched = await safeAwait(fetch(`/users/${id}`));
  if (fetched.tag === "err") return err({ kind: "network", cause: fetched.error });

  const res = fetched.value;
  if (res.status === 401) return err({ kind: "unauthorized" });
  if (res.status === 404) return err({ kind: "not-found", id });
  if (!res.ok) return err({ kind: "invalid-response", cause: res.status });

  const body = await safeAwait(res.json());
  if (body.tag === "err") return err({ kind: "invalid-response", cause: body.error });

  const parsed = User.safeParse(body.value);
  if (!parsed.success) return err({ kind: "invalid-response", cause: parsed.error });

  return ok(parsed.data);
}
```

Callers `switch` on the tag and TypeScript checks exhaustiveness:

```ts
const res = await getUser(id);
switch (res.tag) {
  case "ok": render(res.value); break;
  case "err":
    switch (res.error.kind) {
      case "not-found": showEmpty(); break;
      case "network": scheduleRetry(); break;
      case "unauthorized": redirectToLogin(); break;
      case "invalid-response": logAndReport(res.error.cause); break;
    }
}
```

Add an error kind later, every caller's switch becomes a compile error pointing at the gap.

### Boundary handling for unavoidable throws

Third-party code throws. Catch immediately, convert to a union, never let raw throws cross more than one module:

```ts
async function safeAwait<T>(p: Promise<T>): Promise<Result<T, unknown>> {
  try { return ok(await p); }
  catch (cause) { return err(cause); }
}

function safeJsonParse(s: string): Result<unknown, unknown> {
  try { return ok(JSON.parse(s)); }
  catch (cause) { return err(cause); }
}
```

### When `throw` is still correct

Throw for **bugs that should crash the process** — invariant violations, unreachable branches, programmer errors. These don't deserve recovery; they deserve to be fixed in code.

```ts
function assertNever(x: never): never {
  throw new Error(`unreachable: ${JSON.stringify(x)}`);
}

function invariant(cond: unknown, msg: string): asserts cond {
  if (!cond) throw new Error(`invariant: ${msg}`);
}
```

Rule of thumb: if the failure is something the *caller could plausibly handle*, return it. If the failure means the program is in an impossible state, throw.

### Tradeoffs

- Every fallible boundary call now reads as two lines instead of one. Code is longer.
- Hot loops that allocate `{ tag, value }` objects per call have measurable cost. Profile before applying inside tight numeric loops.
- Team adoption matters: half-converted codebases (some functions throw, some return) are worse than either pure style. Decide and convert systematically.

### Library choice

| Option | Best for |
| --- | --- |
| Hand-rolled `Result<T, E>` (above) | Small codebases, no extra deps, full control |
| `neverthrow` | Mid-size apps, idiomatic chaining, light footprint |
| `fp-ts` `Either<L, R>` | Teams already using functional patterns; `Left`/`Right` naming |
| `effect` (Effect-TS) | New projects ready to commit to an effect system; handles errors + concurrency + resources together |

Pick one, document it in CONTRIBUTING.md, never mix.

---

## Runtime validation at every boundary

### The rule

Every value crossing a boundary — network, storage, file, IPC, `postMessage`, env vars, CLI args, `JSON.parse` output — passes through a schema validator before the program operates on it. `as SomeType` on `unknown` is forbidden outside validated paths.

### Why

TypeScript types are erased at runtime. The compiler trusts your `as` casts; the network does not. A backend schema change, a stale `localStorage` write from a previous app version, a misconfigured env var — all slip past `as Type` and crash hundreds of lines later in code that has no idea where the bad data came from.

### The pattern

Examples use Zod; Valibot, Arktype, io-ts, and Effect Schema all work — pick one and stick.

```ts
import { z } from "zod";

const User = z.object({
  id: z.string().uuid(),
  email: z.string().email(),
  createdAt: z.string().datetime(),
});
type User = z.infer<typeof User>;

function parseUser(raw: unknown): Result<User, { kind: "validation"; issues: unknown }> {
  const parsed = User.safeParse(raw);
  return parsed.success ? ok(parsed.data) : err({ kind: "validation", issues: parsed.error });
}
```

### Boundary checklist

Validate at:

- HTTP request bodies and responses — both directions; do not trust your own backend.
- WebSocket / SSE messages.
- `postMessage` from workers, iframes, parent windows.
- `localStorage`, `sessionStorage`, IndexedDB reads — last week's app may have written a different shape.
- File reads (`fs.readFile`, `Blob.text()`).
- `process.env` — validate once at startup; pass a typed config object around.
- CLI argv parsing.
- Database query results if your ORM returns `any` or `unknown`.

### Env validation pattern

```ts
const Env = z.object({
  PORT: z.coerce.number().int().positive(),
  DATABASE_URL: z.string().url(),
  NODE_ENV: z.enum(["development", "test", "production"]),
});
type Env = z.infer<typeof Env>;

export const env: Env = (() => {
  const parsed = Env.safeParse(process.env);
  if (!parsed.success) {
    console.error("Invalid environment:", parsed.error.format());
    process.exit(1);
  }
  return parsed.data;
})();
```

After this, the rest of the program imports `env` and gets a fully typed object. No more `process.env.PORT!`.

### Tradeoffs

- Validation has runtime cost. High-throughput WebSocket apps may need to validate at the **edge** (gateway) and trust internal traffic, or use schema-validating codecs that compile to fast code (Effect Schema, TypeBox/AJV).
- Schemas duplicate type definitions in a sense. Most validators infer the type from the schema (`z.infer`), so the duplication is "schema is the source of truth, type is derived" — pick this direction.
- Don't validate values that originated in your own typed code. Only boundaries.

### Modern conveniences

- `satisfies` operator (TS 4.9+) lets you assert a literal matches a type *without* widening to the type, preserving narrower inference. Useful for config objects that you want to stay precisely typed.

---

## Scoped resource ownership

### The rule

The code that **creates** a resource also **closes** it. Everything else just uses it through a callback or scope. JavaScript has no destructors, so leaks are silent unless ownership is explicit.

### Why

In a script, a leaked file handle is harmless — process exits, OS reclaims everything. In a long-running system, leaks compound: "too many open files", connection pool exhaustion, memory bloat from never-removed event listeners, ghost subscriptions firing on unmounted components, timers running long after their use was forgotten.

### The pattern (manual)

A `withX` higher-order function takes the callback that uses the resource and guarantees cleanup, regardless of success or failure:

```ts
async function withWriteStream<T>(
  path: string,
  fn: (s: fs.WriteStream) => Promise<T>,
): Promise<Result<T, { kind: "io"; cause: unknown }>> {
  let stream: fs.WriteStream;
  try { stream = fs.createWriteStream(path); }
  catch (cause) { return err({ kind: "io", cause }); }

  try { return ok(await fn(stream)); }
  catch (cause) { return err({ kind: "io", cause }); }
  finally {
    await new Promise<void>((resolve) => stream.end(() => resolve()));
  }
}

// Usage — caller cannot forget to close
await withWriteStream("out.csv", async (s) => {
  for (const row of rows) s.write(serialize(row));
});
```

### The pattern (modern — TC39 explicit resource management)

`using` declarations (Stage 3, supported in TS 5.2+ and Node 22+) auto-close at scope exit. The resource must implement `[Symbol.dispose]` (sync) or `[Symbol.asyncDispose]` (async):

```ts
function openTempFile(path: string) {
  const handle = fs.openSync(path, "w");
  return {
    handle,
    write: (data: string) => fs.writeSync(handle, data),
    [Symbol.dispose]: () => fs.closeSync(handle),
  };
}

{
  using file = openTempFile("scratch.txt");
  file.write("hello");
} // file closed automatically here, even if the block threw
```

Use `using` for new code where the runtime supports it; `withX` callbacks remain correct everywhere else and compose better for async/parallel work.

### Apply to

- File handles, sockets, DB connections, transactions.
- Event listeners (`addEventListener` → `removeEventListener`). Subscription factories should return an `unsubscribe` function.
- Observables, EventEmitters, store subscribers outside React.
- `AbortController` for long-running fetches.
- `setTimeout` / `setInterval` IDs.
- Worker threads, child processes.
- Browser observers: `IntersectionObserver`, `ResizeObserver`, `MutationObserver`, `MediaStream`, audio nodes.

### React mirror

`useEffect`'s return value **is** the destructor. Every subscription, timer, listener, or observer set up inside `useEffect` must be torn down in the returned cleanup. If an effect doesn't return cleanup but registers anything outlasting the render, it leaks.

### Tradeoffs

- `withX` HOFs nest awkwardly: `withDB(async (db) => withTx(db, async (tx) => withLock(tx, async (lock) => ...)))`. Composition libraries (`Effect.scoped`, fp-ts `Resource`) handle this; hand-rolled gets noisy past 2–3 levels.
- `using` is great but the ecosystem (libraries exposing `Symbol.dispose`) is still catching up. Audit your deps.

---

# Strong defaults

These are right ~90% of the time. The remaining 10% is real — don't fight your codebase if it already does something different and the divergence is small.

## Closure factories over classes

### The rule

Default to factory functions returning method objects: `const makeThing = (...) => ({ ... })`. Reach for `class` for: actor-like long-lived components, value objects with computed behavior, types the runtime requires to be classes (Error subclasses, Web Components).

### Why

Class methods are unbound by default. `const f = obj.method; f()` throws `TypeError`. This breaks every callback pattern: event handlers, `setTimeout`, `Promise.then`, array `.map`, store subscribers. Workarounds (arrow methods, `bind` in constructor) exist but add friction and inconsistency.

Class instances also don't serialize cleanly: `JSON.stringify(instance)` drops the prototype, so the other side gets data with no methods. Restoring requires hand-written deserializers that go stale.

Closures sidestep both issues. They also express layered lifetimes naturally — a sub-factory that captures parent state lives only while the parent does.

### The pattern

```ts
const makeCounter = (initial = 0) => {
  let n = initial;
  return {
    increment: () => { n += 1; },
    reset: () => { n = initial; },
    get value() { return n; },
  };
};
type Counter = ReturnType<typeof makeCounter>;

const c = makeCounter();
const inc = c.increment;
inc(); // works — `n` is captured
```

`type Counter = ReturnType<typeof makeCounter>` derives the interface from the implementation, so the type cannot drift.

Composition replaces inheritance via spread:

```ts
const makeCounterWithHistory = (initial = 0) => {
  const base = makeCounter(initial);
  const history: number[] = [initial];
  return {
    ...base,
    increment: () => { base.increment(); history.push(base.value); },
    reset: () => { base.reset(); history.push(base.value); },
    get history() { return [...history]; },
  };
};
```

### When class is correct

- **Actor-like long-lived components** — services, workers, daemons with their own lifecycle. The `this` binding survives long enough that callback patterns aren't an issue.
- **Value objects with computed behavior** — `Money`, `Distance`, `Duration` types with `.add()`, `.compare()`, `.format()`. Small, immutable, well-bounded.
- **Runtime-required classes** — custom `Error` subclasses (for `instanceof` against framework filters), Web Components, some ORM entities.
- **Hard private fields** — `#field` for runtime privacy. Closure `let`s give logical privacy without enforcement.

Avoid inheritance with `super` chains. Composition + tagged unions for polymorphism cover everything inheritance solves, without the layered lifecycle issues.

### Tradeoffs

- Closures have higher memory overhead per instance (each instance carries its own copies of method references), though V8 optimizes hidden classes for repeated closure shapes.
- Stack traces for anonymous arrow methods are uglier than named class methods. Name your inner functions when they're load-bearing.
- No `instanceof` — but tagged unions handle this better anyway.

---

## Type/function module split

### The rule

Domain types live in dedicated `types.ts` files (or `types/` directories). Function modules import from `types.ts` files. Function modules **never** import each other bidirectionally.

### Why

Two domains, A and B, each with types and functions, frequently end up importing each other:

```
A/index.ts → B/index.ts (for B's types)
B/index.ts → A/index.ts (for A's types)
```

Now there's a cycle. ES module / Node cycles silently return partial copies — one of the `import`s gets undefined exports, leading to `undefined` properties at runtime, often after a refactor that worked yesterday.

### The pattern

```
src/
  user/
    types.ts         // User, UserId, UserError
    repo.ts          // imports user/types, db/types
    service.ts      // imports user/types, user/repo
  order/
    types.ts         // Order, OrderId
    service.ts      // imports order/types, user/types
  shared/
    types.ts         // cross-domain: Money, Currency, Timestamp
```

Rules:

- `types.ts` files have no side effects, no imports of non-type modules.
- Function modules can freely depend on any `types.ts`.
- Function modules import other function modules only when one is strictly above the other in dependency order; never bidirectional.

For larger codebases where domains share many compositions, promote shared types to a `shared/types.ts` that aggregates per-domain type modules — function modules then depend on the aggregate.

### Branded types for IDs

When types are nominally distinct strings (`UserId`, `OrderId`), use branded types:

```ts
type Brand<T, B> = T & { readonly __brand: B };
type UserId = Brand<string, "UserId">;
type OrderId = Brand<string, "OrderId">;

const UserId = (s: string): UserId => s as UserId;
```

No runtime cost; the compiler prevents passing an `OrderId` where a `UserId` is expected.

### Side benefit

The `import type` vs `import` debate evaporates. Type-only modules are erased at compile time; runtime-bearing imports come only from function modules.

### Tradeoffs

- Splitting types out adds files. For a 100-line domain, co-locating is fine.
- The discipline requires team buy-in. One contributor importing functions bidirectionally undoes the property.
- Some patterns (factory returning a class that implements an interface defined in the same domain) are awkward to split; usually the right move is to expose the type via `ReturnType<typeof factory>` and skip the standalone interface.

---

# Situational

These matter when they matter. If your work doesn't touch them, skip — applying them everywhere is noise.

## JSON: wire shape vs domain shape

### When to care

You serialize objects across the network or to storage; your objects contain `Date`, `Map`, `Set`, `BigInt`, `undefined`, `NaN`, or methods.

### What JSON silently does

| Input | Output |
| --- | --- |
| `undefined` (as object value) | omitted |
| `undefined` (in array) | `null` |
| `Function`, `Symbol` | omitted |
| `NaN`, `Infinity`, `-Infinity` | `null` |
| `Map`, `Set`, `WeakMap`, `WeakSet`, `WeakRef` | `{}` |
| `Date` | ISO string (one-way; `JSON.parse` doesn't reverse it) |
| `RegExp` | `{}` |
| `BigInt` | **throws** |
| class instances with methods | data fields only; methods gone |

### The pattern

Define wire shape (serialized) and domain shape (operated on) separately. Translate at the boundary; validate on the way in.

```ts
const WireOrder = z.object({
  id: z.string().uuid(),
  placedAt: z.string().datetime(),
  amountCents: z.number().int(),
});

type Order = {
  id: string;
  placedAt: Date;
  amount: Money;
};

const toDomain = (w: z.infer<typeof WireOrder>): Order => ({
  id: w.id,
  placedAt: new Date(w.placedAt),
  amount: { cents: w.amountCents, currency: "USD" },
});

const toWire = (o: Order): z.infer<typeof WireOrder> => ({
  id: o.id,
  placedAt: o.placedAt.toISOString(),
  amountCents: o.amount.cents,
});
```

The split also helps versioning: wire shape stays stable across releases; domain shape can evolve.

### Don't use `structuredClone` as a serializer

`structuredClone` handles more types (Maps, Sets, Dates, typed arrays) but produces an in-memory copy, not a wire-serializable string. Use it for deep copies *within* one runtime; use JSON or a richer format (CBOR, MessagePack) for the wire.

---

## Async machines for stateful work

### When to care

You're building something that survives more than one function call and reacts to multiple kinds of inputs: a service, a worker, a WebSocket connection, a file watcher, a React component with correlated state.

### The pattern

Three pieces:

1. **State** — a tagged union enumerating the legal states.
2. **Message** — a tagged union enumerating possible inputs.
3. **Transition** — a pure function `(state, msg) => nextState`. Side effects (network, timers) live outside.

```ts
type FetchState =
  | { tag: "idle" }
  | { tag: "loading"; id: string; controller: AbortController }
  | { tag: "ok"; value: User; fetchedAt: number }
  | { tag: "err"; error: GetUserError; failedAt: number };

type FetchMsg =
  | { tag: "fetch"; id: string }
  | { tag: "result"; for: string; res: Result<User, GetUserError> }
  | { tag: "cancel" };

function transition(state: FetchState, msg: FetchMsg): FetchState {
  switch (msg.tag) {
    case "fetch": {
      if (state.tag === "loading") state.controller.abort();
      return { tag: "loading", id: msg.id, controller: new AbortController() };
    }
    case "result": {
      if (state.tag !== "loading" || state.id !== msg.for) return state;
      return msg.res.tag === "ok"
        ? { tag: "ok", value: msg.res.value, fetchedAt: Date.now() }
        : { tag: "err", error: msg.res.error, failedAt: Date.now() };
    }
    case "cancel": {
      if (state.tag === "loading") state.controller.abort();
      return { tag: "idle" };
    }
  }
}
```

### Effects: keep them out of `transition`

`transition` stays pure (no I/O, no timers, no logging). Effects run separately, keyed off the new state:

```ts
function runEffects(prev: FetchState, next: FetchState, dispatch: (m: FetchMsg) => void) {
  if (next.tag === "loading" && (prev.tag !== "loading" || prev.id !== next.id)) {
    fetch(`/users/${next.id}`, { signal: next.controller.signal })
      .then(toResult)
      .then((res) => dispatch({ tag: "result", for: next.id, res }));
  }
}
```

This split makes the machine testable (feed messages, assert states — no mocks) and effects separately testable (assert which effects fire when state transitions).

### React glue

`useReducer<State, Msg>` is the transition function; effects go in `useEffect` keyed off state tags:

```ts
const [state, dispatch] = useReducer(transition, { tag: "idle" } as FetchState);

useEffect(() => {
  if (state.tag !== "loading") return;
  const { id, controller } = state;
  fetch(`/users/${id}`, { signal: controller.signal })
    .then(toResult)
    .then((res) => dispatch({ tag: "result", for: id, res }));
  return () => controller.abort();
}, [state]);
```

### When the pattern doesn't fit

The state-union form works for finite-state behaviors (loading, idle, error). For *open-ended* state — a chat list growing without bound, a tree of arbitrary depth — the union-of-states framing doesn't map cleanly. Use list/tree data structures with reducer-style updates, but don't force every state into a tag.

### Tradeoffs

- For one-piece-of-state components, `useReducer` is overkill. Threshold: ~3 correlated state pieces or any state with non-trivial transitions.
- Pure transitions plus effect dispatchers add ceremony. Libraries (`xstate`, `effect-ts`, `redux-toolkit`) absorb the ceremony; hand-rolled is fine for small machines.

---

## String costs (data-pipeline territory)

### When to care

You process gigabytes of text, build large in-memory caches keyed by strings, or use `JSON.stringify`/`JSON.parse` as a deep-copy primitive on hot paths.

### What to know

Strings are pass-by-copy semantically; V8 interning helps but breaks on any modification. A single V8 string is capped near 1 GB. A million 60-byte strings is ~60 MB before you do anything with them.

### Practical takeaways

- Deep-copy with `structuredClone(x)`, not `JSON.parse(JSON.stringify(x))`. Faster, handles more types, doesn't drop fields silently.
- Composite keys: use `Map<K, V>` with stable IDs; don't build keys via string concatenation when you can use tuple-keyed structures.
- For large JSON: use streaming parsers (`stream-json`, `clarinet`) instead of `JSON.parse` on multi-MB strings.
- Brand IDs as primitives (`type UserId = string & { __brand: "UserId" }`) when you need string semantics with type safety; otherwise model entities as objects.

If your work is normal app development, this is mostly a footnote — `structuredClone` is the main practical takeaway.

---

# Mindset

Lenses for thinking about systemic code. Not rules; not patterns; ways of seeing.

## Robustness costs something

Every retry, every type-narrowing branch, every supervisor process is paid for in **time** (waiting), **option space** (narrowed types remove possibilities), or **agents** (extra processes, watchdogs). Robustness does not bubble up: every layer earns its own. A robust app on a non-robust OS is still fragile. When asked to "make this robust," ask: which layer? what's the currency?

## Convergence over fragmentation

Prefer one powerful tool with a unified interface over many "do one thing" tools that force constant context switching. The type system is one such tool — push rules into it rather than spreading them across linters, doc comments, and runtime assertions. `Result` unifies "did it work" + "what went wrong"; resist splitting into a boolean flag + a separate error variable + a doc comment.

## Continuous refactoring beats deferred debt

Complexity grows with features. *Complication* is the gap between current complexity and how the code is organized. When a new requirement makes the existing organization conflict (two responsibilities in one module, two domains coupled by one function), refactor at the moment of conflict — not "later." Deferring lets the next ten features pile on, after which the refactor becomes a rewrite.

## Inherent complexity vs accidental complication

- **Complexity** is inherent to the domain. A scheduling system that handles timezones, holidays, and resource conflicts is irreducibly complex.
- **Complication** is accidental — bad organization, missing abstractions, premature abstractions, idioms that don't scale.

The job is to reduce complication while accepting complexity. Dismissing inherent complexity as "this is too complicated, simplify it" leads to broken simplifications that drop necessary cases.

## Name things to claim the headspace they need

Generic names (`Manager`, `Helper`, `Service`, `Controller`, `UserControllerFactoryWrapper`) collapse under their own ambiguity — when everything is a `Manager`, nothing is. A load-bearing concept earns a novel, distinctive name; an incidental thing earns a short descriptive one. `i` in a loop is correct. `UserControllerFactoryWrapper` is a smell — the name is doing work the abstraction failed to do.

---

# Anti-patterns to flag in review

Derived from the practices above. Scan for these:

- `throw new Error("...")` for an expected failure mode (network down, not found, invalid input) → return a tagged union.
- `catch (e) { /* swallow */ }` or `catch (e) { console.log(e); }` → handle each known kind, rethrow only if truly unknown.
- `catch (e: any)` or `catch (e) { e.message ... }` without checking shape → `e` is `unknown`; narrow.
- `as SomeType` on `unknown` (`JSON.parse(x) as User`, `event.data as Msg`, `process.env.PORT!`) → add a validator.
- `class Foo { method() { this.x } }` where `method` is passed as a callback → rewrite as `makeFoo` closure or arrow-bind.
- Resource opened in one function, closed in another → wrap in `withX` or use `using`.
- Mutual imports between two domain modules → extract shared types.
- `JSON.parse(JSON.stringify(x))` for deep-copying → `structuredClone(x)`.
- `JSON.stringify` on objects containing `Date`, `Map`, `Set`, `BigInt` → define wire shape explicitly.
- More than three `useState` hooks in one React component with interacting fields → `useReducer<State, Msg>` with a tagged union.
- `setTimeout`, `setInterval`, `addEventListener`, observer setup with no matching cleanup → add cleanup; in React, return it from `useEffect`.
- `any` outside of one-line escape hatches with `eslint-disable` and a comment → use `unknown` and narrow.
- Error types as strings (`if (err.message === "not found")`) → tagged unions with `kind` discriminants.
- `Promise<User | null>` for "not found" → `Promise<Result<User, ...>>` with named error kinds.

---

# Decision flowcharts

### Where should this error go?

1. Caller can reasonably react (retry, fallback, message user) → **return** as a tagged union variant.
2. Failure means the program is in an impossible state → **throw**; treat as a crash.
3. Third-party throw I can't avoid → **catch at the boundary**, convert to a union variant.

### Class or closure?

1. Long-lived actor with its own lifecycle (service, worker, daemon)? → class is fine.
2. Small immutable value object with behavior (Money, Distance)? → class is fine.
3. Runtime-required interface (Error subclass, Web Component)? → small class at the boundary.
4. Otherwise? → closure factory.

### Do I need a validator here?

1. Value originated in my own typed code → no.
2. Value crossed any boundary → yes.
3. Value round-tripped through a string I wrote 10 lines up → yes (the round trip is a boundary).

### Should this be a machine?

1. State survives a function call?
2. Reacts to multiple kinds of inputs (events, messages, ticks)?
3. Could be in more than two states?
4. Owns resources that need cleanup?

Two or more "yes" → model as a machine. Open-ended state (lists, trees) → use reducer-style updates but don't force every shape into a state tag.

---

# Worked example

A user-fetching service with caching, cancellation, and a TTL invalidator that runs alongside.

**Before — scriptic**

```ts
const cache = new Map<string, any>();

export class UserService {
  async getUser(id: string): Promise<User> {
    if (cache.has(id)) return cache.get(id);
    const res = await fetch(`/users/${id}`);
    if (!res.ok) throw new Error("failed");
    const user = (await res.json()) as User;
    cache.set(id, user);
    return user;
  }
}
```

Problems: throws untyped error; `as User` lies; module-level cache with no lifecycle; no cancellation; no TTL.

**After — systemic**

Shared utilities (one-time, in `shared/`):

```ts
// shared/result.ts
export type Result<T, E> = { tag: "ok"; value: T } | { tag: "err"; error: E };
export const ok = <T>(value: T): Result<T, never> => ({ tag: "ok", value });
export const err = <E>(error: E): Result<never, E> => ({ tag: "err", error });

// shared/safe.ts
export const safeAwait = async <T>(p: Promise<T>): Promise<Result<T, unknown>> => {
  try { return ok(await p); } catch (cause) { return err(cause); }
};
```

Types:

```ts
// user/types.ts
import { z } from "zod";

export const User = z.object({
  id: z.string().uuid(),
  email: z.string().email(),
});
export type User = z.infer<typeof User>;

export type GetUserError =
  | { kind: "not-found"; id: string }
  | { kind: "network"; cause: unknown }
  | { kind: "invalid-response"; cause: unknown };
```

Service (closure factory with lifecycle, scoped TTL sweeper, `Symbol.dispose` so callers can use `using`):

```ts
// user/service.ts
import { User, type GetUserError } from "./types";
import { ok, err, type Result } from "../shared/result";
import { safeAwait } from "../shared/safe";

type CacheEntry = { value: User; expiresAt: number };

export const makeUserService = (opts: {
  signal?: AbortSignal;
  ttlMs?: number;
} = {}) => {
  const ttlMs = opts.ttlMs ?? 60_000;
  const cache = new Map<string, CacheEntry>();
  const sweeper = setInterval(() => {
    const now = Date.now();
    for (const [id, entry] of cache) {
      if (entry.expiresAt <= now) cache.delete(id);
    }
  }, ttlMs).unref?.();

  const getUser = async (id: string): Promise<Result<User, GetUserError>> => {
    const cached = cache.get(id);
    if (cached && cached.expiresAt > Date.now()) return ok(cached.value);

    const fetched = await safeAwait(fetch(`/users/${id}`, { signal: opts.signal }));
    if (fetched.tag === "err") return err({ kind: "network", cause: fetched.error });

    const res = fetched.value;
    if (res.status === 404) return err({ kind: "not-found", id });
    if (!res.ok) return err({ kind: "invalid-response", cause: res.status });

    const body = await safeAwait(res.json());
    if (body.tag === "err") return err({ kind: "invalid-response", cause: body.error });

    const parsed = User.safeParse(body.value);
    if (!parsed.success) return err({ kind: "invalid-response", cause: parsed.error });

    cache.set(id, { value: parsed.data, expiresAt: Date.now() + ttlMs });
    return ok(parsed.data);
  };

  const dispose = () => {
    clearInterval(sweeper as unknown as number);
    cache.clear();
  };

  return {
    getUser,
    dispose,
    [Symbol.dispose]: dispose,
  };
};

export type UserService = ReturnType<typeof makeUserService>;
```

Usage with `using`:

```ts
{
  using service = makeUserService({ ttlMs: 30_000 });
  const result = await service.getUser(id);
  // ...
} // sweeper cleared, cache emptied, automatically
```

What this demonstrates:

- Errors typed and exhaustive; runtime validation guards against schema drift.
- Cache and TTL sweeper lifetimes scoped to the service instance — no module-level state.
- Cancellation via `AbortSignal`.
- `Symbol.dispose` for `using` declarations; explicit `dispose` for callers on older runtimes.
- Types separated from functions (`./types`); `import type` for type-only.
- Service reads top-to-bottom as a linear pipeline.

---

# Sharing / installation

This skill is a single self-contained directory:

```
~/.claude/skills/systemic-typescript/
└── SKILL.md
```

**On another machine.** Copy the directory to `~/.claude/skills/systemic-typescript/`. Claude Code auto-discovers it on next launch.

**As a plugin via marketplace.**
```
/plugin marketplace add <owner>/<repo>
/plugin install systemic-typescript@systemic-typescript-marketplace
```

**Project-scoped.** Drop into `<project>/.claude/skills/systemic-typescript/` to apply only inside that repo.

License: MIT.
