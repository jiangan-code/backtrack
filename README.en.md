<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-banner-en-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-banner-en.svg" />
    <img src="./assets/hero-banner-en.svg" alt="backtrack — a backward pass for agent memory" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="./README.md">简体中文</a> · <strong>English</strong>
</p>

<p align="center">
  <a href="https://github.com/jiangan-code/backtrack/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/jiangan-code/backtrack/ci.yml?style=flat-square&label=ci&color=2F6F4E" /></a>
  <a href="./docs/guide.md#limitations"><img alt="Platform" src="https://img.shields.io/badge/platform-macOS%20%7C%20Linux-52525B?style=flat-square" /></a>
  <a href="./LICENSE"><img alt="License" src="https://img.shields.io/badge/license-MIT-52525B?style=flat-square" /></a>
</p>

---

`backpass` runs a backward pass over your agent memory.
It finds the agent sessions that actually ran in your repo, reads what happened in them, and proposes **evidence-backed** edits to `AGENTS.md`, `CLAUDE.md`, and your project skills **under a token budget**. Nothing is written until you accept each edit.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/three-commands-en-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/three-commands-en.svg" />
    <img src="./assets/three-commands-en.svg" alt="Three commands for one training step: backpass init, backpass, backpass apply" width="100%" />
  </picture>
</p>

| Capability             | Details                                                                                                                                                                                                                                                                   |
| :--------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Local-first**        | Reads the transcript stores of seven agent harnesses (`claude`, `codex`, `pi`, `opencode`, `grok`, `cursor` CLI, `hermes`) straight from disk, locally or over SSH to your own machines. No API, no upload; obvious secrets are redacted before anything reaches a model. |
| **Evidence-gated**     | Every edit carries verbatim quotes from real sessions, and every `add`, `rewrite`, or `remove` needs evidence from at least two distinct sessions.                                                                                                                        |
| **Budgeted**           | The always-loaded surface (the memory file plus every skill's description line) defaults to 5,000 tokens. At or over budget, every addition must name the removal or extraction that pays for it.                                                                         |
| **Skills as overflow** | A long procedure that matters in only a few sessions is proposed as a skill: one description line stays loaded, and the body loads only when it triggers.                                                                                                                 |
| **Agent-agnostic**     | No API keys of its own. Every model call goes through [`acpx`](https://github.com/openclaw/acpx) to a harness you already authenticated, and backpass picks a working model for you.                                                                                      |
| **Human in the loop**  | Analysis never writes. `backpass apply` is the only command that writes, and rejected edits are remembered.                                                                                                                                                               |

Full documentation lives in [docs/guide.md](./docs/guide.md).

---

## How It Works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/backward-pass-flow-en-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/backward-pass-flow-en.svg" />
    <img src="./assets/backward-pass-flow-en.svg" alt="How backpass works: agent sessions pass through collect, distill, loss, aggregate, and descent, then the apply human gate writes accepted edits back to the memory files" width="100%" />
  </picture>
</p>

Treat the memory file and skills as a model's **weights**: every agent session is a forward pass, and the transcript it leaves on disk is the loss signal.
One `backpass` run is one **bounded gradient step**:

1. **Collect samples** - ties sessions to this repo by working directory, sibling clones, and recorded git remotes; past the cap, a deterministic, sticky, recency-weighted sample is analyzed.
2. **Distill** - reduces each session deterministically (one line per tool call, secrets redacted, injected scaffolding dropped), typically by 96-99%.
3. **Calculate loss** - one cheap model call per session finds which instructions mattered and what was missing; every quote must be found in the session it cites.
4. **Aggregate gradients** - groups evidence by instruction with positive and negative counts and relevance, and clusters gaps that recur across sessions.
5. **Gradient descent** - a high-reasoning model edits a staging copy under `.backpass/synthesis/`; backpass measures the diff and enforces the evidence, budget, and edits-per-run gates.

Edits reach the repo only after you **accept** them, and the next agent sessions load the new weights.

---

## Installation

```sh
npm install -g backpass
# or run it without installing
npx backpass
```

Or install from this repository's source (zero runtime dependencies):

```sh
git clone https://github.com/jiangan-code/backtrack.git
cd backtrack
npm install -g .
```

Requires **Node >= 22.5** and [`acpx`](https://github.com/openclaw/acpx) on your PATH.
The default `backpass apply` review UI also requires [`lavish-axi`](https://github.com/kunchenguid/lavish-axi) (`npm install -g lavish-axi`); to review in the terminal instead, run `backpass apply --no-ui`.

---

## Quick Start

```sh
$ cd your-repo
$ backpass init
· wrote .backpassrc.json

AGENTS.md      [................................] 3 / 5,000 tok · 0 instructions

Next: `backpass` to run a backward pass, or `backpass scan` to see what it would read.

$ backpass scan     # see which sessions it would read (collect samples only, no model calls)
$ backpass          # collect samples → calculate loss → aggregate gradients → gradient descent (never writes)
$ backpass apply    # review each edit, accept or reject, then write
```

`backpass init` writes `.backpassrc.json` and adds `.backpass/` to `.git/info/exclude` (local, never committed).
`backpass apply` opens a review surface in your browser by default: one card per edit with the diff, the evidence quotes and their sources, and a live budget gauge.
Use `--target` to train one file or one skill, and `--scope user` to train your user-level memory across projects. See the [full guide](./docs/guide.md#user-level-memory).

---

## Development

```sh
pnpm install --frozen-lockfile
pnpm run check          # Run all verification commands (lint, format, typecheck, tests)
pnpm test               # Run node:test tests
pnpm run lint           # Run ESLint
pnpm run format:check   # Check Prettier formatting
pnpm run typecheck      # Run TypeScript checkJs validation
```

See [CONTRIBUTING.md](./CONTRIBUTING.md) for the contributor workflow.

---

## Acknowledgments

Built upon the open-source project [backpass](https://github.com/kunchenguid/backpass) ([MIT License](./LICENSE)), with thanks to the original author.
