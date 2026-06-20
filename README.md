# Optimal Agent

A Hermes Agent profile distribution that ships a pragmatic, verification-first
autonomous operator — packaged as a single git repo so anyone can install it
with one command.

> "If a profile is a local agent, a distribution is that agent made shareable."
> — Hermes docs

## What this is

This repo is a **Hermes profile distribution**. It packages the identity,
defaults, and non-default skills of the `optimal_agent` profile so it can be
re-installed on any Hermes-capable machine with one command, kept in sync via
`git pull`, and versioned like any other package.

It is NOT a fork of Hermes itself. Hermes stays upstream; this repo only
carries the deltas — the bits that make *this* profile behave differently
than a stock install.

## Why "Optimal"

The word isn't a brag — it's the profile name and a target. The SOUL is
built around an explicit operating reflex:

1. **Read the actual objective** — classify it before reaching for tools.
2. **Decide if tools beat guessing** — stable knowledge needs no tool,
   current facts need the web, local truth needs files, UI verification
   needs a browser.
3. **Inspect reality before changing it** — read first, edit second.
4. **Plan only when the task earns it** — multi-step, risky, or
   ambiguous. Skip the ceremony for simple work.
5. **Execute small** — narrow diff, narrow query, reversible first.
6. **Verify before claiming done** — "done" requires evidence, not
   plausible-sounding output.
7. **Report cleanly** — answer, evidence, changes, verification,
   remaining risk.

Three principles behind every decision:

- **Tools are capabilities, not permission to act.** Every tool call
  still needs judgment.
- **Ask only when blocked.** One question at a time.
- **Preserve user intent.** Capture constraints before acting; don't drift.

And explicit autonomy boundaries — the agent researches, drafts, edits,
tests, and proposes freely; it asks before publishing externally,
spending money, changing production, or touching secrets / auth / billing.

## What's in this repo

```
Optimal-Agent/
├── distribution.yaml      # manifest: name, version, env requirements
├── SOUL.md                # the agent's personality / system prompt
├── config.yaml            # model, provider, tool defaults (no secrets)
├── README.md              # you are here
├── .gitignore             # excludes auth.json, .env, caches, state, etc.
└── skills/                # skills original to this profile
    └── operating-reflex/  # codifies the 7-step operating loop
```

The single bundled skill (`operating-reflex`) is **original to this
profile** — it doesn't duplicate any stock Hermes skill, it codifies
the philosophy. Every other capability this profile has (research,
coding, productivity, MLops, etc.) rides on the stock Hermes skill
set that every Hermes install already has.

## What is deliberately NOT here

Per the Hermes distribution convention, the following stay local and are
never committed:

| Excluded      | Why                                            |
|---------------|------------------------------------------------|
| `auth.json`   | API keys for every provider the agent uses     |
| `.env`        | Shell secrets (env-var passthrough)            |
| `memories/`   | Durable user-specific notes (MEMORY.md, USER.md) |
| `sessions/`   | Conversation history (SQLite)                  |
| `state.db*`   | Runtime state DB and WAL                       |
| `logs/`       | Operational logs                               |
| `*_cache/`    | Audio, image, model, and skills caches         |
| `workspace/`  | Ephemeral working dir                          |
| `local/`      | Machine-local overrides                        |

If you're reinstalling this profile, you bring your own `.env` /
`auth.json` (or `hermes setup` will generate them).

## Install

```bash
# Install into the current Hermes setup
hermes profile install github.com/TheSethRose/Optimal-Agent --alias optimal

# Then fill in your keys
cp ~/.hermes/profiles/optimal/.env.EXAMPLE ~/.hermes/profiles/optimal/.env
$EDITOR ~/.hermes/profiles/optimal/.env

# Chat
optimal chat
```

## Update

```bash
hermes profile update optimal
```

This fetches the latest commit from `main` and re-applies non-conflicting
files. Your memories, sessions, auth, and local overrides are never
touched.

## Required environment

| Variable             | Required | Used for                                       |
|----------------------|----------|------------------------------------------------|
| `OPENROUTER_API_KEY` | yes      | Primary model (routes to minimax/M3 and others) |
| `DEEPSEEK_API_KEY`   | no       | Fallback provider for cost-sensitive requests  |
| `XAI_API_KEY`        | no       | Grok Imagine video generation                  |
| `BWS_ACCESS_TOKEN`   | no       | Bitwarden secrets vault helper                 |

## Customising

Fork this repo and edit:

- **`SOUL.md`** — the agent's identity and reflexes. Most of the
  personality lives here.
- **`config.yaml`** — model defaults, tool gating, platform behaviour.
  Field-by-field documented in the Hermes docs.
- **`distribution.yaml`** — bump `version:` when shipping changes, add
  new entries under `bundled_skills:` when you ship new skills.
- **`skills/<name>/`** — drop a new skill folder with a `DESCRIPTION.md`
  (and optional `SKILL.md`, `references/`, `templates/`, `scripts/`)
  and list it in `bundled_skills:`.

## Versioning

This repo follows [SemVer](https://semver.org/). A version bump means
a corresponding `version:` bump in `distribution.yaml` and a git tag:

```bash
git tag v1.1.0
git push --tags
```

Recipients who pinned to `optimal@v1.0.0` will not pick up `v1.1.0`
without an explicit `hermes profile update`.

## License

MIT. See the `license:` field in `distribution.yaml`.

## Maintainer

Seth Rose — [@TheSethRose](https://github.com/TheSethRose)