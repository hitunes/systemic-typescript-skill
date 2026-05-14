---
name: systemic-typescript
description: Write TypeScript/JavaScript that scales from short scripts to long-running systems. Apply throwless error handling (tagged unions), closure-over-class factories, runtime validation at boundaries, owner/operator resource ownership, and async-machine-tree composition. Use when writing or reviewing non-trivial TS/JS, designing modules, handling errors, defining types at I/O boundaries, modeling stateful components, or refactoring code that has started to outgrow its original "script" shape.
license: MIT
metadata:
  author: hitunes
  version: "1.1"
---

# Systemic TypeScript

A style for writing TS/JS that holds up as code crosses the boundary from **scriptic** (short-lived, single-author, throw-and-retry) into **systemic** (long-running, multi-component, must self-regulate). The patterns below cost little when applied early and prevent painful rewrites when scope grows.

## Provenance

This skill is a **synthesis**. The principles are sourced from external essays; the structure, code samples, and surrounding glue are mine. Where the skill **extends** the source (specific reducer shapes, `assertNever`/`invariant` helpers, certain anti-patterns), it is flagged inline with **(synthesis)**. Where it **simplifies** a nuanced source point, it is flagged with **(simplified — source has nuance)**.

## Mental model: scriptic vs systemic

- **Scriptic** code is a sequence of steps with a single happy path. Errors get thrown and retried by a human re-running the script. Lifetime is bounded by one invocation. Examples: a build script, a one-off data migration, a glue function inside a larger program.
- **Systemic** code is a network of components with their own lifetimes, communicating via typed messages, with boundaries (network, storage, IPC, user input) that the code itself must police. Examples: a server, a long-running worker, a stateful UI app, a CLI daemon, a library used by others.

The trap: code starts scriptic and accretes systemic responsibilities silently. The day someone notices, the rewrite is expensive because every assumption (throws everywhere, `as Type` casts, classes with `this`, resources opened anywhere) is load-bearing. The cure: write scriptic code in a *systemic style* from the start. The systemic style costs ~10% more upfront and removes the rewrite entirely.

## When to invoke this skill

Apply when:

- Writing new TS/JS modules beyond a few dozen lines.
- Reviewing PRs in TS/JS codebases.
- Handling errors across module / network / storage / worker boundaries.
- Designing types that cross serialization (HTTP, postMessage, IPC, persistence).
- Modeling long-lived state (services, daemons, workers, React components with side effects).
- Refactoring code that throws ad-hoc, uses classes for stateful objects, or `as Type`-casts unknown input.

Skip for: one-off bash-replacement scripts, 5-line helpers, prototypes you will throw away within hours.

---

## Principle 1 — Throwless pact: return tagged unions for known errors

### The rule

Never `throw` for known failure modes. Return a tagged union; let TypeScript exhaustiveness-check the caller. `throw` is reserved for **unknown** failures (bugs, third-party code misbehaving, invariants you genuinely don't expect to break).

### Why throwing fails at scale

1. **The signature lies.** A function typed `Promise<User>` looks total. Callers can't tell from the type whether it can fail or how. They have to read the implementation — and every implementation it transitively calls.
2. **`catch (e)` is typed `unknown`.** TypeScript cannot narrow it. `e.message` may not exist; `e` may be `null`, `undefined`, a `Symbol`, a `BigInt`, or any random thrown value. Typos in `e.message === "cannot connect to servr"` go undetected forever.
3. **`catch` blocks themselves can throw.** Touching `e.message` on a non-Error throws `TypeError`. Now you need a `try` inside the `catch`. The pattern compounds.
4. **Throws blur timing.** Where did this fail? At which `await`? The caller has no idea without a stack trace, and stack traces lie across `async` boundaries.
5. **Throws couple to control flow.** A `throw` deep in a call tree forces every intermediate function to either care about it or pretend it doesn't exist. There's no way to say "this layer doesn't handle errors; pass them up" except by not catching, which is exactly the silent-propagation problem.

### The pattern

Define a `Result` type. Use a discriminant tag (commonly `tag`, `_tag`, `kind`, or `type`). Be consistent within a codebase.

> The canonical functional form is `Either<L, R>` (from `fp-ts`) with `Left`/`Right` variants. The `Result<T, E>` form below with `tag: "ok"/"err"` is an equivalent shape using plain TS — pick whichever your codebase already leans toward. `neverthrow`, `effect/Either`, `ts-results`, and `Either` all encode the same idea.

```ts
type Result<T, E> =
  | { tag: "ok"; value: T }
  | { tag: "err"; error: E };

const ok = <T>(value: T): Result<T, never> => ({ tag: "ok", value });
const err = <E>(error: E): Result<never, E> => ({ tag: "err", error });
```

Define error types as **unions of objects with a `kind` discriminant**, never as strings or `Error` subclasses. The discriminant must be a string literal so TypeScript can narrow on it.

```ts
type GetUserError =
  | { kind: "not-found"; id: string }
  | { kind: "network"; cause: unknown }
  | { kind: "invalid-response"; cause: unknown }
  | { kind: "unauthorized" };

async function getUser(id: string): Promise<Result<User, GetUserError>> {
  let res: Response;
  try {
    res = await fetch(`/users/${id}`);
  } catch (cause) {
    return err({ kind: "network", cause });
  }
  if (res.status === 401) return err({ kind: "unauthorized" });
  if (res.status === 404) return err({ kind: "not-found", id });
  if (!res.ok) return err({ kind: "invalid-response", cause: res.status });

  const body: unknown = await res.json().catch((c) => ({ __jsonError: c }));
  if (body && typeof body === "object" && "__jsonError" in body) {
    return err({ kind: "invalid-response", cause: body.__jsonError });
  }
  const parsed = User.safeParse(body);
  if (!parsed.success) return err({ kind: "invalid-response", cause: parsed.error });

  return ok(parsed.data);
}
```

### Caller pattern: exhaustive `switch`

```ts
const res = await getUser(id);
switch (res.tag) {
  case "ok":
    render(res.value);
    break;
  case "err":
    switch (res.error.kind) {
      case "not-found": showEmpty(); break;
      case "network": scheduleRetry(); break;
      case "unauthorized": redirectToLogin(); break;
      case "invalid-response": logAndReport(res.error.cause); break;
      // No default needed; TS errors if a kind is missed.
    }
    break;
}
```

If you add a new error kind later, every caller's `switch` becomes a compile error pointing at the missing case. That's the win.

### Boundary handling for unavoidable throws

Third-party code throws. Catch at the boundary, convert immediately. Never let raw `throw`s cross more than one module.

```ts
function safeJsonParse(s: string): Result<unknown, { kind: "json-parse"; cause: unknown }> {
  try { return ok(JSON.parse(s)); }
  catch (cause) { return err({ kind: "json-parse", cause }); }
}

async function safeAwait<T>(p: Promise<T>): Promise<Result<T, { kind: "rejected"; cause: unknown }>> {
  try { return ok(await p); }
  catch (cause) { return err({ kind: "rejected", cause }); }
}
```

### When throwing is correct **(synthesis)**

> The strict position from the source material: **only unknown errors may be thrown**, everything else returns. The expansion below is a pragmatic extension for codebases that already use `assertNever`-style invariant assertions. To follow the strict position, skip this subsection and treat all programmer errors as unrecoverable crashes via your runtime's default behavior.

For codebases that lean on assertion helpers: throw for **true invariant violations** — bugs that should crash the process and be fixed in code. Examples: `throw new Error("unreachable")` after exhaustive `switch`, `assertNever(x: never)`. These say "this codepath is reached only if the program is broken." Operations should fail before they corrupt state.

Helpers commonly used for this:

```ts
function assertNever(x: never): never {
  throw new Error(`unreachable: ${JSON.stringify(x)}`);
}

function invariant(cond: unknown, msg: string): asserts cond {
  if (!cond) throw new Error(`invariant: ${msg}`);
}
```

### Libraries

`neverthrow`, `fp-ts/Either`, `effect/Either`, `ts-results` all encode this. The shape — discriminated union, exhaustive switching — matters more than the library. A 30-line hand-rolled `Result` is fine.

---

## Principle 2 — Closure over class

### The rule

Default to factory functions that return objects of methods (`const makeThing = (...) => ({ ... })`). Reach for `class` only when you need: `instanceof` checks, inheritance with `super`, interop with a class-expecting API (rare), or genuine private fields (`#field` with the runtime guarantees).

### Why classes hurt at scale

1. **Unbound methods.** Class methods are unbound by default. `const f = obj.method; f()` throws `TypeError` because `this` is `undefined`. This breaks every callback pattern: event handlers, `setTimeout`, `Promise.then`, array `.map`, Redux selectors, Zustand subscribers.
2. **Serialization is broken.** `JSON.stringify(classInstance)` drops the prototype. The other side gets a plain object with the data but none of the methods. Restoring it requires hand-written deserializers that go stale.
3. **Layered lifetimes don't fit.** A `Page` that owns a `Modal` whose lifetime is shorter than the `Page`'s is awkward in class form (when does the `Modal` get destroyed? you don't have destructors). Closures express this trivially: the inner closure exists while the outer scope holds a reference, dies when it doesn't.
4. **Inheritance encourages multi-dimension organization.** Two subclasses of one base force every new responsibility to pick *one* class to live in. Composition with closures lets behavior come from many sources.

### The pattern

```ts
// Class form — broken when method is detached
class Counter {
  private n = 0;
  increment() { this.n += 1; }
  get value() { return this.n; }
}
const c = new Counter();
const inc = c.increment;
inc(); // TypeError: Cannot read 'n' of undefined

// Closure form — methods stay bound to captured state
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
inc(); // works — `n` is captured in closure
```

`type Counter = ReturnType<typeof makeCounter>` derives the interface from the implementation, so the type cannot drift from the code.

### Composition replaces inheritance

```ts
// Layered behavior: counter + history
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

### Layered lifetimes — sub-factories

When an object owns shorter-lived sub-objects, expose a sub-factory.

```ts
const makeSession = (userId: string) => {
  const sessionId = crypto.randomUUID();
  const startedAt = Date.now();

  const makeTransaction = (kind: "read" | "write") => {
    const txId = crypto.randomUUID();
    let committed = false;
    return {
      txId,
      kind,
      commit: () => { committed = true; },
      get isCommitted() { return committed; },
    };
  };

  return {
    sessionId,
    userId,
    startedAt,
    openTransaction: makeTransaction,
  };
};
```

Transactions exist while the session does; closing the session drops all references; GC reclaims everything.

### When a class is genuinely correct

The source's stance, narrowly: **classes are appropriate only for actors** — long-running, concurrent entities that act on behalf of someone (services, daemons, workers). And even for actors, **avoid inheritance**: composition handles method-sharing; tagged unions handle polymorphism.

Pragmatic extensions **(synthesis)** — situations where a small class is the lowest-friction choice even though closures could express the same:

- Implementing an interface the runtime *requires* to be a class: custom `Error` subclasses (for `instanceof` against framework error filters), Web Components (`extends HTMLElement`), some ORMs.
- `#privateField` for hard runtime privacy (closure `let`s already give logical privacy; `#` adds runtime enforcement).
- `instanceof` checks against third-party throws at a boundary — though mapping to a tagged union immediately afterward is usually cleaner.

In all these cases, the class should be small, sit at the boundary, and never grow inheritance. The rest of the codebase should be closures.

---

## Principle 3 — Runtime type validation at every boundary

### The rule

Any value crossing a boundary — network, storage, file, IPC, `postMessage`, environment variables, CLI args, `JSON.parse` output, user input — passes through a validator before the program operates on it. `as SomeType` on `unknown` is forbidden outside of validated paths.

### Why this is non-negotiable

TypeScript types are **erased** at runtime. The compiler trusts your `as` casts; the network does not. A schema change on a backend you don't control, a stale localStorage write from yesterday's app version, a typo in a config file — all of these slip past `as Type` and cause crashes hundreds of lines later, in code that has no idea where the bad data came from.

### The pattern

Pick a validator library: `zod`, `valibot`, `arktype`, `io-ts`. The choice doesn't matter much; consistency does. Examples below use Zod-style API; translate freely.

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

- **HTTP request bodies and responses** (both directions; do not trust your own backend).
- **WebSocket / SSE messages.**
- **`postMessage` from workers, iframes, parent windows.**
- **`localStorage`, `sessionStorage`, IndexedDB reads.** Last week's app version may have written a different shape.
- **File reads** (`fs.readFile`, `Blob.text()`).
- **`process.env` access.** Validate once at startup; pass the typed config object around. No `process.env.PORT` scattered through the codebase.
- **CLI argv parsing.**
- **Database query results** if your ORM returns `any` or `unknown`.

### Pair with Principle 1

Validation failures **return** a tagged union, they don't throw. Combine `safeParse` with `Result`:

```ts
async function fetchUser(id: string): Promise<Result<User, GetUserError>> {
  const res = await safeAwait(fetch(`/users/${id}`));
  if (res.tag === "err") return err({ kind: "network", cause: res.error.cause });
  if (!res.value.ok) return err({ kind: "invalid-response", cause: res.value.status });

  const body = await safeAwait(res.value.json());
  if (body.tag === "err") return err({ kind: "invalid-response", cause: body.error.cause });

  const parsed = User.safeParse(body.value);
  if (!parsed.success) return err({ kind: "invalid-response", cause: parsed.error });
  return ok(parsed.data);
}
```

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
    process.exit(1); // boundary; legitimate to fail-fast at startup
  }
  return parsed.data;
})();
```

After this, the rest of the program imports `env` and gets a fully typed object. No more `process.env.PORT!` with non-null assertions.

---

## Principle 4 — Owner / operator split for resource lifetimes

### The rule

JavaScript has no destructors. Resources (file handles, sockets, DB connections, subscriptions, timers, AbortControllers) leak unless someone explicitly closes them. The fix: the code that **creates** a resource also **closes** it; everything else just operates on it through a callback.

### Why this matters

In a script, a leaked file handle is no big deal — the process exits and the OS reclaims everything. In a long-running system, leaks compound: "too many open files", connection-pool exhaustion, memory bloat from never-removed listeners, ghost subscriptions firing on dead components.

### The pattern: `withX` higher-order functions

```ts
async function withWriteStream<T>(
  path: string,
  fn: (s: fs.WriteStream) => Promise<T>,
): Promise<Result<T, { kind: "io"; cause: unknown }>> {
  let stream: fs.WriteStream;
  try {
    stream = fs.createWriteStream(path);
  } catch (cause) {
    return err({ kind: "io", cause });
  }
  try {
    const result = await fn(stream);
    return ok(result);
  } catch (cause) {
    return err({ kind: "io", cause });
  } finally {
    await new Promise<void>((resolve) => stream.end(() => resolve()));
  }
}

// Usage
const result = await withWriteStream("out.csv", async (s) => {
  for (const row of rows) s.write(serialize(row));
});
```

The caller cannot forget to close the stream because it was never their responsibility.

### Apply to

- File handles, sockets, DB connections, transactions.
- Event listeners: `addEventListener` → `removeEventListener`. Pattern: return an `unsubscribe` function from any subscription factory.
- Observables / EventEmitters / Zustand selectors outside React.
- `AbortController`s for long-running fetches.
- `setTimeout`, `setInterval` IDs (`clearTimeout`, `clearInterval`).
- Worker threads, child processes (`worker.terminate()`).
- Browser APIs: `MediaStream`, `IntersectionObserver`, `ResizeObserver`, `MutationObserver`, audio nodes.

### Subscription pattern

```ts
const makeBus = <T>() => {
  const listeners = new Set<(value: T) => void>();
  return {
    publish: (value: T) => { for (const l of listeners) l(value); },
    subscribe: (l: (value: T) => void): (() => void) => {
      listeners.add(l);
      return () => { listeners.delete(l); }; // owner returns the destructor
    },
  };
};

// Consumer is responsible for calling the returned unsubscribe.
const off = bus.subscribe((v) => console.log(v));
// later
off();
```

### React mirror

`useEffect`'s return value **is** the destructor. Every subscription, timer, listener, observer set up inside `useEffect` must be torn down in the returned cleanup. If your effect doesn't return a cleanup but registers anything that outlives the render, it's a leak.

```ts
useEffect(() => {
  const ctrl = new AbortController();
  fetch(url, { signal: ctrl.signal }).then(...);
  return () => ctrl.abort();
}, [url]);
```

---

## Principle 5 — Separate types from functions; combine at the edge

### The rule

Module organization: types for a domain live in a dedicated `types.ts` (or `types/` directory). Functions live in feature modules that import from `types.ts`. Functions from different domains never import each other directly — they share through types.

### Why

Two domains, A and B, both with types and functions, frequently end up importing from each other:

```
A/index.ts → B/index.ts (for B's types)
B/index.ts → A/index.ts (for A's types)
```

Now you have a cycle. Cycles in ES modules / Node are silently partial: one of the `require`/`import`s gets an unfinished copy, leading to `undefined` properties at runtime, often after a refactor that worked yesterday.

### The pattern (canonical)

The source prescribes a specific dependency graph:

```
Types All  -> Types A
Types All  -> Types B
Functions A -> Types All
Functions B -> Types All
```

A combined `Types All` module composes per-domain type modules; function modules depend on the combined types, never on each other directly. The meta-rule: **balance separation by domain with separation by pattern** — don't pick only one axis to organize on.

### The pattern (lightweight)

For smaller codebases, a flatter layout achieves the same property — function modules never import each other, only types:

```
src/
  user/
    types.ts         // User, UserId, UserError
    repo.ts          // imports user/types, db/types
    service.ts      // imports user/types, user/repo, order/types
  order/
    types.ts         // Order, OrderId
    service.ts      // imports order/types, user/types  (no cycle: just types)
  shared/
    types.ts         // cross-domain types (Money, Currency, Timestamp)
```

Rules:

- `types.ts` files have no side effects, no imports of non-type modules.
- Function modules can freely depend on any `types.ts`.
- Function modules import other function modules only when one is strictly above the other in dependency order; never bidirectional.

If domain types start to need shared combinations, promote them to a `shared/types.ts` (the canonical `Types All`).

### Side benefit

The `import type` vs `import` debate evaporates. Type-only modules are erased at compile time; runtime-bearing imports come only from function modules.

---

## Principle 6 — JSON is non-bijective; constrain wire shapes

### The rule

Define an explicit `Serializable` / `JsonValue` type for anything that crosses the wire or disk. Translate domain types to wire types at the boundary. Never assume `JSON.stringify(x); JSON.parse(s) === x`.

### What JSON silently does

| Input | Output |
| --- | --- |
| `undefined` (as object value) | omitted |
| `undefined` (in array) | `null` |
| `Function` | omitted |
| `Symbol` | omitted |
| `NaN`, `Infinity`, `-Infinity` | `null` |
| `Map`, `Set`, `WeakMap`, `WeakSet`, `WeakRef` | `{}` |
| `Date` | ISO string (one-way; `JSON.parse` doesn't reverse it) |
| `RegExp` | `{}` |
| `BigInt` | **throws** |
| class instances with methods | data fields only; methods gone |

### The pattern

Define wire shapes and domain shapes separately. Validate at the boundary (Principle 3) and translate.

```ts
type JsonPrimitive = string | number | boolean | null;
type JsonValue = JsonPrimitive | JsonValue[] | { [k: string]: JsonValue };

// Wire shape — what crosses the boundary
const WireOrder = z.object({
  id: z.string().uuid(),
  placedAt: z.string().datetime(),  // ISO string
  amountCents: z.number().int(),    // integer cents, not BigInt
});

// Domain shape — what the program operates on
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

### Don't use `structuredClone` as a JSON substitute

`structuredClone` handles more types (Maps, Sets, Dates, typed arrays) but does **not** serialize for the wire. It's correct for deep copies within one runtime; it's wrong for sending to another process or storing.

---

## Principle 7 — Strings are expensive primitives

### The rule

Don't use `JSON.parse(JSON.stringify(x))` as a deep-copy primitive on hot paths. Don't represent every entity as a string when an object would compose. Don't build dedup keys via string concatenation on large datasets.

### Why

- Strings are pass-by-copy at the language level. Each assignment, each argument is a logical copy. V8 interning (sharing identical strings) helps, but interning breaks the moment you append one character.
- V8 caps a single string around 1 GB. Concatenating into a buffer in a loop can hit this surprisingly fast.
- "Object to string and back" is the slowest deep-clone primitive available and silently drops data per Principle 6.

### Faster patterns

- **Deep copy:** `structuredClone(x)` (built into modern JS runtimes). 5–50x faster than `JSON.parse(JSON.stringify(x))` and handles more types.
- **Composite keys:** use `Map<K, V>` with stable IDs, or a tuple-key library (`Map`-with-arrays doesn't work; arrays compare by reference).
- **Streaming over buffering:** for large JSON, use streaming parsers (`stream-json`, `clarinet`) instead of `JSON.parse` on a multi-MB string.

### Modeling rule

If an entity could be either a primitive (`type UserId = string`) or a richer object (`type UserId = { value: string; tenant: string }`), prefer the richer form unless you specifically need:

- Pass-by-value semantics.
- `===` comparability.
- JSON-trivial serialization.

Branding adds type safety without runtime cost:

```ts
type UserId = string & { readonly __brand: "UserId" };
const UserId = (s: string): UserId => s as UserId;
```

---

## Principle 8 — Model long-running work as async machines

### The rule

Anything that lives longer than a function call — services, daemons, React components with state, workers, queue consumers, WebSocket connections, file watchers — is an **async machine**: a long-running entity that receives inputs at different paces from different sources (humans, network, disk, other machines) and reacts via internal state changes. Compose machines into a **tree**, each owning a domain, communicating via typed messages, with parent machines responsible for child lifecycles.

### One concrete shape **(synthesis)**

The source describes machines, messaging (brokered and unbrokered), queues, and supervision in general terms but does not prescribe a specific code shape. The XState-style **state-union + message-union + transition function** below is one well-tested encoding that satisfies the principle; other valid encodings include actor frameworks, generator-driven sagas, or hand-rolled event loops. Pick what matches your codebase.

To use the encoding below, give each machine:

1. An explicit **state type** (tagged union).
2. A typed **message / event input**.
3. A **transition function** `(state, msg) => nextState` (and optionally side-effect descriptions).
4. A **supervised lifecycle** — start, stop, restart on crash.

### Why

Hidden state grows. A component with eight `useState` hooks and a few `useRef`s has 2^N implicit states, most of them unreachable or invalid. Surfacing the state as a single tagged union makes the **legal** states explicit; the **illegal** states become unrepresentable.

### The pattern

```ts
type FetchState =
  | { tag: "idle" }
  | { tag: "loading"; controller: AbortController; id: string }
  | { tag: "ok"; value: User; fetchedAt: number }
  | { tag: "err"; error: GetUserError; failedAt: number };

type FetchMsg =
  | { tag: "fetch"; id: string }
  | { tag: "result"; for: string; res: Result<User, GetUserError> }
  | { tag: "cancel" };

function transition(state: FetchState, msg: FetchMsg): FetchState {
  switch (msg.tag) {
    case "fetch": {
      // cancel an in-flight request if there is one
      if (state.tag === "loading") state.controller.abort();
      return { tag: "loading", controller: new AbortController(), id: msg.id };
    }
    case "result": {
      // ignore stale results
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

The machine is trivially testable: feed messages, assert states. No DOM, no network, no mocks.

### Composition

Machines compose into trees: a parent machine owns the lifecycle of child machines, forwards messages, aggregates state. This is exactly the shape of:

- A React component tree (parent renders children; children call back to parent via props).
- An Erlang `gen_server` supervision tree.
- A Redux store with slices.
- An XState parent/child machine.

If you find yourself building any of these, embrace the shape; don't fight it.

### React corollary

`useReducer<State, Msg>` over scattered `useState` once a component has more than two pieces of correlated state. The reducer is the transition function. Side effects (network, timers, subscriptions) go in `useEffect`s keyed off the state tag.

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

---

## Cross-cutting principles

Apply these as lenses over the eight rules above.

### Convergence over fragmentation

Prefer one powerful tool with a unified interface over many "do one thing" tools that force constant context switching. The type system is one such tool — push rules into it rather than spreading them across linters, doc comments, and runtime assertions. A `Result` type unifies "did it work" + "what went wrong"; resist the urge to split it into a boolean flag + a separate error variable + a doc comment.

### Locality vocabulary: superlocal / sublocal

Replace "global vs local" with relative terms:

- **State X is superlocal to component Y** ⟶ X lives above Y in the tree; Y depends on X but doesn't own it.
- **State X is sublocal to component Y** ⟶ X is owned by Y or its descendants; outside scopes can't see it.

Maps cleanly to lifetime: sublocal state has a shorter lifetime than its scope. Works for component trees, scopes in code, files in directories, services in a deployment.

### Naming: unique names for load-bearing concepts

A novel concept deserves a novel, distinctive name — `Reducer`, `Effect`, `Saga`, `Pact`, `Agent`. Generic names (`Manager`, `Helper`, `Service`, `Controller`, `UserControllerFactoryWrapper`) collapse under their own ambiguity: when everything is a `Manager`, nothing is. Conversely, descriptive names like `index` in a loop are correct precisely when the concept is small enough to live by description alone. Big concept → unique name. Small concept → descriptive name.

### Robustness is paid for, layer by layer

Every retry, every type narrowing, every supervisor costs **time** (waiting for things to succeed), **option space** (narrowing types removes possibilities), or **agents** (extra processes, watchdogs, supervisors). Robustness does not bubble up: every layer earns its own. A robust app on a non-robust OS is still fragile. When asked to "make this robust," ask: which layer? what's the currency?

### Continuous refactoring, not deferred debt

Complexity grows with features. *Complication* is the gap between current complexity and the dimensions your code is organized along. When a new requirement makes the existing organization conflict (two responsibilities in one module, two domains coupled by one function), refactor at the moment of conflict, not later. Deferring it lets the next ten features pile on, after which the refactor is a rewrite.

### Inherent complexity vs accidental complication

- **Complexity** is inherent to the problem domain. A scheduling system that handles timezones, holidays, and resource conflicts is irreducibly complex.
- **Complication** is accidental — bad organization, missing abstractions, premature abstractions, idioms that don't scale (throwing, classes everywhere, `as Type` casts).

The job is to reduce complication while accepting complexity. Be honest about which is which: dismissing inherent complexity as "this is too complicated, simplify it" leads to broken simplifications that drop necessary cases.

---

## Anti-patterns to flag in review **(synthesis — derived from the principles above)**

These are not lifted from the source as a checklist; they are extrapolated from the principles. Scan for them and either rewrite or push back:

- `throw new Error("...")` for an expected failure mode (network down, not found, invalid input) → return a tagged union.
- `catch (e) { /* swallow */ }` or `catch (e) { console.log(e); }` → handle each known kind, rethrow only if truly unknown.
- `catch (e: any)` or `catch (e) { e.message ... }` without checking → `e` is `unknown`; check shape.
- `as SomeType` on `unknown` inputs (`JSON.parse(x) as User`, `event.data as Msg`, `process.env.PORT!`) → add a validator.
- `class Foo { method() { this.x } }` where `method` is passed as a callback → either rewrite as `makeFoo` closure or arrow-bind in constructor.
- Resource opened in one function, closed in another → wrap in a `withX` higher-order function.
- Mutual imports between two domain modules → extract shared types.
- `JSON.stringify(x); JSON.parse(s)` for deep-copying → `structuredClone(x)`.
- `JSON.stringify` on objects containing `Date`, `Map`, `Set`, `BigInt` → define wire shape explicitly.
- More than three `useState` hooks in one React component with interacting fields → `useReducer<State, Msg>` with a tagged union.
- `setTimeout`, `setInterval`, `addEventListener`, observer setup with no matching cleanup → add the cleanup path; in React, return it from `useEffect`.
- `any` anywhere outside of one-line escape hatches with an `eslint-disable` and a comment → use `unknown` and narrow.
- Error types as strings (`if (err.message === "not found")`) → tagged unions with `kind` discriminants.
- "Mixed" return types `Promise<User | null>` for "not found" → `Promise<Result<User, ...>>` with named error kinds.

---

## Decision flowcharts

### Where should this error go?

1. Is the failure something the caller can reasonably react to (retry, show message, fall back)? → **Return** as a tagged union variant.
2. Is the failure a bug the program can't continue past (invariant broken, unreachable case)? → **Throw**, but with a clear message; treat as a crash.
3. Is it a third-party throw I can't avoid? → **Catch at the boundary**, convert to a union variant.

### Class or closure?

1. Do I need `instanceof` checks or inheritance with `super`? → class.
2. Am I implementing a runtime-required interface (Error subclass, custom element)? → class, kept small.
3. Otherwise? → closure factory.

### Do I need a validator here?

1. Did this value originate inside my own typed code? → no validator (trust the type system).
2. Did it cross any boundary (network, storage, IPC, env, file, user input)? → validator required.
3. Edge: it's a value I `JSON.parse`d from a string I myself wrote 10 lines up? → still validator, if the string round-tripped through anything that could mutate it.

### Should this be a machine?

1. Does it have state that survives a function call?
2. Does it react to multiple kinds of inputs (events, messages, ticks)?
3. Could it be in more than two states?
4. Does it own resources that need cleanup?

Two or more "yes" → model it explicitly as a machine (state union + message union + transition).

---

## Worked example: refactoring a scriptic module into systemic style

**Before — scriptic**

```ts
// fetches a user, caches in memory, returns or throws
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

Problems: throws untyped error; `as User` lies; class for no reason; module-level mutable cache with no lifecycle; no cancellation.

**After — systemic**

Shared utilities (one-time setup; lives in `shared/`):

```ts
// shared/result.ts
export type Result<T, E> = { tag: "ok"; value: T } | { tag: "err"; error: E };
export const ok = <T>(value: T): Result<T, never> => ({ tag: "ok", value });
export const err = <E>(error: E): Result<never, E> => ({ tag: "err", error });

// shared/safe.ts
import { ok, err, type Result } from "./result";

export const safeAwait = async <T>(p: Promise<T>): Promise<Result<T, unknown>> => {
  try { return ok(await p); } catch (cause) { return err(cause); }
};
```

Domain types:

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

Service (closure factory, reads top-to-bottom as a linear pipeline of early returns):

```ts
// user/service.ts
import { User, type GetUserError } from "./types";
import { ok, err, type Result } from "../shared/result";
import { safeAwait } from "../shared/safe";

export const makeUserService = (opts: { signal?: AbortSignal } = {}) => {
  const cache = new Map<string, User>();

  const getUser = async (id: string): Promise<Result<User, GetUserError>> => {
    const cached = cache.get(id);
    if (cached) return ok(cached);

    const fetched = await safeAwait(fetch(`/users/${id}`, { signal: opts.signal }));
    if (fetched.tag === "err") return err({ kind: "network", cause: fetched.error });

    const res = fetched.value;
    if (res.status === 404) return err({ kind: "not-found", id });
    if (!res.ok) return err({ kind: "invalid-response", cause: res.status });

    const body = await safeAwait(res.json());
    if (body.tag === "err") return err({ kind: "invalid-response", cause: body.error });

    const parsed = User.safeParse(body.value);
    if (!parsed.success) return err({ kind: "invalid-response", cause: parsed.error });

    cache.set(id, parsed.data);
    return ok(parsed.data);
  };

  return {
    getUser,
    dispose: () => cache.clear(),
  };
};

export type UserService = ReturnType<typeof makeUserService>;
```

What changed:

- Reusable `safeAwait` removes inline `try`/`catch` ladders. Every fallible step reads as a single line followed by an early-return guard.
- The main function is a flat pipeline: each step is a typed `Result`, narrowed once, then continued. No nesting.
- Errors are typed and exhaustive; runtime validation guards against schema drift; cache lifetime is tied to the service instance (no module-level state); cancellation supported via `AbortSignal`; the service is a closure factory with a clear `dispose`; types live separately from the function module.
- `import type` used for type-only imports — runtime cost is zero.

---

## Sharing / installation

This skill is a single self-contained directory:

```
~/.claude/skills/systemic-typescript/
└── SKILL.md
```

**On another machine.** Copy the directory to `~/.claude/skills/systemic-typescript/` on the target machine. Claude Code auto-discovers it on next launch.

**Sharing with others.**
- Git: commit `systemic-typescript/` to a public repo; recipients clone into `~/.claude/skills/`.
- Tarball: `tar czf systemic-typescript.tar.gz -C ~/.claude/skills systemic-typescript`; recipients `tar xzf` into their `~/.claude/skills/`.
- Plugin: wrap with `.claude-plugin/plugin.json` at a parent dir for one-command install via `/plugin`.

**Project-scoped.** Drop into `<project>/.claude/skills/systemic-typescript/` to apply only inside that repo.

License: MIT. Adapt freely.
