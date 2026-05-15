# systemic-typescript (Claude Code skill)

A Claude Code skill that guides Claude to write TypeScript/JavaScript that scales from short scripts to long-running systems.

**What it covers**

- Throwless error handling with tagged unions
- Closure-over-class factory patterns
- Runtime type validation at every boundary (network, storage, IPC, env, files)
- Owner/operator split for resource lifetimes (files, sockets, subscriptions, timers)
- Type/function module separation to eliminate import cycles
- JSON non-bijectivity — explicit wire-vs-domain shapes
- String cost awareness
- Async-machine-tree modeling for long-running state

Plus a worked refactor, decision flowcharts, and an anti-pattern checklist for code review.

## Install (recommended: as a Claude Code plugin)

```bash
# 1. Add this repo as a plugin marketplace
/plugin marketplace add hitunes/systemic-typescript-skill

# 2. Install the plugin
/plugin install systemic-typescript@systemic-typescript-marketplace
```

Replace `hitunes/systemic-typescript-skill` with the GitHub `owner/repo` once you've forked or pushed your own.

After install, Claude auto-loads the skill when relevant to the task.

## Install (alternative: copy as a user-level skill)

```bash
git clone https://github.com/hitunes/systemic-typescript-skill.git
cp -r systemic-typescript-skill/plugins/systemic-typescript/skills/systemic-typescript ~/.claude/skills/
```

## Install (alternative: per-project)

```bash
git clone https://github.com/hitunes/systemic-typescript-skill.git
cp -r systemic-typescript-skill/plugins/systemic-typescript/skills/systemic-typescript <your-project>/.claude/skills/
```

The skill then only applies inside that project.

## Layout

```
systemic-typescript-skill/                  # marketplace root
├── .claude-plugin/
│   └── marketplace.json                    # marketplace manifest
├── plugins/
│   └── systemic-typescript/                # the plugin
│       ├── .claude-plugin/
│       │   └── plugin.json                 # plugin manifest
│       └── skills/
│           └── systemic-typescript/
│               └── SKILL.md                # the skill body
├── README.md
└── LICENSE
```

## License

MIT.
