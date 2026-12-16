---
title: Plugins
description: How dsh-cc composes itself from dsh profiles and bundles, and how it loads existing on-disk Claude Code plugins.
---

# Plugins

"Plugins" means two complementary things in dsh-cc, and this page covers both:

- **Story A — dsh-native composition.** dsh-cc itself is installed as ordinary dsh plugins grouped into `@dsh-cc/bundle-*` packages and mounted into a dsh profile. Your local tweaks live in a `cordis.patch.yml` file.
- **Story B — Claude Code plugin loading.** Through the cc-plugin-loader, dsh-cc can discover and mount existing on-disk Claude Code plugins (a `plugin.json` manifest plus component directories), so plugin assets you already have keep working.

Prerequisites: dsh >= 0.3.0-rc.2 with the `@dsh-cc/cli` launcher installed (`npm install -g @dsh-cc/cli`).

## Story A: dsh profiles and bundles

### How dsh-cc is installed

The `dsh-cc` launcher creates and boots the CC-oriented `tui` profile. To compose the profile explicitly instead of relying on the launcher:

```sh
$ dsh plugin --profile tui add \
    @dsh-cc/bundle-permissions \
    @dsh-cc/bundle-shell \
    @dsh-cc/bundle-tui
$ dsh --profile tui
```

The same backend also works with the dsh web UI:

```sh
$ dsh plugin --profile web add \
    @dsh-cc/bundle-permissions \
    @dsh-cc/bundle-shell
$ dsh web
```

The three installable bundle packages mounted by the command above are
`@dsh-cc/bundle-permissions`, `@dsh-cc/bundle-shell`, and `@dsh-cc/bundle-tui`
(the `web` profile omits `bundle-tui`, since it has no terminal surface).

Official packages come only from the `@dsh-cc` npm scope.

### Local tweaks with cordis.patch.yml

Your profile remains ordinary dsh composition. Local tweaks can be placed in:

```text
~/.dsh/profiles/tui/cordis.patch.yml
```

They are applied after the installed bundles, so a patch file is the place to adjust or override what a bundle mounted without forking anything.

::: tip
Treat the bundle packages as the "installed base" and `cordis.patch.yml` as your thin local layer on top. Upgrade bundles through `dsh plugin ... add`; keep only genuinely personal rows in the patch file.
:::

## Story B: loading Claude Code plugins

dsh-cc ships a compatibility plugin loader that reads a Claude Code plugin's `plugin.json` manifest and mounts each component as an in-memory dsh plugin. It is not a runtime of its own: it produces typed mounts and a structural report, leaving execution to the host seams it registers onto.

### Where plugins are discovered

By default, discovery uses the on-disk layout, and plugin state is **dual-home**: the dsh home (`$DSH_HOME`, falling back to `~/.dsh`) is the write root, while the Claude home (`$CLAUDE_CONFIG_DIR`, falling back to `~/.claude`) stays fully read-visible.

- The enabled set is the intersection of `enabledPlugins` (cascaded claude-user → dsh-user → project → local, later files overriding per key) and the merged `plugins/installed_plugins.json` of both homes. Keys must be exact `name@marketplace` entries.
- When both homes carry the same key, the dsh entry wins — a dsh `enabledPlugins` entry shadows the Claude one, and a dsh `installed_plugins.json` entry list (even empty) shadows the Claude list for that plugin id.
- Unreadable JSON and missing `installPath`s are skipped rather than throwing an error.

Consequences worth knowing: the fork is one-way (dsh-cc sees both homes; real Claude Code sees only its own); once dsh-cc writes an id into the dsh `installed_plugins.json`, later claude-side changes to that id become invisible (takeover staleness); and `CLAUDE_CONFIG_DIR` no longer relocates writes — every `/plugin` mutation lands under the dsh home, so use `DSH_HOME` if you want a different location.

If you configure explicit plugin directories instead, those dirs are flattened: the directory itself, or its one-level children, are used as plugin roots when they hold `.claude-plugin/plugin.json` or a top-level `plugin.json`. Marketplace-only directories are not flatten roots. An empty list disables discovery.

### Manifest forms

For each plugin root, the manifest is resolved in this order:

1. `${root}/.claude-plugin/plugin.json` — the preferred Claude Code path.
2. `${root}/plugin.json` — legacy / explicit-plugin-dirs form.
3. `${root}/.claude-plugin/marketplace.json` matching the plugin name — synthesizes the overlay and replaces the default `skills/` scan. A marketplace file with no matching name is a hard miss, never a fall-through.
4. Otherwise the loader synthesizes a manifest named after the plugin root, so an optional manifest still mounts the default directories.

The loader validates `name` (mandatory, kebab-case), `version`, `description`, `author`, and the component fields `commands`, `agents`, `skills`, `hooks`, `mcpServers`, and `settings`. A malformed manifest throws at load with the plugin name. Unknown top-level fields are ignored, matching Claude Code's tolerant handling.

### What gets mounted

| Component | Source | What happens |
| --- | --- | --- |
| `commands` | Manifest entries, or a default scan of `commands/*.md` when the manifest omits `commands` | Each slash command is registered; the handler returns the command content. Nested command directories are skipped with a reason; declared `commands` replace the default directory scan. |
| `agents` | `agents/` directory or manifest paths | Loaded as agent definitions and registered each as a named subagent provider, namespaced under the plugin name — the Task tool dispatches them by scoped id `plugin:agent` (see [Subagents](/guide/subagents)). |
| `skills` | `skills/` directory or manifest paths | `SKILL.md` files are discovered, frontmatter parsed, and each registered as a runtime skill. |
| `hooks` | `hooks/hooks.json` or inline | Injects the per-event hook map; in shipped deployments the hook bridge provides the seam, so plugin hooks merge and fire. |
| `mcpServers` | Inline record or `.mcp.json` | Registers each MCP server; in shipped deployments the cc-shell glue provides the seam, so plugin servers mount for real. |
| `settings` | Manifest record | Filtered to the allowlist (currently `agent`) and applied. |
| `rules` | `rules/*.mdc` (cursor flavor only) | Parsed into typed entries and merged via the `rules` seam; rendered as one `cc:plugin-rules` system-prompt section — see the Cursor dialect section below. |

::: warning
The `settings` component still depends on a deployment-supplied seam: without one it reports `skipped`. `mcpServers` and `hooks` need no extra setup in shipped deployments. A skipped component never fails the whole plugin load — each component's outcome is reported individually.
:::

### Managing plugins in a session

`/plugin` manages marketplaces, installs, and per-scope enablement in-session. Output is text only (no interactive menu); remote-source installs and marketplace adds carry a static trust-warning line instead of an interactive consent prompt (local-directory sources print none). Every mutation writes under the dsh home.

| Command | What it does |
| --- | --- |
| `/plugin` | Bare: the mounted-plugins view. Unknown subcommands route to a help block. |
| `/plugin list [--enabled\|--disabled]` | List installed plugins, optionally filtered by state. |
| `/plugin install\|uninstall\|enable\|disable\|update <plugin[@mkt]> [--scope user\|project\|local]` | Manage installed plugins; `--scope` picks where enablement is written. |
| `/plugin marketplace list` | List known marketplaces. |
| `/plugin marketplace add <source> [--scope user\|project\|local]` | Add a marketplace. |
| `/plugin marketplace remove <name>` | Remove a marketplace. |
| `/plugin marketplace update [name]` | Update one or all marketplaces. |
| `/reload-plugins` | Re-read the `enabledPlugins` cascade and rescan; project and local `enabledPlugins` are boot-cwd-biased |

### Cursor plugin dialect

The same loader also accepts Cursor-flavored plugins — one tolerant pipeline, not a second loader. The manifest is probed in order: `.claude-plugin/plugin.json` → `.cursor-plugin/plugin.json` → top-level `plugin.json`; the first hit wins. When both dialect manifests are present the CC one is used and the report carries the warning `cursor manifest ignored: cc manifest takes precedence`. The winning flavor (`cc` or `cursor`) is recorded on the manifest and the load report.

**Rules.** `rules/*.mdc` files — the manifest-declared `rules` paths or the default `rules/` directory — render into one consolidated `cc:plugin-rules` system-prompt section per plugin: `alwaysApply` entries verbatim under "Rules from plugin `<name>`", glob-scoped entries as "When editing files matching `<globs>`: `<body>`", and scopeless entries as general guidance plus a warning. There is a 4000-character per-plugin budget with explicit truncation. Runtime per-turn glob activation (Claude Code's per-edit matching) is not implemented — scoped rules are delivered as conditional instructions instead.

**Turn rules.** A rule that carries a `trigger` (a JS regex source) costs no context until the regex matches a completed tool call/result or a user prompt. On the first match, its body is injected as an advisory reminder at that point:

```yaml
---
description: Prefer Arc<str> over Box::leak in production paths
trigger: \bBox::leak\b          # JS regex source; quote it if it contains YAML-significant characters
triggerOn: [tool-results, user-prompts]   # default: both
repeat: once                    # once | after-gap (default: once)
repeatGap: 10                   # turn stops before re-arm; default 10
---
```

`repeat: after-gap` re-arms the rule after `repeatGap` turn stops. Rules without a `trigger` behave exactly as above. Only top-level sessions fire turn rules, and they never block a tool call. The engine is tuned by the `cc-turn-rules` namespace in the user-layer settings file (see [Settings](/reference/settings)). Besides file- and trigger-based rules, v0.8.3 ships a built-in repeat-reminder rule — it fires an advisory reminder when the top-level agent repeats the same tool call with identical arguments several times in a row. It is off by default and tuned via the `cc-turn-rules.repeat-reminder` key (see Settings).

**Hooks.** camelCase Cursor events map onto CC events:

| Cursor event | CC event |
|---|---|
| `sessionStart` | `SessionStart` |
| `sessionEnd` | `SessionEnd` |
| `preToolUse` | `PreToolUse` |
| `postToolUse` | `PostToolUse` |
| `postToolUseFailure` | `PostToolUseFailure` |
| `subagentStart` | `SubagentStart` |
| `subagentStop` | `SubagentStop` |
| `beforeSubmitPrompt` | `UserPromptSubmit` |
| `preCompact` | `PreCompact` |
| `stop` | `Stop` |

Unmapped events (`beforeShellExecution`, `afterShellExecution`, `beforeMCPExecution`, `beforeReadFile`, `afterFileEdit`, `afterAgentResponse`, `afterAgentThought`, and Tab/app hooks) skip with a warning; `loop_limit` warns. `${CURSOR_PLUGIN_ROOT}` in hook command strings expands to the plugin root.

**Commands.** In addition to `.md`, `.txt` command files mount as plain text on the cursor flavor.

**MCP.** A root `mcp.json` is discovered by default, no manifest declaration needed; `mcpServers` also accepts the Cursor array form. An unresolved `${VAR}` fails only that server, with a named warning. `dir/**` glob paths expand directory-recursively; any other glob form is skipped with a warning.

**Warn-only.** `minClientVersions` (client-version gating is not enforced) and `variables` (not prompted; set values via environment) surface as warnings and are otherwise ignored.

On the manager side, `.cursor-plugin` marketplaces and manifests are consumed identically through `add`/`update`/`install`/`enable`; state-file bytes are unchanged.

## Official plugins

Seven official plugins ship through the `dsh-cc` marketplace: subagent lanes, a document-writing toolkit, context-shunt gates, two external model bridges, mathematical research, and the dsh-cc operating mode.

### dsh-cc-agents — critic, executor, and marathon subagents

Ships three subagents and five skills — one that routes between them, one for data-analysis work, one for evidence-checked writing, one for bounded formal design, one for unattended batch review:

- **`dsh-cc-agents:critic`** — reasoning-heavy work: complex analysis, architectural decisions, adversarial plan review, root-cause analysis. Runs on the `opus` model alias and is background-pinned.
- **`dsh-cc-agents:executor`** — mechanical execution of pre-approved, fully specified plans: formatting, simple refactors, boilerplate, renames, tests, docs, checks. Runs on the `sonnet` model alias, foreground by default.
- **`dsh-cc-agents:marathon`** — long-horizon, ambiguous, or repo-wide complexity: architecture redesigns, cross-module refactors, extended debugging with no obvious culprit, and re-approaches after the main thread's approach failed. Runs on the `fable` model alias (inherits the main-thread route when unconfigured); mutating persona, foreground by default like executor.

- **`dsh-cc-agents-orchestration` skill** — routing table for choosing between the agents, the background asymmetry, and their report contracts.
- **`data-analysis` skill** — data-analysis orchestration (数据分析/口径/对账): data-analysis tasks with caliber doubt, reconciliation, and external-report questions route through critic/executor, with review/verification/execution meta-rules inlined into the dispatch prompts.
- **`vwa-writing` skill** — evidence-checked document writing and review: source snapshots, claim markers, an argument graph, and a semantic review lane for research articles, historical or literary analysis, and technical reports that need traceable claims. See [VWA writing and review](/guide/vwa-writing).
- **`formal-design` skill** — checks bounded TLA+ models and proves high-impact deterministic rules in Lean, before the existing design review. TLA+ fits protocol or state-machine changes with shared-state ordering, retries, crash recovery, or asynchronous ownership; event ordering, retries, and recovery stay on that path. TLC checks need Java >=17 on PATH, and the pinned TLC JAR ships with the plugin, so no separate download or JAR configuration is needed. Lean checks need a pinned Lean toolchain provisioned separately, once, with `lean-provision.mjs` — nothing is downloaded at startup or check time. Lean covers high-impact deterministic behavior: permission, policy, eligibility, or configuration composition with a stated invariant; budget, quota, allocation, or ranking arithmetic with a stated conservation, bound, or ordering requirement; a deterministic transformation with a requested general correctness property; or an explicit Lean request. Installing the plugin does not enable it — a human must adopt the project rules snippet into the effective project rules (explicit requests and a loaded orchestration skill can also select it). Restart dsh after plugin updates to pick up the updated skill and runner.
- **`vwa-batch` skill** — unattended multi-page VWA review batches: give one instruction plus a page list and the loop runs to completion without per-page interaction — a project per page, review, a frozen evaluation, one fix-and-report commit, push, PR, CI, then the batch ledger at `docs/vwa-reports/batch-<batchId>.md`. The driver is the agent: there is no runner and no daemon, and batch state lives under `.dsh/vwa/batches/<batchId>/`. The one user action is `/permissions grant .dsh/vwa/batches/<batchId>/grant-descriptor.json`. See [VWA writing and review](/guide/vwa-writing).

Install from inside a session, then restart:

```text
/plugin marketplace add dsh-cc/dsh-cc
/plugin install dsh-cc-agents@dsh-cc
```

Updates are two commands — a marketplace re-pull alone does not refresh the installed plugin cache:

```text
/plugin marketplace update dsh-cc
/plugin update dsh-cc-agents@dsh-cc
```

Notes:

- If your workspace defines file-based agents named `deep-reasoner` or `fast-worker`, the bare names resolve to your workspace definitions; the plugin copies resolve only by the exact scoped ids. Both appear in the agent catalog, with the plugin copies distinguishable by their descriptions.
- The agents request the `opus` / `sonnet` / `fable` aliases but do not require them: an unconfigured alias degrades to inheriting the parent's route — everything works, lane separation is lost.

A critic review of a plan or design opens with `VERDICT` — `GO`, `GO-WITH-CHANGES`, or `NO-GO`, and `BLOCKED` when the material it was pinned to read is missing or mismatched — followed by a severity-ranked finding list anchored to `file:line`. Brief it with the material's paths and pinned version plus that output contract; a bare "review this" gets agreement, not defects.

On a dev checkout the two `/plugin update` commands are not needed: `scripts/sync-local-profile.sh` refreshes the installed plugin cache itself once it has synced the `@dsh-cc` libs, so a rebuild plus a sync is enough. The refresh compares a fingerprint of the plugin sources against the stamp kept in the cache directory and re-materializes the cache in place under the same version — exactly the step `/plugin update` skips when the version is unchanged — so those two commands are only for release installs.

### Serena hooks (gated)

The plugin also ships optional Serena code-intelligence hooks: a PreToolUse remind on `read`/`grep` (and serena tool calls) that nudges the model toward symbolic tools after a burst of raw reads/greps — a short deny + nudge, at most once per two minutes per session — and a SessionEnd cleanup of the session's hook state, `<project>/.serena/hook_data/<session-id>/`.

Both are double-gated no-ops unless the current session's project is serena-onboarded (`.serena/project.yml` found by walking up from the session cwd through the git toplevel) **and** `serena-hooks` resolves on `PATH`:

```sh
uv tool install git+https://github.com/oraios/serena@v2.1.0
```

The installed pin supplies `serena`, `serena-agent`, and `serena-hooks`; health checks and indexing use the installed `serena` binary rather than re-resolving a possibly different release through `uvx`.

The gate wrapper pins `SERENA_HOME=<repo>/.serena`: serena's default `~/.serena/hook_data` sits outside the session sandbox and serena swallows the write failure — without the pin the counters never persist and the hooks silently no-op. `.serena/hook_data/` is gitignored; state is per session id and removed at session end.

Two operational notes:

- **One channel per behavior.** If a repository's own `hooks.json` also carries a serena-remind entry, both fire and the shared counter double-counts. Keep the reminder in exactly one place — this plugin or the repo.
- Non-serena projects pay one ~50 ms gated node spawn per Read/Grep. Disable the plugin to opt out entirely; run `/plugin update` after a dsh-cc release to pick up hook changes.

### dsh-cc-writing — article writing, review, and language editing

Official plugin for article writing, article review, and language editing of Chinese and English articles. It provides three public skills — **`article-writing`** (plan an argument, draft the sections, revise the structure), **`article-review`** (report structure, logic, and prose findings without body changes), and **`language-editing`** (improve clarity, concision, and style with local edits) — plus the supporting **`writing-workflow`** skill, which holds the shared run protocol, schemas, profiles, and scripts and never appears as a separate task.

Install from inside a session, then restart:

```text
/plugin marketplace add dsh-cc/dsh-cc
/plugin install dsh-cc-writing@dsh-cc
```

Each run writes its brief, plan, reviews, edit proposals, and preservation checks on disk under a companion directory (`runs/<runId>/`; for `docs/articles/port.md` the default companion is `docs/articles/port.writing/`), with the body staying at the requested path. Ordinary mode needs no VWA setup and works without `dsh-cc-agents`; evidence mode uses the VWA runtime (see [VWA writing and review](/guide/vwa-writing)) and keeps its editorial report separate from the VWA report.

Updates follow the same two-command flow as the other plugins — a marketplace update alone does not update the installed plugin, and after `/plugin update dsh-cc-writing@dsh-cc` you restart dsh.

Key limits:

- No translation; no DOCX or PDF editing.
- One cooperative writer per body — use the default companion directory so the scripts reject a concurrent run.
- An editorial result never sets a VWA grade; only the VWA runtime and its user commands decide a review status.

### dsh-cc-shunt — keep bulk reads out of the main context

Ships two hard PreToolUse gates (Read and Bash) that block whole-file reads of large files and redirect to the `bulk-reader` / `code-writer` skills, which delegate to the plugin's cheap-lane workers — `shunt-reader` (answers questions across large files, returns a structured digest) and `shunt-writer` (generates tests/config/stubs to disk, returns only a confirmation). Only the digest or one-line confirmation reaches the main context.

Enable it in `settings.json`:

```json
{
  "enabledPlugins": { "dsh-cc-shunt@dsh-cc": true }
}
```

Configure via the top-level `"env"` object in settings.json:

| Variable | Default | Meaning |
| --- | --- | --- |
| `SHUNT_MIN_LINES` | `350` | Line-count threshold; whole-file reads above it are blocked |
| `SHUNT_MAX_BYTES` | `100000` | Byte threshold; blocks minified/one-line files regardless of lines |
| `SHUNT_DISABLED` | unset | Set to `1`/`true`/`yes` to disable both gates entirely |

The shunt workers pin `model: haiku`. If your deployment's haiku alias is unconfigured, the workers silently inherit the parent's route — everything works, but you get zero token savings. Configure the haiku alias for actual savings.

Subagent callers bypass both gates: a hook payload from a live subagent carries `agent_id` (injected by the hooks bridge, not settable through `tool_input`), so workers such as critic, executor, marathon, and the shunt workers read files freely. The Read gate also sniffs image magic bytes (PNG, JPEG, GIF, WEBP) and allows large images regardless of size; a large text file named `*.png` is still gated.

### cc-codex-bridge and cc-grok-bridge — approval-free lanes

Each bridge lets a session run exactly one canonical, locked-down invocation, `node <launcher> [--last] <prompt>`, with no permission prompt: a PreToolUse hook auto-allows that single command form, and every other shape falls back to the normal approval flow. The dsh outer sandbox stays the single write boundary (workspace plus temp areas).

| Plugin | Lane | Command |
| --- | --- | --- |
| `cc-codex-bridge` | Codex rescue. Codex runs with its internal sandbox off, because nested sandboxes cannot stack. | `/cc-codex-bridge:rescue` |
| `cc-grok-bridge` | Grok review. Grok's tool approvals are bypassed inside the run. | `/cc-grok-bridge:review` |

```text
/plugin install cc-codex-bridge@dsh-cc
/plugin install cc-grok-bridge@dsh-cc
```

- A SessionStart hook injects a `cc-codex-bridge:` or `cc-grok-bridge:` block stating whether the lane is **ARMED**, with the exact canonical invocation, or **NOT armed** with the reason. When the block is absent or NOT armed, the lane falls back to the approval-requiring path.
- For Grok, inline prompts must be single-line and must not start with `-`; multi-line or dash-leading prompts go through `--prompt-file <path>` (the Codex lane's `--prompt-file` rule is multi-line only), with the file inside the workspace or the canonical tmpdir. `--last` is used only when you explicitly ask to continue the previous run.
- For Grok, `grok login --device-code` writes `~/.grok/auth.json`, which the bridge seeds into a per-workspace shadow `GROK_HOME` for each run; an ambient `XAI_API_KEY` also passes through. The Grok lane has no turn cap; each successful run prints a `grok-review: session=… cost_usd=… turns=…` line on stderr. It was verified against grok 1.0.41.
- A non-empty `BASH_ENV` or `ENV` disarms the lane. In dsh-cc's own repo dev sessions arming is refused (`anchor-under-writable-root`).

**Security model.** Installing a bridge drops the human checkpoint for that one command form. The unattended CLI may run any subprocess the outer sandbox permits, including git push, ssh, cloud CLIs, and unlimited networking; only the filesystem write boundary holds. A hostile prompt or repository content can read the shadowed credential. Uninstalling or disabling the plugin is the kill switch.

### dsh-cc-math — mathematical research with Lean 4

Official plugin for mathematical research. It ships one skill — **`math-research`** (`/plugin install dsh-cc-math@dsh-cc`) — that turns a natural-language proposition into a Lean 4 statement with a graded fidelity record, searches for a proof under a fixed budget against Mathlib premise retrieval, and runs discovery loops gated by an independent evaluator. The Lean kernel is the only proof authority; fidelity checks are graded, not assumed.

Node 24 is recommended: premise retrieval and the experience store use `node:sqlite` with FTS5, and the scripts fail closed with a version diagnostic when it is absent instead of degrading silently. The plugin provisions a pinned Lean 4 and Mathlib once into `.math/env/` inside the workspace — the only networked step, and nothing is written to your home directory. Python `>=3.10` with `sympy` is optional for computational checks: without it `computation_verified` is `not-applicable`, never `pass`.

### dsh-cc-mode — the dsh-cc operating mode

Adds the dsh-cc operating mode, activated by typing `/dsh-cc-mode` (`/plugin install dsh-cc-mode@dsh-cc`): plan-first gating, three-seat review for irreversible or expensive choices, evidence discipline, and playbook-routed work across 8 playbooks — `investigation`, `bug-fix`, `feature`, `refactoring`, `design-doc`, `ship-pr`, `long-run`, and `pause-safely`. It also ships a worker contract for plain subagents.

Irreversible actions are enumerated, and only the top-level in-mode agent may execute them, after the operator confirms the exact action at the point of execution. There is no persistent mode flag: the mode's state is the conversation context, the todo list, and a goal objective when a long run is active, so typing `/dsh-cc-mode` again re-establishes it.

## Authoring a plugin

A minimal Claude Code plugin is a directory with a manifest and the component directories you actually use. Per the loader's resolution rules, either manifest location works, and everything except the name is optional:

```text
my-plugin/
  .claude-plugin/
    plugin.json        # name (kebab-case, required), version, description, author
  commands/            # optional; one slash command per .md file
    review.md
  agents/              # optional; agent definition files
  skills/              # optional; SKILL.md directories
  hooks/
    hooks.json         # optional; per-event hook map
  .mcp.json            # optional; inline mcpServers alternative
```

Notes for authors:

- `name` is the only mandatory manifest field and must be kebab-case.
- If the manifest omits `commands`, the loader scans `commands/*.md`; nested subdirectories of `commands/` are skipped.
- Skills follow the `SKILL.md` conventions described in [Skills](/guide/skills).
- Components whose seams are unavailable are reported `skipped` rather than breaking the load, so you can ship a plugin incrementally.

## Next

- [Skills](/guide/skills) — how `SKILL.md` skills work, including those mounted from plugins.
- [Subagents](/guide/subagents) — agent definitions and dispatch, including plugin-provided agents.
- [Extension formats](/reference/extension-formats) — the on-disk formats dsh-cc reads.
- [Settings](/reference/settings) — the settings cascade, including `enabledPlugins`.
