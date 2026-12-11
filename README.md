# skill_pack

Personal collection of [Claude Agent Skills](https://support.claude.com/en/articles/12512176-what-are-skills) — folders of instructions, scripts, and resources that Claude Code / OMP / Claude.ai load dynamically for specialized tasks. Most skills here are authored in this repo; `notebooklm` is vendored from a third-party package and should never be hand-edited (see [`yt_research_for_cc/README.md`](yt_research_for_cc/README.md)).

Skills are grouped by category folder. [`yt_research_for_cc/`](yt_research_for_cc/README.md) has its own README covering that pipeline's dependencies; the other categories don't have one — check the individual skill's `SKILL.md` for what it needs.

## Capabilities

- `agent-skills`: Personal collection of Claude Agent Skills grouped by category
- `repo-maintenance-loops`: Bounded unattended loops for backlog, deduplication and dependency work

## Categories

### [`my_loops/`](my_loops) — autonomous repo-maintenance loops

Bounded, unattended "work the backlog" loops for the Rusty-Mill/baileyrd platform repos — assess or triage, check for existing coverage before writing anything, act (issue → implement → PR → green CI → merge → sync), repeat until done.

| Skill | Does |
|---|---|
| [`parity-loop/`](my_loops/parity-loop) | Closes capability gaps against a reference API/spec: assess → check sibling repos for something to port → file issues → implement/port → PR → merge → repeat. |
| [`dedupe-loop/`](my_loops/dedupe-loop) | Finds duplicate/near-duplicate implementations across repos and proposes hoisting the genuine duplicates into a shared platform module. |
| [`sovereignty-loop/`](my_loops/sovereignty-loop) | Audits external dependencies, checks whether the platform ecosystem already covers the same capability, proposes swap-to-internal or a scoped hand-rolled replacement. |
| [`repo-inspector/`](my_loops/repo-inspector) | Dry-run only: ports `dedupe-loop`'s clustering/classification and `sovereignty-loop`'s dependency detection to work *within* one Cargo workspace (the RustyMill monorepo) instead of across repos. Produces one `repo-inspector-report.md` — duplication clusters plus sovereignty findings — with no issues, PRs, code changes, or auto-merge; every row is left for human review. |
| [`implementation-merge/`](my_loops/implementation-merge) | Picks up where `dedupe-loop`/`repo-inspector`'s `convergent-but-diverged` classification stops: given 2+ already-identified candidate implementations, classifies mergeability, then proposes an actual merged implementation combining the best of each — dry-run only, a `MERGE-PROPOSAL.md` plus scratch source, nothing written into a candidate's real path. Never silently drops an item from a losing candidate. |
| [`issue-loop/`](my_loops/issue-loop) | Clears a target repo's open GitHub issue backlog end-to-end — triage, reuse-check, implement, PR, merge on green CI, repeat. |
| [`repo-config/`](my_loops/repo-config) | Scans a repo and applies the standard governance file set (PR/issue templates, README, CONTRIBUTING, SECURITY, CHANGELOG, ARCHITECTURE, ADR seed, `.gitattributes`). |
| [`docs-loop/`](my_loops/docs-loop) | Reviews a repo's docs against what the code actually does now — ground truth from the tree first, then a classified `docs-audit.md` checkpoint (stale / missing / orphaned / aspirational / unverifiable / accurate), then per-doc PRs. The currency counterpart to `repo-config`'s presence check. |
| [`rust-migration/`](my_loops/rust-migration) | Migrates a repo/application (any source language) to Rust: inventories every existing capability into a manifest where each item defaults REQUIRED, files one issue per capability, implements with parity tests, and won't report the migration done while any required item is unresolved. |

### [`yt_research_for_cc/`](yt_research_for_cc) — video research

Three skills chain into an unattended YouTube research pipeline — search, curate, and hand off to NotebookLM for analysis and deliverables. A fourth works a single video the other direction: deep enough to write documentation you can act on.

| Skill | Does |
|---|---|
| [`yt-search/`](yt_research_for_cc/yt-search) | Searches YouTube via `yt-dlp`, returns structured results with an engagement (views/subscribers) ratio. |
| [`notebooklm/`](yt_research_for_cc/notebooklm) | Full programmatic access to Google NotebookLM — notebooks, sources, chat, and every artifact type. Vendored from the third-party `notebooklm-py` package. |
| [`yt-pipeline/`](yt_research_for_cc/yt-pipeline) | Orchestrates the two above: topic → search → auto-select best videos → NotebookLM notebook → analysis → optional deliverable. |
| [`video-teardown/`](yt_research_for_cc/video-teardown) | Turns one video into a verified deliverable — captions plus triaged ffmpeg frames, then every reconstructed detail checked against official docs and marked on-screen vs reconstructed. |

### [`meta/`](meta) — tooling with skills as the subject matter

Evidence-grounded, report-before-write passes over skills themselves — closing
the loop on an existing skill's own instructions, opening one by turning session
experience into a new or updated skill, or drafting one from scratch with that
loop-closing step already built in. Mostly aimed at the skills in this repo;
`find-skills` is the exception, pointed at the external ecosystem instead.

| Skill | Does |
|---|---|
| [`skill-retro/`](meta/skill-retro) | Post-execution retrospective on a skill just used: reconstructs what actually happened against its stated steps, reports friction as findings with concrete proposed edits, applies only on approval, then versions and logs the target skill. |
| [`learn-it/`](meta/learn-it) | Distills a session's actual patterns/anti-patterns/gotchas into a new (or updated) skill matching this repo's own authoring conventions, reported for approval before anything is written. |
| [`my-skill-creator/`](meta/my-skill-creator) | This repo's own fork of Anthropic's `skill-creator` (draft → test → eval → iterate → optimize description → package), with `skill_pack`'s own authoring conventions applied automatically and a `skill-retro` wrap-up step built into every skill it drafts or improves by default. |
| [`find-skills/`](meta/find-skills) | Finds a skill someone else already wrote: checks the skills.sh leaderboard, searches `npx skills find`, and screens install count and source reputation before recommending. The only `meta/` skill pointed outward rather than at this repo. |
| [`context-audit/`](meta/context-audit) | Audits a Claude Code setup for token waste: a script scores MCP servers, skills, settings, effort, LSP, hooks, compaction and `.claudeignore`, then every CLAUDE.md rule is tested for defaults, contradictions, redundancy, bandaids and vagueness. Returns a 0-100 score with fixes ranked by impact. |
| [`zen/`](meta/zen) | Fortnightly declutter of a whole Claude setup (skills, agents, plugins, hooks, connectors, scheduled jobs, chats, artifacts): a read-only scan, one review page where the owner rules on each item, then only approved changes, archived rather than deleted and undoable. |

### [`web_dev/`](web_dev) — web framework code generation

Skills for generating applications in a specific web framework — reviewed
and imported from their own standalone repos, then maintained here going
forward.

| Skill | Does |
|---|---|
| [`datastar-pro/`](web_dev/datastar-pro) | Generates Datastar Pro web apps — attribute-driven reactivity (`data-*`, `$signals`, `@actions`), SSE server communication, Rocket components, Stellar CSS theming. Imported from [`baileyrd/datastar-pro-skill`](https://github.com/baileyrd/datastar-pro-skill)'s audited v1.0 milestone. |
| [`ui-ux-pro-max/`](web_dev/ui-ux-pro-max) | UI/UX design guidance from a local searchable database — styles, product palettes, font pairings, UX/accessibility rules, motion and chart patterns, 22 stacks — plus a generated, optionally persisted design system for a new product or page. Imported from `nextlevelbuilder/ui-ux-pro-max-skill` (MIT) and trimmed by ~2.7 MB. |

### [`dev_practices/`](dev_practices) — software design and coding discipline

Skills that shape *how* software gets built rather than maintaining a
particular repo — design guidance applied while a decision is live, and
structured review of what already exists.

| Skill | Does |
|---|---|
| [`unix-philosophy/`](dev_practices/unix-philosophy) | Applies Unix design philosophy in two modes: design mode (the `and` test, boundary format, output discipline, mechanism/policy split, failure behavior, earned complexity) and audit mode (eight dimensions scored Pass/Warn/Fail against cited evidence, findings ranked by the cost already being paid). Translates the principles to libraries, services, pipelines, and agent tools rather than quoting pipes at code that has none. |
| [`shell-ui-architecture-audit/`](dev_practices/shell-ui-architecture-audit) | Audits the *shell* of a UI — chrome, layout, navigation, command surfaces, theming, persistence, extensibility — across desktop, web, and terminal targets. Fifteen phases opened one at a time, runtime probes selected by detected shell type, verdicts cited against evidence, backlog ranked by CVSS-style severity. |
| [`webapp-reverse-engineer/`](dev_practices/webapp-reverse-engineer) | Deconstructs a running web application from client-observable signals — DOM, network traffic, JS bundles, headers — into a tech-stack report and optional rebuild blueprint. Scoped to the user's own access; observes how authorization is enforced rather than probing for a way past it. |
| [`microkernel-architecture-audit/`](dev_practices/microkernel-architecture-audit) | Audits a microkernel-style system across eight dimensions — core/plugin boundaries, IPC contracts, capability-based security, WASM sandbox integrity, plugin lifecycle, dependency inversion, async concurrency, test coverage — with archetype-aware language for Rust/Tauri and FastAPI targets plus a generic fallback. |
| [`project-expert/`](dev_practices/project-expert) | Builds an in-repo project expert (formerly `project-handoff`): a `<slug>-expert` subagent plus a path-scoped CLAUDE.md routing rule, backed by a handoff pack (SPEC, DECISIONS with provenance tags, pre-answered Q&A, OPEN_QUESTIONS), so threads ask it design questions and only intent, scope or taste reaches you. Works with or without a pack and a design chat: handoff mode from a chat, harvest mode from repo docs, merged PRs, remind-me and cards; checks open PRs for an existing pack first; points at an existing decision log instead of copying it; lists every unsourced open question. Refresh, resolve and migrate modes; cloud-safe fallback; acceptance checks. |

### [`diagrams/`](diagrams) — the diagram is the deliverable

Skills whose output is a picture rather than code, prose, or a change to a
repo. Distinct from `dev_practices/`, which reasons *about* software without
producing an artifact.

| Skill | Does |
|---|---|
| [`fireworks-tech-graph/`](diagrams/fireworks-tech-graph) | Generates technical diagrams as SVG (PNG via `rsvg-convert`) across 15 types — architecture, data flow, flowchart, sequence, agent/memory, comparison matrix, timeline, mind map, ER, network topology, and the UML set — in seven named visual styles, with per-type layout rules and a structural validator. Imported from `yizhiyanhua-ai/fireworks-tech-graph` (MIT). |
| [`visual/`](diagrams/visual) | Turns the current work into one self-contained HTML page with inline SVG diagrams — a branch recap (hunks pulled from git), a read-only plan, an explored folder/architecture, or a zoomable drill-down map of a skill pack — then audits its own output in headless Chrome for edge crossings and label overlap. Adapted from BuilderIO/skills and tt-a1i/archify (MIT). |
| [`canvas-design/`](diagrams/canvas-design) | Makes original static art (poster, cover, print) as one PNG/PDF: writes a short design philosophy for an invented movement, renders it in code with bundled OFL fonts, then refines rather than adds. Adapted from Anthropic's `canvas-design` (Apache-2.0). |

### [`writing/`](writing) — the document is the deliverable

Skills whose output is prose meant to be read by someone else: a finished,
self-contained document rather than code, a diagram, or a change to a repo.

| Skill | Does |
|---|---|
| [`chat-to-artifact/`](writing/chat-to-artifact) | Turns a chat discussion (live or a pasted transcript) into one polished, self-contained document for a reader who wasn't there: decisions with their reasons, outcomes, rejected options, open questions and action items, only what the chat settled, secrets stripped. Writes the Claude Docs format with all its elements (dated byline, tables, tasks, chips, inline SVG diagrams and charts, embedded images) as one offline HTML file any agent can produce, a live Claude Doc when that connector is present, or Markdown for repos. `embed_images.py` inlines images; `check_doc.py` checks the head, placeholders, remote resources and leaked keys. Agent-neutral: Claude, Codex, Gemini CLI, Cursor. |

### [`image_prompts/`](image_prompts) — the prompt is the deliverable

Skills whose output is a prompt for an image model: the skill studies the
input and writes the text, and the user runs it wherever they generate
images. Distinct from `diagrams/`, which renders the picture itself.

| Skill | Does |
|---|---|
| [`character-sheet/`](image_prompts/character-sheet) | Writes a tailored, model-agnostic prompt for a character turnaround sheet from a reference image or description: one detected style, visible traits only (unseen ones marked for the model to infer), seven views by default (four head closeups, three full-body) and overridable. Falls back to a generic reusable prompt when there is no reference. |

## Versioning

Every authored skill's `SKILL.md` frontmatter carries a `metadata.version` (quoted semver, bumped by hand on meaningful changes; never top-level, which claude.ai rejects on upload), and a `RELEASE_NOTES.md` next to it logs what changed and why — reverse chronological, one entry per change, modeled on `repo-config`'s original log. `notebooklm` is the one exception: it's vendored from `notebooklm-py`'s own release, carries that package's version instead, and isn't versioned independently here.

Skills with real environment requirements (a binary such as `yt-dlp` or `cargo`, the `gh` CLI, network access) also declare them in a `compatibility:` field, per the Agent Skills spec; a skill with nothing to declare omits it. The authoring checklist every skill here is held to — Anthropic's published best practices plus this repo's own conventions — is [`meta/learn-it/references/skill-authoring-conventions.md`](meta/learn-it/references/skill-authoring-conventions.md).

## Repo tooling

Five standalone scripts under `scripts/`, each usable on its own or chained — `install_skills.py` and `build_skill_zips.py` both call `restore_exec_bits.py` automatically, so a plain `git add -A && python scripts/install_skills.py` (or `build_skill_zips.py`) is enough day to day.

### `scripts/install_skills.py`

Installs/updates/replaces every skill directly into Claude Code's `~/.claude/skills/<name>/`. OMP's own `claude` discovery provider (priority 80) reads that exact same tree automatically, so this one target covers **Claude Code and OMP together** — no separate OMP step. Mirrors each skill's contents: adds new files, updates changed ones, removes files no longer in the source.

```bash
git add -A
python scripts/install_skills.py [--dry-run] [--target DIR]
```

`claude.ai` and Claude Desktop have no scriptable install path — both only accept a Skill ZIP through their own Settings UI — so they're out of scope for this script; use `build_skill_zips.py`'s output and upload by hand.

### `scripts/build_skill_zips.py`

Packages every skill (any directory containing a `SKILL.md`) into an installable, version-tagged zip under `zip/` at the repo root (e.g. `zip/dedupe-loop-v<version>.zip`, taking the version from that skill's own `metadata.version`; `notebooklm.zip` has no version suffix since it isn't versioned here). Each archive's single top-level entry is the skill directory itself, matching the [Skills API upload format](https://platform.claude.com/docs/en/build-with-claude/skills-guide) so an archive can be uploaded as-is to claude.ai / Claude Desktop / the Skills API.

```bash
git add -A
python scripts/build_skill_zips.py
```

`zip/` is generated output and is gitignored, not committed.

### `scripts/retro_reminder.py`

A `PostToolUse` hook on the `Skill` tool, wired in [`.claude/settings.json`](.claude/settings.json). Thirteen skills here end with "run a `meta/skill-retro` pass on yourself"; measured across this repo's own use that step fired **zero times out of two opportunities** — forgotten twice, and the user had to ask both times. Instructions that reliably don't happen are the same problem as a doc claiming something untrue, so this wires the reminder rather than restating it.

Narrow on purpose: silent for skills with no retro step, silent for `skill-retro` itself (its own step 6 handles that, and reminding it would be the recursion its guard exists to stop), and it says the retro fires when the *run* ends rather than after every invocation. Exits 0 and prints nothing on any error — a broken reminder must never break a skill call.

**Two limits worth knowing.** It's project-scoped, so it fires when you're working *in this repo*; using one of these skills against an external target repo from elsewhere won't trigger it (copy the same block into `~/.claude/settings.json` for that). And a hook can only remind — it removes "I forgot" as a failure mode, which is the one that actually occurred, but it can't make the retro run.

### `scripts/check_repo.py`

The five checks CI runs, runnable locally with `python3 scripts/check_repo.py` (or `--only <name>` for one). Each exists because the thing it checks for actually broke here and cost a PR to fix — exec bits (18 scripts shipped non-executable), line endings, doc references, skill manifests (including the 1024-character `description` limit claude.ai enforces on upload — five skills shipped over it and were rejected one at a time at upload, since no local tool reads frontmatter — the 500-line `SKILL.md` body ceiling from Anthropic's authoring guide, which two skills were over by 2–3× before anything measured it, and a 20,000-byte (~5,000-token) body ceiling, which my-skill-creator was over at 490 lines), packaging. CI also runs the spec's reference validator, `skills-ref`, on every skill. The script's own docstring names the failure behind each one.

`doc-refs` runs `my_loops/docs-loop`'s `check_references.py` against `docs-refs-baseline.tsv`, so it fails on *new* broken references only. The baseline exists because this repo has a permanent structural false-positive class — most docs here describe *other* repos — and a check that's red on day one gets ignored. Every baseline entry carries a written reason; entries that stop matching are reported as stale.

### `scripts/restore_exec_bits.py`

This repo runs with `core.fileMode=false` and is worked on from Windows, so `git add` never derives a file's executable bit from the OS — a new, moved, or copied file lands in the index as `100644` even when it's meant to be run. Two independent signals fix that, same precedence `build_skill_zips.py` uses:

1. **A shebang** — decisive on its own, and the only signal that catches a *genuinely new* script. Signal 2 can't: a brand-new file has no prior blob to match, so until this check existed every new script shipped non-executable unless someone remembered `chmod +x` before `git add`. 18 tracked scripts were in exactly that state when it was added.
2. **Content that was `100755` at `HEAD`** — matched by git blob sha, not path, so it survives renames and directory reshuffles. Still the only signal that helps an executable with no shebang.

It fixes the index *and* the file on disk. On a `core.fileMode=true` clone (any Linux/macOS checkout) fixing only the index leaves git reporting an unstaged `old mode 100755 / new mode 100644`, which the documented `git add -A` workflow then silently reverts.

Run standalone with `python scripts/restore_exec_bits.py [--dry-run]`, or let the other two scripts call it automatically.

### Line endings (`.gitattributes`)

Same root cause as the exec-bit problem above, different symptom: this repo is worked on from Windows, but its scripts are executed by Linux/macOS harnesses, and a `.sh` file that reaches disk with CRLF dies on its own shebang (`$'\r': command not found`). `.gitattributes` sets `* text=auto eol=lf`, which forces LF in the **working tree** on every platform — so a Windows checkout produces the same bytes a Linux one does, and anything copying files out of that checkout carries LF with it. `.skill`/`.zip` archives are marked `binary` so the rule can't touch them.

Adding the file doesn't retroactively fix a checkout that already has CRLF files, and it can't reach a copy that was already synced elsewhere. In an existing clone, run `git add --renormalize .` once; for a skill already installed under `~/.claude/skills/`, re-run `python scripts/install_skills.py` (or re-sync) to overwrite it.

## Install

- **Claude Code / OMP:** `python scripts/install_skills.py` (see above).
- **claude.ai / Claude Desktop:** build zips with `python scripts/build_skill_zips.py`, then Settings → Skills → upload the relevant `zip/<name>.zip`.
- **Manual:** copy any skill folder to `~/.claude/skills/<name>/` yourself.

## Architecture
See [ARCHITECTURE.md](./ARCHITECTURE.md) for how the repo is organized and why it doesn't use a service-style boundary pattern.

## Contributing
See [CONTRIBUTING.md](./CONTRIBUTING.md).

## Security
See [SECURITY.md](./SECURITY.md) to report a vulnerability.

## License
Internal — not for external distribution.
