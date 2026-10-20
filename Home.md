# RepoWeave — Agent Harness Studio

**Generate a repository-aware agent harness for GitHub Copilot, Claude Code and Codex, from inside VS Code.**

RepoWeave scans an Angular or React project, builds an evidence profile of how it is really structured, and writes agents, skills, prompts and instructions that match that profile. Nothing is written until you have previewed every file and confirmed.

![VS Code 1.99+](https://img.shields.io/badge/VS%20Code-1.99%2B-007ACC?logo=visualstudiocode&logoColor=white)
![Version 0.1.5](https://img.shields.io/badge/version-0.1.5-0f172a)
![MIT License](https://img.shields.io/badge/license-MIT-2563eb)

Created and maintained by **Roshan Mali**. Publisher id: `roshanmali1205` (extension id `roshanmali1205.repoweave`).

> **Install:** available on the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=roshanmali1205.repoweave). In VS Code, search for **RepoWeave** in the Extensions view, or run `ext install roshanmali1205.repoweave`.
>
> **Status:** early release (0.1.x). The extension's automated tests use a mocked VS Code API, so report anything unexpected in real editors. See [Known limitations](#known-limitations).

---

## Contents

1. [What problem it solves](#what-problem-it-solves)
2. [Key guarantees](#key-guarantees)
3. [Quick start](#quick-start)
4. [How it works](#how-it-works)
5. [What the scan records](#what-the-scan-records)
6. [Generated files](#generated-files)
7. [Agents and skills](#agents-and-skills)
8. [Commands](#commands)
9. [Command line](#command-line)
10. [Settings](#settings)
11. [Safety and write model](#safety-and-write-model)
12. [Optional integrations](#optional-integrations)
13. [Troubleshooting](#troubleshooting)
14. [Project structure and development](#project-structure-and-development)
15. [Known limitations](#known-limitations)
16. [Further reading](#further-reading)

---

## What problem it solves

Generic agent configuration does not know your repository. Hand-written instructions drift, copy-pasted agent files name the wrong folders, and every coding assistant wants its own format.

RepoWeave reads the repository once, records what it can prove (with file paths and line numbers), and renders the same profile into each host's native files. The same profile and options always produce the same output, so a refresh after a project change is a small, reviewable diff.

## Key guarantees

| Guarantee | What it means |
| --- | --- |
| **Local scan** | Inventory, lockfile versions and syntax parsing happen on your machine. |
| **No project code is executed** | Analysis never runs npm scripts, imported config modules, tests, Git checkouts or remote writes. Scripts are recorded as descriptors marked `not-run`. |
| **Preview before write** | Apply writes only the plan you reviewed. |
| **Conflict protection** | Hash conflicts, edited managed blocks and drift since the preview stop the write before any file changes. |
| **No daemon, no credentials** | RepoWeave stores no tokens or API keys and runs nothing in the background. |
| **Application source is never touched** | Writes are limited to an allow-list of harness paths. |

---

## Quick start

1. **Install.** Search for **RepoWeave** in the VS Code Extensions view and click **Install** (or run `ext install roshanmali1205.repoweave`). Alternatively, choose `...` → **Install from VSIX…** with a VSIX built by `npm run package`.
2. **Open the studio.** Open an Angular or React folder, trust the workspace, then click **RepoWeave** in the status bar (or run **RepoWeave: Open Harness Studio**).
3. **Choose your assistant.** Run **RepoWeave: Choose Coding Assistants** and pick Copilot, Claude Code, Codex, or several.
4. **Generate.** Run **RepoWeave: Generate Harness (All Steps)**. It analyzes, previews, asks for one confirmation, writes, then validates.
5. **Review architecture in your assistant.** Run **RepoWeave: Copy Architecture Review Prompt** and paste it into your coding assistant. It writes `.repoweave/semantic.json`.
6. **Preview again.** Feature agents and the remaining facts are regenerated from `semantic.json`.

Prefer to go step by step? Use **Analyze → Preview → Apply** in the studio. The highlighted card (and the status bar) always names the next step.

**Requirements:** VS Code 1.99 or later, a trusted local (or remote-host) filesystem workspace. Virtual workspaces are not supported. Node.js on `PATH` is only needed for the CLI and the optional freshness hook.

---

## How it works

![Scan, Profile, Preview, Apply, your coding assistant](https://github.com/RoshanMali1205/repoweave/raw/HEAD/images/how-it-works.png)

| Stage | What happens |
| --- | --- |
| **1. Scan** | Builds a file inventory (`git ls-files` when available, otherwise a filesystem walk honouring nested `.gitignore`), reads configuration and parses source syntax. |
| **2. Profile** | Findings go to `.repoweave/profile.json` with paths, line numbers, coverage counts, omitted files and explicit unknowns. |
| **3. Preview** | The generator builds the harness in memory and marks each file `create`, `update`, `unchanged` or `conflict` against disk and the previous manifest. |
| **4. Apply** | With no conflicts and no drift, files are written under a lock with backups and rollback. |
| **5. Review** | Your coding assistant runs the harness-builder agent and writes `.repoweave/semantic.json`. Preview again to pick it up. RepoWeave never writes `semantic.json` itself. |

### What each layer can and cannot establish

| Layer | Establishes | Cannot establish alone |
| --- | --- | --- |
| **Static scan** | Inventory, nested manifests, resolved framework versions, tsconfig inheritance and aliases, route entries, main files, decorator metadata, provider scopes, styles, tooling | Business behaviour, library precedence, whether every route truly loads lazily, full API data flow |
| **Optional AI review** | Evidence-bound observations about files you select | Whole-repository understanding from a small sample; guaranteed correctness |
| **Host architecture review** | Feature domains and remaining facts, recorded in `semantic.json` | Automatic certification — findings still need project validation |

---

## What the scan records

- **Inventory.** First-party files, nested `package.json` manifests, Angular workspace and Nx project roots, JSONC config and local `tsconfig` inheritance. Framework versions come from `package-lock.json` (npm) and `pnpm-lock.yaml` (pnpm).
- **Syntax.** The TypeScript compiler API parses JS/TS for imports, dynamic imports, Angular `@Component` / `@NgModule` / `@Injectable` metadata (standalone flags, `providedIn`), bootstrap calls, lazy route signals (`loadComponent`, `loadChildren`), React hooks and `'use client'` directives.
- **Ownership.** Each file belongs to the longest matching project root, so mixed and nested Angular/React repos keep separate profiles. Relative imports and local `paths` / `baseUrl` aliases become import edges; an alias with no local file stays unresolved.
- **Routes and main files.** Angular route objects, React Router `<Route>` entries and Next `app/` / `pages/` files are recorded with evidence and confidence. Entry, root-route, app-config and most-imported files are identified the same way. Spec and test files are not counted.
- **Scripts.** Recorded in `commands.json` as argument-array descriptors marked `not-run`; shell bodies are not copied into instructions.

**Scan budgets:** 4,000 source files by default (`repoweave.maxSourceFiles`, up to 20,000), 50,000 files total inventory, 512 KiB per source read, about 32 MiB of source-content scanning. Omitted files are listed in the report.

---

## Generated files

Shared context always lives under `.repoweave/`. Each selected host also gets native files:

| Target | Agents | Skills | Rules and instructions |
| --- | --- | --- | --- |
| **GitHub Copilot** | `.github/agents/{prefix}-*.agent.md` | `.github/skills/{prefix}-*/SKILL.md` | `.github/copilot-instructions.md`, scoped `.github/instructions/{prefix}-*.instructions.md`, prompts in `.github/prompts/{prefix}-*.prompt.md` |
| **Claude Code** | `.claude/agents/{prefix}-*.md` | `.claude/skills/{prefix}-*/SKILL.md` | `CLAUDE.md` and scoped `.claude/rules/{prefix}-*.md` |
| **Codex** | `.codex/agents/{prefix}-*.toml` | `.agents/skills/{prefix}-*/SKILL.md` | `AGENTS.md`; per-project rules linked from `.repoweave/architecture.md` |

**Prefix.** `{prefix}` is derived from the root `package.json` name (scope stripped, kebab-case, max 40 characters), then the folder name, then `project`. Override with `repoweave.agentPrefix` or `--prefix`. Unsafe values are rejected. Files from an earlier `rw-*` harness are retained, not deleted.

**Multiple targets.** Skills are written once to a shared location to avoid duplicate names: `.agents/skills/` if Codex is selected, otherwise `.claude/skills/`. Root instruction files link those skills explicitly. Some clients do not auto-discover another client's skill folder, so for the cleanest native discovery select only the host you actively use.

**Managed blocks.** The root instruction files (`copilot-instructions.md`, `CLAUDE.md`, `AGENTS.md`) get only a small block between `<!-- repoweave:start -->` and `<!-- repoweave:end -->`. Text outside the block is preserved.

### The `.repoweave/` folder

| File | Purpose |
| --- | --- |
| `profile.json` | Evidence profile |
| `architecture.md` | Readable architecture evidence report |
| `commands.json` | Project scripts as descriptors (never run) |
| `rules/<project-id>.md` | Per-project rules derived from the profile |
| `harness.md` | Delivery harness: routes, handoffs, ownership, gates, bounded repair |
| `scan-contract.md`, `BOOTSTRAP.md`, `integrations.md` | Discovery contract, bootstrap workflow, MCP onboarding guide |
| `catalog.md`, `SETUP.md`, `integration-status.json` | Catalog, setup notes, integration choice |
| `semantic.schema.json`, `semantic.example.json` | Schema and example for your review output |
| `semantic.json` | **Yours.** Written by your coding assistant. Never created or replaced by Preview/Apply; not in the manifest |
| `prompts/*.md` | Plain task prompts for hosts without Copilot prompt files |
| `ai-observations.json` | Only after an AI review |
| `scripts/freshness.cjs` | Only when hooks are enabled |
| `manifest.json`, `backups/` | Written by Apply |

---

## Agents and skills

### Always generated

| Agent | Purpose | Tools |
| --- | --- | --- |
| `{prefix}-orchestrator` | Coordinates scoped delivery with evidence-based handoffs | Full; delegates to the others |
| `{prefix}-planner` | Plans a feature against the repository architecture | Read-only (may write the design doc) |
| `{prefix}-researcher` | Maps architecture, resolves dependency questions, starts defect investigations | Read-only |
| `{prefix}-implementer` | Implements scoped changes following local patterns | Full |
| `{prefix}-ui-specialist` | Scoped styling and responsive behaviour | Full |
| `{prefix}-test-generator` | Creates missing behaviour-focused tests | Full |
| `{prefix}-test-fixer` | Repairs existing tests from observed failures | Full |
| `{prefix}-reviewer` | Reviews a working-tree diff or pull request; does not merge | Read-only |
| `{prefix}-harness-builder` | Records the semantic review in `.repoweave/semantic.json` | Full |

A defect flows **researcher → implementer or test-fixer → reviewer**.

### Conditional agents

| Agent | Added when |
| --- | --- |
| `{prefix}-integration-specialist` | Azure DevOps or Jira is requested — fetches the work item before planning via the host's MCP connection |
| `{prefix}-design-reviewer` | Figma is requested or detected — compares an implementation to a supplied design (read-only) |
| `{prefix}-a11y-label-fixer` | Sonar is detected — fixes inputs lacking an accessible label |
| `{prefix}-feature-{slug}` | One per entry in `semantic.json` `domains` |

Read-only roles drop edit and execute tools (Claude: Read, Glob, Grep; Codex: read-only sandbox). Enforcement belongs to the host, and no model is pinned.

### Skills

Always included: architecture discovery, bootstrap, deliver, design document, MCP onboard, missing tests, quality review, scaffold, system refresh, test run, test triage. The design-compliance skill ships only with the design reviewer.

### Task prompts

Planning, delivery, missing tests, failing tests, change review, codebase audit, design document, and the semantic (bootstrap) review.

---

## Commands

Open the studio from **RepoWeave: Open Harness Studio**, the status-bar item, or a right-click on the repository root in the Explorer.

| Command | Description |
| --- | --- |
| **Open Harness Studio** | Opens the studio; highlighted card is the next step, proposed files open as diffs |
| **Generate Harness (All Steps)** | Analyze → preview → one confirmation → write → validate |
| **Analyze Repository** | Scans and opens the architecture evidence report |
| **Preview Harness** | Builds the harness in memory and shows changes and diffs |
| **Apply Previewed Harness** | Writes the reviewed preview after a confirmation dialog |
| **Analyze Selected Files with AI** | Sends selected, redacted files to a VS Code language model for evidence-bound observations |
| **Copy Architecture Review Prompt** | Copies the bootstrap prompt for your coding host |
| **Validate Installed Harness** | Checks files against the manifest, syntax and cross-references; opens a report |
| **Connect Azure DevOps or Jira** | Records your tracker choice for the next preview (no sign-in, no API calls) |
| **Choose Coding Assistants** | Saves the host selection for this workspace |
| **Open Settings** | Hooks, prefix and scan limit |
| **Resolve Preview Conflicts** | Per file: **Keep mine** or **Use proposal** (Claude settings can only be kept) |
| **Recover Interrupted Write** | Restores from backup, or clears a stale lock after a finished write |
| **Remove Harness** | Deletes generated files that still match the manifest |

### Status bar steps

Start → Preview → Apply → *N conflicts* → Review. Apply stays unavailable until a preview has changes and every conflict has a choice. Unchanged files are hidden until you choose **Show unchanged**.

### Good to know

- Changing a RepoWeave setting discards the current preview. Preview again before applying.
- If editors overlapping the preview have unsaved changes, RepoWeave offers to save and re-preview instead of writing.
- In a multi-root workspace you choose the repository for each command.
- If the custom agent list does not refresh after Apply, reload the coding client.
- **Remove Harness** keeps hand-edited files, text outside managed blocks, `semantic.json` and backups.

---

## Command line

The same engine runs outside VS Code via `scripts/cli.js`. Install runtime dependencies once:

```powershell
npm ci --omit=dev --ignore-scripts
```

| Action | Behaviour |
| --- | --- |
| `scan` | Prints the architecture evidence report. Writes nothing |
| `preview` | Prints proposed files and statuses as JSON. Writes nothing |
| `apply` | Writes the preview only with `--yes`. Conflicts stop it first |
| `validate` | Prints validation JSON; non-zero exit when it fails |
| `recover` | Restores an interrupted apply or removes a stale lock |
| `remove` | Deletes the installed harness; requires `--yes` |

**Options:** `--project PATH` (default: current dir) · `--target copilot|claude|codex|all|a,b` (default `copilot`) · `--hooks` · `--integrations azure,jira,figma` · `--prefix SLUG` · `--yes`.

```powershell
# Architecture evidence report
node scripts/cli.js scan --project C:\work\my-angular-app

# Preview, then apply a Copilot harness
node scripts/cli.js preview --project C:\work\my-angular-app --target copilot
node scripts/cli.js apply   --project C:\work\my-angular-app --target copilot --yes

# Every host, with hook and Azure DevOps + Figma templates
node scripts/cli.js preview --project C:\work\my-react-app --target all --hooks --integrations azure,figma

# Validate what is installed
node scripts/cli.js validate --project C:\work\my-angular-app
```

Run `apply` with the same options you previewed. The CLI uses the default 4,000-file limit and the same conflict checks as the extension.

---

## Settings

| Setting | Default | Description |
| --- | --- | --- |
| `repoweave.targets` | `["copilot"]` | Any of `copilot`, `claude`, `codex` |
| `repoweave.includeHooks` | `false` | Adds a read-only SessionStart freshness hook. Written to `.claude/settings.json` when Claude is a target, otherwise `.github/hooks/repoweave.json` for Copilot. No Codex hook config is emitted. The hook runs no app scripts, makes no network calls and writes nothing to the workspace |
| `repoweave.maxSourceFiles` | `4000` | 1–20,000 first-party files analyzed per scan |
| `repoweave.agentPrefix` | *(empty)* | Name prefix for generated agents, skills, prompts and scoped instructions. Empty derives it |

An existing `.claude/settings.json` produces a merge conflict instead of being overwritten — choose **Keep mine** and merge the proposed hook by hand.

---

## Safety and write model

- **Preview first.** Apply writes only the reviewed plan, restricted to an allow-list of harness paths.
- **Conflict detection.** Generated files are tracked by content hash in `.repoweave/manifest.json`. A file RepoWeave did not create, or one edited after generation, is a conflict; so is a managed block changed outside RepoWeave.
- **Drift checks.** Apply rechecks hashes of scanned inputs, every destination and the manifest. Any change since the preview invalidates the plan; unsaved editor buffers also block Apply.
- **Guarded writes.** Lock at `.repoweave/write.lock`, backups and a transaction journal under `.repoweave/backups/`, each file written via temp sibling + rename, manifest written last. A failure rolls back completed writes.
- **Path safety.** Paths outside the workspace and symlinks are rejected. Secret files are excluded from the inventory: `.env*`, `.npmrc`, `.netrc`, `.git-credentials`, private keys, certificates, keystores.
- **AI boundaries.** Optional and user-initiated. You select the files, inspect the redacted context (max 60,000 characters) and choose a model exposed through the VS Code Language Model API. Redaction is heuristic, not a guarantee. Observations cannot run commands or replace files.
- **Refresh.** Re-run Analyze and Preview after project changes: unchanged files update cleanly, edited files surface as conflicts.
- **Deselected targets.** Their outputs are retained and listed, not deleted automatically.

---

## Optional integrations

RepoWeave does **not** sign in to, store tokens for, or call Azure DevOps, Jira or Figma. It generates templates that rely on an MCP connection your coding host already has.

- **Azure DevOps / Jira** → adds the integration-specialist agent so the host fetches the work item before planning. The studio stores one tracker choice; the CLI flag can request both.
- **Figma** → adds the design-reviewer agent and the design-compliance skill.
- A listed integration is a *request*, not proof of access. See `.repoweave/integrations.md` in a generated harness for the onboarding guide.

---

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| Agents don't appear after Apply | Reload the coding client |
| Apply is greyed out | Run Preview; resolve every conflict (Keep mine / Use proposal) |
| "Conflict" on a file you edited | Expected. Keep mine, or Use proposal to overwrite with the generated version |
| Apply failed or was interrupted | Run **Recover Interrupted Write** (or `node scripts/cli.js recover`) |
| Old extension behaves differently | Uninstall `roshanmali.repoweave` (the pre-0.1.5 publisher id) before installing `roshanmali1205.repoweave`; a locally installed VSIX can shadow the Marketplace version |
| Skills not found with several targets | Skills are shared in one folder; follow the links in the root instruction file, or select a single host |
| Files missing from the report | Raise `repoweave.maxSourceFiles` (omitted files are listed in the report) |
| Extension disabled | Trust the workspace; untrusted and virtual workspaces are unsupported |

---

## Project structure and development

```text
repoweave/
├── package.json          Extension manifest, commands, settings, scripts
├── src/
│   ├── extension.js      Trust, studio panel, commands, diffs, AI consent
│   └── core/
│       ├── fs.js         Path boundaries, symlinks, inventory, ignore, redaction
│       ├── scanner.js    Manifests, aliases, routes, main files, ownership
│       ├── template.js   Placeholder renderer and profile context
│       ├── semantic.js   Read-only loader/schema for semantic.json
│       ├── prefix.js     Agent-name prefix
│       ├── generator.js  Template-backed host files and hook opt-in
│       ├── writer.js     Preview, conflicts, managed blocks, validation, journaled apply, rollback
│       └── ai.js         Bounded context and evidence checks for AI observations
├── scripts/cli.js        Portable CLI on the same engine
├── resources/            Templates (agents, skills, prompts, instructions), harness.md, BOOTSTRAP.md, freshness hook
├── images/               Diagrams and studio recording
├── docs/                 Architecture, comparison, roadmap, sources, validation
└── test/                 Node test suite
```

RepoWeave is plain CommonJS JavaScript with no build step; the TypeScript compiler API is used only to parse target projects.

```powershell
npm ci --ignore-scripts
npm test          # node --test test/*.test.js
npm run check     # syntax check of extension, core modules and CLI
npm run package   # build the VSIX with vsce
```

Press **F5** in the source project to start an Extension Development Host (`.vscode/launch.json`). CI runs on Windows, Linux and macOS.

**Contributing tip:** improve the templates in `resources/templates/` and `src/core/generator.js`, not a generated harness by hand. Keep wording conditional on detected facts so output stays generic across projects.

---

## Known limitations

- Early release: automated tests use a mocked VS Code API, and discovery in real Copilot, Claude Code and Codex clients has not been verified end to end.
- No background daemon or independent multi-agent scheduler — agent execution comes from the coding host.
- Static analysis cannot establish full business understanding; semantic review is still needed and AI review covers only selected files.
- Package-based `tsconfig` `extends`, decorator namespace imports and complex computed metadata can stay unresolved. Angular implicit standalone behaviour is inferred only when the version resolves from a lockfile.
- Hooks are a preview feature in some hosts; no Codex hook configuration is emitted.
- No built-in Jira, Azure DevOps or Figma client; MCP auth happens in the host.
- **Remove Harness** does not delete retained files from earlier targets that are no longer in the manifest.
- Windows-specific edge cases and real editor interactions still need testing.

---

## Further reading

- [README](https://github.com/RoshanMali1205/repoweave#readme)
- [Architecture](https://github.com/RoshanMali1205/repoweave/blob/HEAD/docs/ARCHITECTURE.md) — pipeline, modules, ownership, write model, tool permissions, AI boundaries
- [Comparison](https://github.com/RoshanMali1205/repoweave/blob/HEAD/docs/COMPARISON.md) — earlier kits and design decisions
- [Roadmap](https://github.com/RoshanMali1205/repoweave/blob/HEAD/docs/ROADMAP.md) — capability status and next work
- [Validation](https://github.com/RoshanMali1205/repoweave/blob/HEAD/docs/VALIDATION.md) — what is and isn't tested
- [Sources](https://github.com/RoshanMali1205/repoweave/blob/HEAD/docs/SOURCES.md) — official API and format references
- [Changelog](https://github.com/RoshanMali1205/repoweave/blob/HEAD/CHANGELOG.md)
- [Report an issue](https://github.com/RoshanMali1205/repoweave/issues)

Released under the [MIT License](https://github.com/RoshanMali1205/repoweave/blob/HEAD/LICENSE). Copyright © 2026 Roshan Mali.
