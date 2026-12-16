---
title: Quick start
description: Install dsh-cc, start your first session, and route it to your own models in about five minutes.
---

# Quick start

dsh-cc is for developers who want familiar Claude Code-style workflows — slash commands, `.claude/` project assets, hooks, resumable sessions — running on the DeepSeek Harness runtime with the models *you* choose. By the end of this page you will have installed the launcher, booted a working terminal session, and pointed it at your own provider.

## Prerequisites

- **Node.js** `^22.19 || >=24`
- **npm** (ships with Node)

## Install

Install DeepSeek Harness and the `dsh-cc` launcher, then start coding:

```sh
$ npm install -g @deepseek-ai/dsh @dsh-cc/cli
$ dsh-cc
```

`dsh-cc` v0.9.7 requires `dsh` **>= 0.3.0-rc.2**. That is the peer baseline every published package declares for its `@deepseek-ai/dsh-*` dependencies, and the version CI verifies the release against. The launcher's bootstrap gate is looser: it only refuses to start below **0.2.2-rc.5**, so an older harness launches without being supported. The verified per-release pairings are listed in the table under Upgrading.

Already have `dsh` **>= 0.3.0-rc.2**? Install only the launcher:

```sh
$ npm install -g @dsh-cc/cli
$ dsh-cc
```

::: tip
Official packages come only from the `@dsh-cc` npm scope.
:::

### Optional: official plugins

The install above is the whole quick start. Seven optional official plugins — shipped through the dsh-cc repo's `dsh-cc` marketplace — add preconfigured subagent lanes, a document-writing toolkit, external model bridges, mathematical research, and the dsh-cc operating mode:

- **`dsh-cc-agents`** — the `dsh-cc-agents:critic` (reasoning and plan review), `dsh-cc-agents:executor` (mechanical execution), and `dsh-cc-agents:marathon` (long-horizon, repo-wide work) subagents, plus five skills: orchestration routing, data analysis, `vwa-writing` (evidence-checked document review), `formal-design` (bounded TLA+ and Lean design checks), and `vwa-batch` (unattended multi-page VWA review batches driven to a ledger).
- **`dsh-cc-writing`** — a document-writing toolkit: article writing, article review, and language editing for Chinese and English articles, with a run protocol that keeps briefs, plans, reviews, and preservation checks on disk.
- **`dsh-cc-shunt`** — gates that redirect bulk file reads and boilerplate generation to cheap-lane worker subagents, keeping large file corpora out of the main context.
- **`cc-codex-bridge`** — an approval-free Codex rescue lane: a PreToolUse hook auto-allows exactly one canonical, locked-down Codex invocation per session run, so a stuck session can hand a task to Codex without a permission checkpoint.
- **`cc-grok-bridge`** — the same pattern for a Grok review lane: one canonical invocation is auto-allowed, so external Grok review passes need no per-run approval.
- **`dsh-cc-math`** — a mathematical research skill, `math-research`: Lean 4 formalization with a graded fidelity record, budgeted proof search against Mathlib premise retrieval, and evaluator-gated discovery loops. The Lean kernel is the only proof authority.
- **`dsh-cc-mode`** — the dsh-cc operating mode, activated by typing `/dsh-cc-mode`: plan-first gating, three-seat review, evidence discipline, playbook-routed work, and a worker contract for plain subagents.

Install them inside a session:

```text
/plugin marketplace add dsh-cc/dsh-cc
/plugin install dsh-cc-agents@dsh-cc
/plugin install dsh-cc-writing@dsh-cc
/plugin install dsh-cc-shunt@dsh-cc
```

Restart the session after installing so the new agents and hooks are picked up. Details and configuration: [Plugins](/guide/plugins). For evidence-checked document writing and review, see [VWA writing and review](/guide/vwa-writing).

## Upgrading

```sh
$ npm install -g @dsh-cc/cli@latest
$ dsh-cc
```

Stable releases publish to the npm `latest` dist-tag; release candidates publish to `next` and never take `latest`. To try a release candidate, run `npm install -g @dsh-cc/cli@next`.

On the first launch after an upgrade, the launcher re-runs the profile's bundle install at the new version (recorded at `~/.dsh/profiles/tui/.dsh-cc-bootstrap.json`), so the profile converges automatically — no manual step. A failed reconcile (network, or the release still inside npm/pnpm's minimum-release-age window) warns and boots anyway, retrying on the next launch. Dev-synced profiles (via `scripts/sync-local-profile.sh` — `dsh-cc --version` shows `-dev+<commit>[.dirty]`) are never reconciled by the launcher.

### dsh version compatibility

| dsh-cc release | Verified dsh |
| --- | --- |
| v0.9.7 | 0.3.0-rc.2 |
| v0.9.6 | 0.2.2-rc.5 |
| v0.9.5 | 0.2.2-rc.1 |
| v0.9.4 | 0.2.2-rc.1 |
| v0.9.3 | 0.2.1-rc.5 |
| v0.8.3-rc.1 – v0.9.3-rc.4 | 0.2.0-rc.2 |
| v0.8.2 | 0.1.7-rc.2 |
| v0.6.3 – v0.8.1 | 0.1.5-rc.1 |
| v0.6.0 – v0.6.2 | 0.1.2-rc.1 |
| v0.5.0 | 0.1.1-rc.2 (no launcher version gate) |

Each `dsh-cc` release is developed and CI-verified against one `dsh` version, and the launcher enforces it as the minimum at bootstrap. There is no enforced upper bound, but only the pairing listed above is CI-verified. When a new `dsh-cc` release moves to a newer `dsh`, upgrade `dsh` first, then `dsh-cc` — `@latest` on one side is not necessarily the verified partner of `@latest` on the other.

Sessions written by the dsh 0.2.1 line record job and working-directory events that pre-0.2.1 readers refuse, so downgrading `dsh` after using this release cannot resume those sessions. Finish or export the sessions you need before downgrading.

## First run

Run `dsh-cc`. On first launch it creates and boots the CC-oriented `tui` profile, so there is nothing else to configure to get started:

- **CC Mode** is the default agent preset on the `tui` profile.
- The terminal profile launches **fullscreen** by default. To opt out for one invocation:

```sh
$ DSH_CCTUI_UI_MODE=regular dsh --profile tui
```

On a fresh install with no model configured, the TUI opens the provider panel automatically: pick a preset, paste your API key (stored only in the credential store `~/.dsh/.credentials.yaml`), and set the default model. Dismissing with `Esc` skips it for the current session only — it is re-offered on next boot. To opt out permanently, set `cc-onboarding.suppressed: true` under the user settings namespace in `~/.dsh/settings.json`; re-arm any time with `/onboard`. Non-interactive (non-TTY) runs never trigger the flow.

## Your first task

Type a request in natural language — for example, ask it to explore a file or make a small edit — and the agent plans, uses tools, and reports back. The interaction model is the familiar one: queued prompts, approval flows for sensitive actions, and slash commands.

Verify the installation from inside the session:

- `/doctor` — session health report (supports `--verbose` / `--json`)
- `/status` — environment and session status

## Choose models

`dsh-cc` does not bind you to one vendor. Aliases such as `sketch`, `draft`, `blueprint`, and `masterplan` are configuration, not hard-coded bindings — you map them to any provider/model pair your dsh deployment supports.

1. `/provider` opens an overlay over your configured model providers: `/provider list` prints the current routes, and `/provider add <preset-id>` walks a wizard for the built-in presets (Moonshot, Z.AI/Zhipu, DeepSeek) or a fully custom endpoint.
2. API keys are typed into a masked field and stored in the credential store (`~/.dsh/.credentials.yaml`), never in settings. Changes take effect for new sessions immediately; the running session keeps its provider until you pick again with `/model`.

The full alias-to-route mapping, routing semantics, and per-agent overrides are covered in the [model routing guide](/guide/model-routing).

## Alternative paths

The launcher is a convenience — the same backend can be composed explicitly, or used with the dsh web UI:

```sh
$ dsh plugin --profile tui add \
    @dsh-cc/bundle-permissions \
    @dsh-cc/bundle-shell \
    @dsh-cc/bundle-tui
$ dsh --profile tui
```

```sh
$ dsh plugin --profile web add \
    @dsh-cc/bundle-permissions \
    @dsh-cc/bundle-shell
$ dsh web
```

## Next steps

- [Interactive basics](/guide/interactive-basics) — the day-to-day TUI workflow
- [Model routing](/guide/model-routing) — alias lanes and provider setup in depth
- [Coming from Claude Code](/guide/from-claude-code) — what carries over, what differs
