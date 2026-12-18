# Changelog

All notable changes to this repo are documented here.
Format: Added / Changed / Deprecated / Removed / Fixed / Security, newest first.

## [Unreleased]
### Changed
- `dev_practices/project-expert` v2.3.0 — log first: decisions and questions
  go to remind-me's numbered log, and the pack's DECISIONS.md and
  OPEN_QUESTIONS.md are sealed exports of it; without remind-me the skill says
  so and leaves an open question to switch the pack later.
- `dev_practices/project-expert` v2.2.0 — reuses recorded answers: the
  routing rule checks the log before asking the user and never asks them to
  repeat an answer as a PR comment; harvest's `[stated]` needs a locator that
  shows the user wrote it, not a comment under a login agents share.
- `dev_practices/project-expert` v2.1.0 — commits every document the pack
  cites into the repo as Markdown (a chat link is not a readable source);
  acceptance checks each citation resolves. Pulled from the claude.ai account copy.
  Audits every repo with repo-config first and fills its gaps in the same PR.
### Added
- `image_prompts/character-sheet` (v1.0.0) — writes a tailored,
  model-agnostic image prompt for a character turnaround sheet from a
  reference image or description; seven views by default, overridable;
  generic fallback with no reference. 4-case Eval-Kit suite.
  Opens the `image_prompts/` category.
- `writing/chat-to-artifact` (v1.0.0) — turns a chat into a self-contained
  document in the Claude Docs format: one offline HTML file holding every
  Claude Docs element (diagrams, charts, images included) by default, a live
  Claude Doc via the connector, Markdown for repos. Check and image-inlining
  scripts, unit tests and a 4-case Eval-Kit suite. Agent-neutral.
  Opens the `writing/` category.
- `meta/context-audit` and `meta/zen` (v1.0.0) — Claude setup hygiene: a
  token-waste audit with a score, and a reviewed, reversible declutter.
  Imported from uploads; non-spec frontmatter dropped, retro steps added.
- `dev_practices/project-expert` v2.0.0 — `project-handoff` renamed and merged with
  the new expert builder. Adds a pack check first (incl. open PRs, by file
  names), an intake table, pointer-style DECISIONS for an existing log,
  branch-from-unmerged-docs-branch delivery, unreadable-source reporting,
  acceptance checks, and provenance fixes found by a blind dry run on
  portfolio_intelligence. Older entries below say `project-handoff`.
- `web_dev/ui-ux-pro-max` (v1.0.0) — UI/UX design database and design-system
  generator, imported from nextlevelbuilder/ui-ux-pro-max-skill (MIT). Dropped
  runtime-unused data, the data validator and the `google-fonts` domain
  (~2.7 MB); `SKILL.md` rewritten to repo conventions.
- `diagrams/canvas-design` (v1.0.0) — philosophy-first static art in PNG/PDF,
  adapted from Anthropic's example skill (Apache-2.0). `SKILL.md` cut from
  ~12 KB to ~4 KB; 10 of 54 bundled fonts kept, under `assets/fonts/`.
- `.gitattributes` marks `*.ttf` binary.
- Eval-Kit suites (`evals/suite.toml`, 3 cases each, with fixtures) for the 22
  skills that had none, so every skill can be run against a no-skill control
  with `python3 -m evalkit run <skill>/evals/suite.toml`. Skill files are
  unchanged; Eval-Kit leaves `evals/` out of the skill under test.
- `dev_practices/project-handoff` v1.3.0 — harvest and refresh modes (pack from
  repo docs, merged PRs, remind-me and cards, with quote-only `[stated]`),
  `<slug>-expert` with a cloud fallback and remind-me ToolSearch step, a root
  CLAUDE.md routing table, configurable pack root for monorepos, cloud smoke
  test, harvest evals. Corrects the claim that cloud sessions always load
  `.claude/agents/`.
- `dev_practices/project-handoff` v1.2.0 — in-repo `project-expert` subagent
  template and a CLAUDE.md rule that routes design questions to it before the
  user; supersedes the planned design-advisor mod.
- `dev_practices/project-handoff` v1.1.0 — records the design chat link in
  SPEC.md and the remind-me capture (`metadata.chat_url`).
### Fixed
- `docs-refs-baseline.tsv` accepts project-handoff's target-repo `docs/handoff/`
  paths; v1.0.0 merged with them flagged because the check skipped untracked files.
- `dev_practices/project-handoff` (v1.0.0) — chat→Claude Code handoff pack with
  provenance-tagged decisions, implementer Q&A, look-before-asking CLAUDE.md
  rule, remind-me capture, and a resolve mode for open questions.
- `check_repo.py`'s `manifests` check fails a `SKILL.md` body over 20,000 bytes
  (~5,000 tokens, the spec's budget and what Claude Code keeps after
  compaction). Four skills already over it are held at their current size in
  `BODY_BYTES_BASELINE` and may shrink but not grow. Admitted under ADR-0002:
  `my-skill-creator` passed the 500-line check at ~7k tokens.
- CI runs `skills-ref` (the Agent Skills reference validator, pinned 0.1.1) on
  every skill, and installs PyYAML so `tests/test_quick_validate.py` runs
  instead of skipping.
- `meta/my-skill-creator/references/claude-code-options.md`.
- `tests/test_build_skill_zips.py` covers `skill_version` reading
  `metadata.version`.
- `diagrams/visual` (v1.0.0) — `/visual` renders recap / plan / explore / map
  modes into one self-contained HTML page with inline SVG diagrams and a
  headless-Chrome self-check. Adapted from BuilderIO/skills and tt-a1i/archify
  (MIT). Brought to repo conventions on import: `>-` description, `version`,
  `compatibility`, `RELEASE_NOTES.md`, Contents list, wrap-up retro; skill-level
  README dropped.
- `scripts/check_repo.py`'s `manifests` check now also fails a `SKILL.md`
  whose body exceeds 500 lines — Anthropic's authoring-guide ceiling for the
  part of a skill that loads on every trigger. Admitted under ADR-0002 on a
  real failure: `webapp-reverse-engineer` was at 1273 lines and
  `my-skill-creator` at 720, found only by a hand audit. `tests/test_check_repo.py`
  covers the line counter and the repo-wide assertion.
- `compatibility:` frontmatter on the 14 skills with real environment
  requirements (`yt-dlp`, `ffmpeg`, `cargo`, `gh`/GitHub MCP, `jq`,
  `rsvg-convert`, `npx`), per the Agent Skills spec.
- `meta/learn-it/references/skill-authoring-conventions.md` gains an
  "Anthropic's authoring guidance, as applied here" section — the review
  checklist for any draft — and names the three places this repo deliberately
  departs from it (top-level `version`, noun-phrase names, the wrap-up retro).
### Changed
- `rust-migration` v1.4.2, `parity-loop` v1.5.2, `sovereignty-loop` v1.4.2 and
  `fireworks-tech-graph` v1.0.2 trimmed under the 20,000-byte body ceiling by
  moving detail into `references/`; `BODY_BYTES_BASELINE` is now empty.
- `my-skill-creator` v1.6.0: body under 20 KB; repo conventions moved to a
  reference. `learn-it` v1.3.2 documents the byte ceiling.
- Skill versions move from a top-level `version` to `metadata.version` (quoted
  semver) in all 23 authored skills. The Agent Skills spec allows six top-level
  keys and claude.ai upload, the Skills API and `package_skill.py` hard-error on
  any other. `check_repo.py` reads the new location and fails a top-level
  `version`; `build_skill_zips.py` reads it for archive names (unchanged);
  `quick_validate.py`'s allowlist is back to the spec's six and it rejects
  non-string `metadata` values. Skills whose only change is this move keep
  their version number. Closes the open question from #96.
- `my-skill-creator` v1.5.0: always-apply rules at the top of the body
  (compaction keeps only the start), use-case-first description, measured
  trigger tuning instead of "pushy" descriptions, Claude Code-only frontmatter
  guide. `learn-it` v1.3.1 and `skill-retro` v1.2.3 follow the version move.
- `diagrams/visual` (v1.0.0 → v1.0.1) — fixes from a first my-skill-creator eval
  pass: `--out DIR`, headless `xdg-open` crash, Google Fonts link removed from
  the template, doubled slug suffix. See the skill's `RELEASE_NOTES.md`.
- Repo-wide pass against Anthropic's current skill-authoring best practices
  and the Agent Skills spec. `dev_practices/webapp-reverse-engineer`
  (v1.1.0 → v1.2.0) and `meta/my-skill-creator` (v1.3.0 → v1.4.0) were split
  so their bodies fit the 500-line guide, with phases / the eval workflow /
  description optimization / environment notes moved into `references/` and
  linked one level deep; `webapp-reverse-engineer` also gains a copyable phase
  checklist with a loop-back rule. `my-skill-creator`'s Skill Writing Guide
  was rewritten to the current guidance (third-person descriptions,
  `compatibility`, Contents lists past 100 lines, degrees of freedom,
  verification loops, explicit dependencies, qualified MCP names, test on every
  model). Every reference file over 100 lines across 11 skills now opens with a
  `## Contents` list (40 files). `meta/learn-it` (v1.2.0 → v1.3.0) conventions
  updated as above, with the stale five-category/`need_to_productize/` text
  fixed. Patch bumps on the other 17 touched skills record the Contents lists
  and `compatibility` fields; each skill's `RELEASE_NOTES.md` has the entry.
  Not changed, deliberately: skill names stay noun phrases rather than the
  suggested gerunds (they're installed under those names), and `version` stays
  a top-level key rather than `metadata.version` (both local tools read it
  there; claude.ai has accepted it on every upload so far).
- `my_loops/repo-config` (v1.6.1 → v1.7.0) — findings from a `skill-retro`
  pass on a real run against `baileyrd/meshed`: `audit.sh`'s per-item
  presence check now requires non-empty (`-s`, not just `-f`), extending
  v1.4.0's CI-row-only `-size +0` fix to all eleven rows, since a 0-byte
  `README.md` had been scoring `[x]` and staying blank indefinitely;
  `references/development-standards.md` gains a "where to start the check"
  entry point and a concrete citation-link template for the two external
  standards repos; and `SKILL.md`'s Ongoing Maintenance section gains a
  backfill-on-first-creation guardrail for `RELEASE_NOTES.md`/`CHANGELOG.md`
  on a non-greenfield target with real prior merged-PR history.
- `my_loops/issue-loop` (v1.6.1 → v1.7.0) — five findings from the skill's
  own step-5 retro on a live gh-less run (Claude Code web, against
  `rusty_naner`), applied as an approved batch: the preflight's MCP
  substitutions now name the working path per script (reuse search via
  attach-read-only + shallow clone + `rg`, since repo scoping blocks MCP
  search on unattached repos; CI-wait via `subscribe_pr_activity` + a
  `send_later` check-in, merging on `head_sha`-matched green checks); the
  repo-config prerequisite gains a governance-file-inspection fallback for
  its gh-dependent `audit.sh`; step 3.4 gains a harness-designated-branch
  exception to the `issue/<n>-<slug>` naming; and interactive harness mode
  with nobody reachable now explicitly degrades to auto mode's
  `needs-human` label-and-move-on.
- `yt_research_for_cc/video-teardown` (v1.0.0 → v1.1.0) — added a `Wrap-up
  retro` step, wired to `meta/skill-retro`, matched to this skill's own
  five-step workflow: did the transcript-first ordering save the frame budget
  it claims to, did the luma-triage thresholds need hand-correction, did every
  reconstructed claim actually get checked against a source before shipping.
  Found missing while auditing every skill in the repo against the retro
  convention — a request prompted by the previous three additions below, not
  by anything specific to this skill.
- `dev_practices/shell-ui-architecture-audit` (v1.0.0 → v1.1.0),
  `dev_practices/webapp-reverse-engineer` (v1.0.0 → v1.1.0), and
  `dev_practices/microkernel-architecture-audit` (v1.0.0 → v1.1.0) — added a
  `Wrap-up retro` step to each, wired to `meta/skill-retro`, matched to that
  skill's own structure rather than copy-pasted between the three. All three
  landed in this repo alongside `unix-philosophy`, which already carries this
  step for its audit mode, and the omission wasn't noticed until asked about
  directly — none of the three were productized against that convention on
  the first pass. Read-only and safe unattended in each; applying anything
  the retro finds is a separate, explicitly-approved follow-up.

### Fixed
- `diagrams/visual` v1.0.2 documents the `chmod +x` recovery, fixing
  `tests/test_script_invocation.py`, which had failed on `main` since #97.
### Removed
- `need_to_productize/research-to-skill.skill`. `meta/learn-it`'s own
  `SKILL.md` already stated it "absorbs and supersedes the draft approach" in
  this archive; the archive itself was just never deleted. Verified line by
  line before deleting rather than trusting that claim: every element
  (facts-vs-patterns, the qualify gate, target-finding, the five extraction
  categories, description-quality rules, confirm-before-write) is present in
  `learn-it`, each more rigorous there — vendored/zip-archive handling in
  step 2 that this draft never had, a PR-gated write instead of a bare
  filesystem write to a hardcoded `/mnt/skills/user/` path. Nothing unique
  survived. `need_to_productize/` is now empty and absent from the tree —
  git doesn't track empty directories — until something new is staged there.

### Added
- Three skills productized out of `need_to_productize/` into `dev_practices/`,
  each at v1.0.0:
  - **`shell-ui-architecture-audit`** — audits the *shell* of a UI (chrome,
    layout, navigation, theming, persistence, extensibility) across desktop,
    web, and terminal targets; 15 phases, runtime probes by detected shell
    type. Dropped the bundled `install-claude-code.sh` (a second installer
    that would disagree with `scripts/install_skills.py`) and the
    unsupported `tags:` frontmatter key; added a `Limitations` section.
  - **`webapp-reverse-engineer`** — deconstructs a running web app from
    client-observable signals into a tech-stack report and rebuild
    blueprint. Moved its one scope line from the end of a 1200-line file to
    a `Scope` section at the top, read before Phase 0, and reworded the
    "Permission boundaries" step — which read *"try accessing admin-only
    routes or performing actions you shouldn't be able to"* — to observe how
    the UI enforces access with the user's own session rather than probing
    past it. Added `version`/`Limitations`.
  - **`microkernel-architecture-audit`** — eight-dimension audit for
    microkernel systems (core/plugin boundaries, IPC, capability security,
    WASM sandbox, plugin lifecycle, dependency inversion, async concurrency,
    test coverage), archetype-aware for Nexus Forge (Rust/Tauri) and FORGE
    (FastAPI). Fixed `name: Microkernel Architecture Audit` → the
    lowercase-hyphenated slug this repo's naming check requires, dropped
    `tags:`, added `Limitations`.

  None evaluated — doc-only imports, no eval sets built. `need_to_productize/`
  drops from 4 files to 1; `research-to-skill.skill` stays pending its overlap
  with `meta/learn-it`.
- `diagrams/fireworks-tech-graph` (v1.0.0) — imported from
  `yizhiyanhua-ai/fireworks-tech-graph` (MIT) and maintained here from now on.
  Generates technical diagrams as SVG (PNG via `rsvg-convert`) across 15 types
  in seven visual styles, with per-type layout rules and a structural validator.
  **Fixed on import:** every text file was CRLF and all three shell scripts were
  broken — `validate-svg.sh` died with `$'\r': command not found` — plus no
  script carried an executable bit while every invocation in `SKILL.md` is
  written `./scripts/…`. Both fixed, and the exec-bit recovery documented per
  #1. **Changed on import:** `version`/`RELEASE_NOTES.md` added; the
  `Install Source` section replaced (it told the reader to re-install from
  upstream with `--force -g -y`, which would overwrite this copy and undo the
  line-ending fix); a `Requirements` section added, since `rsvg-convert` is
  absent in many sandboxes and workflow step 9 produces nothing without it; and
  a `Limitations` section, whose load-bearing entry is that validation checks
  structure, not meaning — a diagram can be valid SVG and wrong.
- Opens a sixth category folder, `diagrams/`, defined by *deliverable*: skills
  whose output is a picture. `dev_practices/` reasons about software without
  emitting an artifact; this one emits the artifact. `ARCHITECTURE.md` and
  `README.md` updated, including a note that this is the first category
  dominated by binary assets (~1.5 MB of style-preview PNGs).
- `meta/find-skills` (v1.0.0) — imported from the open agent-skills ecosystem
  and maintained here from now on, same posture as `web_dev/datastar-pro`.
  Finds a skill someone else already wrote: leaderboard first, `npx skills find`
  second, install count and source reputation screened before recommending.
  Changes made on import: added `version`/`RELEASE_NOTES.md`, a longer
  description naming the boundary against `my-skill-creator` and `learn-it`, a
  `Limitations` section the original lacked, and a pointer to `my-skill-creator`
  for skills meant to live in this repo. **One behavioral edit:** step 6's
  install command was `npx skills add <pkg> -g -y`; the `-y` is gone. It
  suppresses the CLI's own confirmation prompt — the last checkpoint before
  third-party instructions install at user level and run in every later
  session — and presenting options is not consent to install.
- `meta/`'s definition widened from "tooling about this repo's own skills" to
  "tooling with skills as the subject matter" in `README.md` and
  `ARCHITECTURE.md`. `find-skills` points outward at the external ecosystem
  while its three siblings point at this repo, and widening the category beat
  opening a sixth folder for one skill.

### Changed
- **All ten skills that ship scripts** now document how to restore the
  executable bit the sync drops — `chmod +x scripts/*.sh scripts/*.py
  2>/dev/null || true`, with naming the interpreter (`bash scripts/x.sh`) as
  the fallback where the skill directory is read-only. `my-skill-creator`
  (v1.2.0 → v1.3.0), `dedupe-loop` (v1.3.0 → v1.4.0), `docs-loop` (v1.3.2 →
  v1.4.0), `issue-loop` (v1.4.0 → v1.5.0), `parity-loop` (v1.4.0 → v1.5.0),
  `repo-config` (v1.5.0 → v1.6.0), `rust-migration` (v1.2.0 → v1.3.0),
  `sovereignty-loop` (v1.3.0 → v1.4.0), `yt-pipeline` (v1.1.0 → v1.2.0),
  `yt-search` (v1.1.0 → v1.2.0). The five loop skills carrying a step-0 tooling
  preflight got it as that preflight's first item; the rest got a note where
  their scripts are introduced.
- **Why (#1):** the sync that delivers a skill to a session doesn't preserve
  mode bits. Measured directly in a live session against the synced tree:
  **31 of 31 shebanged scripts across all ten skills arrive as `0644`.** The
  issue had this recorded as an occasional symptom of a broader sync gap — it
  is universal, and any step written `scripts/x.sh` fails with `permission
  denied`. `my-skill-creator` additionally now states the rule for the skills
  *it drafts*, not only for itself.
- **Scope:** this documents a recovery; it does not fix the sync, which lives
  outside this repo. #1 stays open. Same posture as the `dot-` rename for #41.

### Changed
- `my_loops/repo-config` (v1.4.0 → v1.5.0) — templates that land as dotfiles are
  now **stored** under a `dot-` prefix (`dot-gitattributes`, `dot-github/…`), and
  `apply.sh` restores the real name on write. Target repos receive
  `.gitattributes` and `.github/` exactly as before; only the storage names here
  changed. The sync that delivers a skill to a session copies with a glob that
  doesn't match dot-prefixed paths, so three of the eleven checklist items were
  silently missing from the delivered copy and **a target could not reach 11/11**
  (#41) — it also caused #40, since the absent `ci-rust.yml` is what made `sed`
  fail and leave a zero-byte workflow behind. Verified by running `apply.sh`
  against three scratch targets rather than by reading it: Rust (17 files,
  `ci-rust.yml`, `audit.sh` scores 11/11), Python (`ci-python.yml`), and
  no-manifest (16 files, no workflow). **#41 and #1 stay open** — this stops
  repo-config depending on the broken sync, it does not fix the sync, and it does
  nothing for the lost-executable-bits half of the same pattern.

### Added
- `tests/test_no_dotfiles_in_assets.py` — fails if any skill ships a
  dot-prefixed path under `assets/`. Repo-wide on purpose: repo-config is the
  only skill shipping dotfiles today, and the point is that the next one to try
  fails in CI rather than in a target repo six months later. Per ADR-0002 it was
  written first and **shown failing** on the pre-rename tree, naming all fourteen
  affected paths.
- `my_loops/parity-loop` (v1.3.0 → v1.4.0), `my_loops/sovereignty-loop`
  (v1.2.0 → v1.3.0), `my_loops/dedupe-loop` (v1.2.0 → v1.3.0), and
  `my_loops/rust-migration` (v1.1.2 → v1.2.0) — the same **tooling preflight**
  and **infrastructure stop condition** `issue-loop` got in v1.4.0 (#61),
  applied to its three siblings. Step 0 now checks `command -v gh` before
  reporting the loop started, makes one cheap API read so an auth failure or
  rate limit surfaces before work is in flight, and names the two CI-status
  traps by symptom (`total_count: 0` from the commit-status endpoint is *not*
  evidence CI is missing; runs associate to PRs by branch, so match by
  `head_sha` or a stale run reads as a pass for code it never ran against). An
  unreachable API now halts cleanly and reports completed / in-flight /
  never-started rather than stranding a branch unnamed. Each skill's Scripts
  section and Limitations now say which of its scripts need `gh`.
  **Evidence:** only `issue-loop` failed this way in a live run; the gap in the
  other three was confirmed by reading them, not by running them. The change is
  documentation only, so the cost of being wrong is low — but it is inference,
  not observation.

### Fixed
- `my_loops/parity-loop` — the `## Stop conditions` heading was missing
  outright. The bullets were present but unheaded, absorbed into `## Harness
  mode`, and step 3's cross-reference to "Stop conditions" pointed at nothing.
- `my_loops/dedupe-loop` — a Limitations bullet claimed porting
  `scan_platform_repos.sh` here "would add a `gh` dependency this skill
  otherwise doesn't need," but `next_issue.sh` and `watch_and_merge.sh` already
  need one. Narrowed to the true claim: it would add one to *step 1*, which
  otherwise runs entirely off local checkouts.
- `my_loops/issue-loop` (v1.3.0 → v1.4.0) — step 8 said `Closes #<N>`,
  singular. Batching issues by target skill made multi-issue PRs the norm, and
  `Closes #52, #53, #54, #55` closes **only #52** — GitHub honours the keyword
  only where it immediately precedes a number. **Eight issues stayed open after
  their fixes merged** (#42, #43, #46, #47, #48, #53, #54, #55), caught only by
  re-listing the backlog at wrap-up. Step 8 now requires one `Closes` per issue;
  step 10 requires re-listing open issues rather than assuming the keyword
  fired, since the failure is silent — the merge succeeds and the PR looks
  finished. From this skill's own wrap-up retro on the run that cleared this
  repo's backlog.

### Changed
- `dev_practices/unix-philosophy` (v1.1.2 → v1.1.3) — three eval-set refinements
  raised by iteration 2's graders and deferred so the measurement wasn't changed
  mid-run (#56). eval-3 A3 is reworded around the coupled money path rather than
  an enumerated invoice/tax/ledger triple, since the runs made a sharper argument
  than the assertion described; eval-2 A6 splits into A6 (hardcoded
  configuration) and A6b (a secret committed to version control), which the old
  wording could not tell apart; and eval-4 gains A11-A14 covering defects the
  *baseline* found and the with-skill run missed — 429 never retried, no
  connection pooling, no trace propagation, unquoted path in URL construction —
  each verified present in the fixture rather than taken from the issue text.
  58 assertions across 6 evals, up from 53. Two of the three deliberately move
  the set away from format-rewarding assertions toward substance ones, the
  direction `evals/analysis/iteration-2.md` identifies as the honest correction.

### Fixed
- `my_loops/repo-config` (v1.3.3 → v1.4.0) — three findings from the
  `rusty_recall` run. `copy_one` left a **zero-byte file** when a template was
  missing, because the shell creates the redirect target before `sed` runs; one
  such invalid workflow was committed and merged into a real repo. It now fails
  the run and writes via temp-file-plus-`mv` (#40). `audit.sh`'s CI probe then
  *matched* that zero-byte file and scored it a pass — the score improved
  because of the bug — so presence checks now require `-size +0` (#40). The
  probe also globbed `ci-*.yml`, missing a repo whose real gate is `ci.yml` and
  inviting a second overlapping workflow; it now matches any non-empty
  `*.yml`/`*.yaml`, and `apply.sh` skips CI when the target already has any
  workflow (#42). Step 0 gains a scan for the standard set *below* the root,
  with a "Multi-product repos" reference section — a merged workspace had two
  ADR series each numbered from 0001, and seeding the root blind would have
  made a third (#43).
  Caught while testing: the first cut of the #42 fix ran `find` on a possibly
  absent `.github/workflows` under `set -euo pipefail`, which silently aborted
  the whole run on any repo without one — the common case, not an edge one.
  Both `find` calls are now directory-guarded.
- `meta/learn-it` (v1.1.2 → v1.2.0) — four findings from the run that produced
  PR #44. The conventions reference listed three category folders when there
  are five plus two non-category staging areas, so placement decisions were
  made against a stale picture (#45); step 2 now anticipates candidates that
  are `.skill` **zip archives** or **vendored third-party code**, and names a
  third outcome — **adjacent** — alongside new/update, since editing vendored
  code forks someone else's work however good the match (#46); a "locate the
  repo" note distinguishes the *installed* flat copy under `~/.claude/skills/`
  from the source checkout, which look similar enough that a search returns
  plausible hits while missing every category folder (#47); and step 5 now
  gates on `check_repo.py` rather than `build_skill_zips.py`, since CI runs the
  former and the latter reports success regardless — it packaged an
  over-length description and missed an unresolvable path (#48).

### Added
- `my_loops/issue-loop` (v1.2.0 → v1.3.0) — a **tooling preflight** in step 0
  and an **infrastructure stop condition** (#61), both from a `skill-retro` on
  a run that halted at step 1. The skill validated the target repo before
  starting but never its own execution environment: `gh` turned out to be not
  installed at all (not merely unauthenticated), which makes all three of its
  scripts unrunnable, and the API was rate-limited — discovered only after the
  loop had announced itself as started. The preflight also records the two
  CI-status traps this session hit for real: a commit-status `total_count: 0`
  is not evidence CI is missing when a repo reports via Actions checks, and
  runs must be matched to a PR by `head_sha`, since branch-name association can
  attach a stale green run from a previous PR on a reused branch.
  The stop condition explicitly forbids falling back to title-only triage to
  keep going. Sibling loops likely share the `gh` gap; left on #61 as a set to
  check rather than patched blind, since only `issue-loop` actually ran.

### Fixed
- `meta/my-skill-creator` (v1.1.1 → v1.2.0) — the four remaining findings from
  its own `skill-retro`, applied together. `aggregate_benchmark.py` no longer
  hardcodes `runs_per_configuration: 3` or an `executor_model` placeholder,
  both of which it printed verbatim into `benchmark.md` (#52); "Retro by
  default" gains a fourth shape for **multi-mode skills** plus an instruction
  to weigh the retro against a *typical* invocation, not the heaviest (#53);
  the 1024-character description ceiling is stated as the budget it is, along
  with a requirement to use a `>-` block scalar (#54); and the headless-viewer
  note is now capability-based rather than a list of product names, with
  "Test Cases" permitting backgroundable runs to launch in the same turn as
  the prompts are presented (#55).
  On #52 specifically: the obvious fix, `len(results[config])`, is *also*
  wrong — that list is flat across every eval, so a 6-eval run with one run
  apiece reports "6 runs each", trading one false claim for another. The count
  is now per (configuration, eval) pair and prints a range when they differ.
- `my_loops/docs-loop` (v1.3.1 → v1.3.2) — `check_references.py` stringified a
  `Path` into every row's `where` field, so a Windows checkout emitted
  backslash paths that could never match the forward-slash
  `docs-refs-baseline.tsv`. **No baselined row matched on Windows**, and the
  resulting three false `NEW` findings masked a real one that only CI surfaced
  (#49). Relativization is now `rel_where()`, returning `.as_posix()`.
  Worth recording how nearly this shipped untested: the first version of the
  regression test asserted "no backslash in `where`" against real `Path`s,
  **passed on Linux with the fix reverted**, and would have been a test
  incapable of failing. `rel_where()` exists as a separate function so
  `PureWindowsPath` can drive it from any platform. Two of the five new tests
  fail when `.as_posix()` is dropped.
- Four skills shipped a frontmatter `description` that **real YAML parsers
  reject** — an unquoted plain scalar containing `": "`, which reads as the
  start of a nested mapping (#59). `dev_practices/unix-philosophy` (v1.1.1 →
  v1.1.2), `meta/learn-it` (v1.1.1 → v1.1.2), `meta/skill-retro` (v1.2.0 →
  v1.2.1) and `my_loops/repo-config` (v1.3.2 → v1.3.3) now use `>-` block
  scalars. The values are unchanged — verified by round-tripping the parsed
  string before and after, not by eye.
  The reason none of this repo's tooling noticed is the point worth keeping:
  `check_repo.py` parses frontmatter with a hand-rolled line-based parser that
  tolerates the construct, so a file could be "valid" here and invalid to every
  consumer that uses a real parser. `tests/test_quick_validate.py`'s end-to-end
  assertion is correspondingly restored to its original unscoped form ("every
  skill validates cleanly"), which now passes 16/16 and was fault-injected to
  confirm it catches a regressed description.
  **Not done, and deliberately:** the issue's second guard — a YAML-parse check
  inside `check_repo.py` — would put PyYAML in CI, and `.github/workflows/ci.yml`
  states that adding a dependency is "a decision to make explicitly, not to
  discover here." Left open on #59 as a stop-and-ask.
- `meta/my-skill-creator` (v1.1.0 → v1.1.1) — `quick_validate.py`'s vendored
  frontmatter allowlist rejected `version`, and since it gates
  `package_skill.py`, **no skill in this repo could be packaged by it** (#58).
  This repo requires `version`; upstream `skill-creator`, where the allowlist
  comes from, has no such convention — so `check_repo.py` failed a skill
  *without* the key and `quick_validate.py` failed the same skill *with* it.
  `version` is now allowed, with a comment marking the divergence for future
  upstream re-syncs.

### Added
- `tests/test_quick_validate.py` — 4 tests over the frontmatter allowlist,
  including the end-to-end invariant that no skill in the repo is rejected by
  it. Pins the two ways a careless fix goes wrong: adding `version` must not
  make it *required* (that's `check_repo.py`'s job), and a misspelled key must
  still be rejected. 76 tests total. Writing them surfaced #59 — four skills
  have descriptions containing an unquoted `": "`, invalid YAML that
  `check_repo.py`'s hand-rolled parser tolerates and PyYAML rejects.

### Fixed
- `meta/my-skill-creator` (v1.0.1 → v1.1.0) — the two silent failures in the
  eval loop, both found by a `skill-retro` pass on a real run. `grading.json`
  needs a `summary` block that step 4.1's inline schema omitted, and a missing
  one scored **0.0% for every configuration** with no warning (#50); the
  documented workspace layout omitted the `run-N/` level `aggregate_benchmark.py`
  requires, so following the instructions exactly produced a benchmark of zero
  runs (#51). Both are now documented correctly *and* fail loudly in the script.
  In both cases the correct information already existed in `agents/grader.md`,
  `references/schemas.md`, or the script's docstring — the defect was SKILL.md
  restating a partial version of it in the reader's path.
- `meta/skill-retro` (v1.1.2 → v1.2.0) — from its own step 6 self-retro:
  recording a finding as an issue is now a named third disposition alongside
  applied and declined, with a `filed (#N)` Status — the retro that found this
  had all seven findings filed rather than applied, an outcome the skill had no
  vocabulary for; the findings-format pointer moved from step 4 into step 3, so
  the table's required columns are known before the table is drafted; and the
  severity scale now rates a false statement in a user-facing artifact at least
  `costly-guess` regardless of whether the run itself was harmed.

### Added
- `dev_practices/unix-philosophy` (v1.1.0 → v1.1.1) — `evals/analysis/` now
  tracks the analyst passes and benchmark aggregates from both eval iterations.
  The run outputs stay scratch under the gitignored `*-workspace/`, but the
  conclusions were dying with the session: what the evidence supports (the skill
  makes recommendations accountable; it does not make the analysis smarter),
  what it doesn't (eval-5 scored 8/8 both ways, leaving the "when not to apply
  this" section unvalidated), and the note that several discriminating
  assertions were rewritten after a first iteration failed to discriminate.
- `dev_practices/unix-philosophy` (v1.0.0 → v1.1.0) — the wrap-up `skill-retro`
  step now fires only after an **audit report**, not after every invocation.
  Two design-mode eval runs reported *skipping* it (read-only sandbox, no
  subagents) and both were right to; a final step a run routinely reports not
  doing is worse than no step. Design mode instead offers the retro as an
  explicit request when a conversation turns into substantial work. This is the
  one place where the repo's retro-by-default convention was applied by habit
  rather than by fit — the sibling skills carrying it are long-running loops,
  where a retrospective is small next to the work it reflects on.
- `dev_practices/unix-philosophy` (v1.0.0) — new skill applying Unix software
  design philosophy in two modes: design mode (a checklist for a live design
  decision) and audit mode (eight dimensions scored Pass/Warn/Fail against
  cited evidence, findings ranked by present cost, report-and-stop). Three
  references carry the depth: the source philosophy plus the *cost* of each
  principle, the audit rubric and report template, and translations to
  non-CLI surfaces (libraries, HTTP/RPC services, background pipelines, agent
  tools) including where the analogy breaks for distributed systems.
- `dev_practices/` — fifth authored category folder, for design- and
  coding-discipline skills. The four existing categories are each scoped to a
  target (external repos, this repo's own skills, a research pipeline, a web
  framework); guidance on how software is shaped fits none of them, so per
  `meta/learn-it`'s category-placement rule this is a deliberate new category
  rather than a forced fit. `ARCHITECTURE.md`'s Structure section and the root
  `README.md` updated to match.
- `yt_research_for_cc/video-teardown` (v1.0.0) — new skill for turning a video
  into a verified, structured deliverable (build guide, runbook, parts list,
  checklist) rather than a one-off answer about its contents. Pairs a cheap
  captions pass with targeted ffmpeg extraction, then triages frames by
  scene-change detection and `showinfo` mean-luma sorting so only the few
  carrying real information get read — 73 frames down to the 9 that held every
  config value in the originating session. Second half is the verification
  discipline: reconstructed menu paths, flags and versions checked against
  official docs before shipping, each claim tagged on-screen-with-timestamp or
  reconstructed. Distilled by `meta/learn-it`. Deliberately a new skill rather
  than an edit to `trying/watch`, which overlaps on download-and-sample but is
  vendored third-party MIT code with its own upstream — rationale recorded in
  the skill's `RELEASE_NOTES.md`.
- `my_loops/repo-config` (v1.3.1 → v1.3.2) — step 4's currency check now covers
  **every log-shaped file in the set**, not just `RELEASE_NOTES.md`, and also
  verifies that entries whose PRs have merged carry their links. Written as a
  general rule rather than a two-filename enumeration so a log added later
  doesn't reintroduce the gap. `audit.sh` emits its presence-only caveat per
  log accordingly.
- `check_repo.py`'s `manifests` check now enforces claude.ai's 1024-character
  `description` limit, so an over-length description fails locally and in CI
  instead of at upload. Backed by `read_description()`, which handles YAML
  block scalars: the first version reused `read_frontmatter()`, which skips
  continuation lines by design and so measured `datastar-pro`'s `>` block as
  1 character — the guard would have shipped with the blind spot it was added
  to close.
- `tests/test_install_skills.py` — 9 tests over the file set shared by
  `build_skill_zips.py` and `install_skills.py`: artifact exclusion, nested
  walking, the stale-removal self-heal, that the installer uses the shared
  helper rather than its own walk, and the invariant that a zip and an
  install contain the same files for every skill. Plus 9 in
  `test_check_repo.py` over inline vs. block-scalar descriptions. 72 tests
  total.
- `scripts/retro_reminder.py` + `.claude/settings.json` — a `PostToolUse` hook
  on the `Skill` tool that reminds when an invoked skill carries a wrap-up
  `skill-retro` step. Twelve skills carry one; it fired zero times out of two
  opportunities today, so the step is now wired rather than restated. Silent
  for skills without one and for `skill-retro` itself. Project-scoped, and it
  reminds rather than enforces — both limits documented.
- `tests/test_retro_reminder.py` — 11 tests over the hook's silence
  guarantees and its recursion guard (mutation-verified).
- `docs/adr/0003-gitattributes-in-scope-gitignore-out.md` — records why
  `repo-config` admits `.gitattributes` but not `.gitignore`, as a reusable
  test (same-everywhere? loud or silent when wrong?) rather than a one-off
  verdict.
- `tests/` — 44 stdlib `unittest` tests over `check_references.py`'s parsing
  and classification logic and `check_repo.py`'s frontmatter parser, run by
  CI as a step separate from the lint checks. Each regression test names the
  bug it would have caught and was verified by reverting that fix and
  watching it fail. Resolves `CONTRIBUTING.md`'s long-aspirational "add tests
  for non-trivial logic" — the last open row from docs-loop's first run.
- `docs/adr/0002-repo-checks-require-a-real-failure.md` — the ADR log's first
  real decision: why CI exists here as a deliberate exception to
  `repo-config`'s no-manifest rule, and the constraint that a check earns its
  place by naming the commit it would have failed. Resolves
  `ARCHITECTURE.md`'s claim that `docs/adr/` records decisions.
- `.github/workflows/ci.yml` + `scripts/check_repo.py` — five repo checks
  (exec bits, line endings, doc references, skill manifests, packaging),
  each added because that failure actually happened here, and each verified
  by reproducing its historical bug. Runnable locally with
  `python3 scripts/check_repo.py`.
- `docs-refs-baseline.tsv` — 3 accepted broken doc references with written
  reasons, so `doc-refs` fails on new breakage only rather than being red
  from day one.
- `docs-audit.md` — checkpoint from `my_loops/docs-loop`'s first end-to-end
  run against this repo: 7 findings (3 stale/missing, 1 orphaned, 3
  aspirational), no edits applied. Committed per the skill's own persistence
  convention so a re-run starts from these verdicts.
- `my_loops/docs-loop` skill — thorough documentation review/update loop
  against a repo's current state: ground truth built from the code before
  any prose doc is opened, a six-way classified `docs-audit.md` checkpoint,
  then per-doc PRs through the sibling loops' CI-gated merge mechanics.
  Complements `repo-config`, whose `audit.sh` deliberately checks doc
  *presence* and says so — this is the skill that checks their *content*.
  Ships two scripts (`inventory_docs.sh` drift ranking,
  `check_references.py` link/anchor/path resolution); running the latter
  against this repo turned up two real broken references (dedupe-loop's
  `platform-directory.md`, datastar-pro's `core.md` TOC anchor) among 16
  cross-repo false positives — logged as a follow-up rather than fixed in
  the same change.
- `my_loops/rust-migration` skill — migrates a repo/application to Rust
  with a capability manifest (every item defaults REQUIRED, only a
  written user sign-off moves one to OUT-OF-SCOPE) as the mechanism for
  the "capabilities treated as optional" failure mode this was built to
  close.
- New `meta/` category: `meta/skill-retro` (post-execution retrospective on
  a skill's own instructions — findings with proposed edits, applied only
  on approval) and `meta/learn-it` (distills a session's actual patterns
  into a new or updated skill, same evidence-grounded discipline as
  skill-retro in the opposite direction).
- `meta/my-skill-creator` — this repo's own fork of Anthropic's
  `skill-creator` example skill, with this repo's authoring conventions
  applied automatically and a `skill-retro` wrap-up step built into every
  skill it drafts or improves by default (rather than wired in afterward
  as a separate change, the way the rest of this batch of changes had to
  be).
- New `web_dev/` category: `web_dev/datastar-pro` — generates Datastar Pro
  web apps, reviewed and imported from `baileyrd/datastar-pro-skill`'s
  audited v1.0 milestone. Proprietary vendored library source
  (`datastar-pro-main/`) and upstream development-process scaffolding
  (`CLAUDE.md`, `.planning/`) deliberately excluded from the import.
### Changed
- `my_loops/repo-config` (v1.2.1 → v1.3.0) — two findings from its own
  skill-retro: an early exit when the audit is already at full marks (steps
  2–3 have nothing to do, and were being silently skipped), and a fallback
  when `audit.sh` itself won't run, which happened this session.
- `my_loops/docs-loop` (v1.2.1 → v1.3.0) — six findings applied from the
  first `meta/skill-retro` pass on it. Chief among them: step 4 now stops and
  re-reports when an approved row outgrows its approval (row 5 was approved
  as one line in one file and delivered as six skills), and doc-comments drop
  out of default scope because the loop provides no way to audit them and was
  claiming whole-repo coverage without them.
- `my_loops/repo-config` (v1.2.0 → v1.2.1) — Limitations cites ADR-0003 for
  the scope boundary instead of only asserting it. Doc-only.
- `my_loops/repo-config` (v1.1.0 → v1.2.0) — `.gitattributes` joins the
  standard governance set as `audit.sh`'s 11th item, prompted by this
  skill's own synced `audit.sh` arriving with CRLF and failing on Linux.
  The audit greps for `eol=lf` rather than mere presence, since a
  binaries-only `.gitattributes` scores present while leaving the exact
  problem in place. Limitations rewritten: `.gitignore` stays out of scope
  (per-project, silent failure mode), `.gitattributes` comes in (one correct
  answer everywhere, breaks scripts at a distance when wrong).
- `my_loops/docs-loop` (v1.2.0 → v1.2.1) — `docs-audit.md` joins
  `CHANGELOG`/`RELEASE_NOTES` in the checker's historical set. Its rows
  persist across runs by design, so a run that deletes a file and records the
  deletion made the *next* run flag its own report as new breakage — with CI
  wired in, that turns a completed fix into a red build. Hit for real when
  `my_loops/README.md` was deleted.
- `my_loops/docs-loop` (v1.1.0 → v1.2.0) — `check_references.py` gains
  `--baseline FILE` so it can gate CI: without it, wiring the checker in
  makes the build red on day one from the documented structural
  false-positive class. Keyed on `kind + doc + detail` without the line
  number, so an accepted row doesn't return as new when a paragraph is added
  above it; stale entries are reported, never fatal.
- `my_loops/docs-loop` (v1.0.0 → v1.1.0) — `check_references.py` false
  positives cut 26 → 6 whole-repo (3 broken anchors → 0) via three fixes:
  component-relative path resolution (doc dir → nearest `SKILL.md`/manifest
  dir → repo root), masking inline code spans before link extraction so
  quoted markdown syntax isn't parsed as a real link, and `historical-*`
  verdicts for non-resolving paths in `CHANGELOG`/`RELEASE_NOTES`, which are
  usually correct history the skill's own Rules forbid rewriting.
- `my_loops/rust-migration` (v1.0.0 → v1.1.0) — step 4's wrap-up now runs a
  `meta/skill-retro` pass on the skill itself before ending the run.
- `meta/skill-retro` (v1.0.0 → v1.1.0) — new step 6 self-retros
  `skill-retro` itself at the end of every run on another skill, guarded
  against recursing on a direct self-retro invocation.
- `meta/learn-it` (v1.0.0 → v1.1.0) — new step 6 runs a `skill-retro` pass
  on `learn-it` itself at the end of every run, regardless of outcome.
- `meta/skill-retro` wired into the wrap-up of every remaining `my_loops`
  skill as a new step 5, "Wrap-up retro": `my_loops/dedupe-loop`
  (v1.0.0 → v1.1.0), `my_loops/issue-loop` (v1.0.0 → v1.1.0),
  `my_loops/parity-loop` (v1.1.0 → v1.2.0), `my_loops/repo-config`
  (v1.0.0 → v1.1.0), `my_loops/sovereignty-loop` (v1.0.0 → v1.1.0).
- `meta/skill-retro` wired into `yt_research_for_cc/yt-search`
  (v1.0.0 → v1.1.0) and `yt_research_for_cc/yt-pipeline`
  (v1.0.0 → v1.1.0, new step 8). `yt_research_for_cc/notebooklm`
  deliberately excluded — vendored from `notebooklm-py`, never
  hand-edited per this repo's own convention.
### Removed
- `my_loops/README.md` — a one-line stub containing `# skill_pack`, the root
  repo's own title, in a category folder. Never filled in, linked from
  nowhere. `my_loops/` now matches `meta/` and `web_dev/`, which have no
  category README either; `yt_research_for_cc/` keeps its real one.
- `need_to_productize/datastar-pro.skill` — superseded by
  `web_dev/datastar-pro`, an updated, properly-authored version reviewed
  from the actual upstream source rather than this repo's own stale,
  never-reviewed export.
### Fixed
- Five skill `description` fields were over claude.ai's 1024-character upload
  limit and were rejected one at a time at upload: `rust-migration` (1354),
  `docs-loop` (1274), `learn-it` (1209), `repo-config` (1146), `skill-retro`
  (1135). Trimmed to 979–1009 with every trigger phrase kept; no behavior
  changed. Nothing local could have caught it — `install_skills.py` and
  `build_skill_zips.py` both copy frontmatter without reading it, and Claude
  Code loads an over-length description fine, so the limit was enforced only
  by the one install path that can't be scripted.
- `scripts/install_skills.py` mirrored build artifacts into
  `~/.claude/skills/<name>/scripts/`. The "what counts as part of a skill"
  filter lived only in `build_skill_zips.py`, so the zips stayed clean while
  the installed tree collected `__pycache__` on every install that followed a
  `check_repo.py` run — the order the README recommends. Now both call a
  shared `iter_skill_files()`; the existing stale-file pass removes anything
  an earlier install left behind.
- `meta/skill-retro` (v1.1.0 → v1.1.1) — `redundant-step` now covers both a
  step that added nothing *and* a step stated unconditionally that's only
  sometimes correct, since the second takes a condition rather than a
  deletion as its fix. From this skill's own self-retro, where a `docs-loop`
  finding had to be filed under a category that implied the wrong edit.
- `ARCHITECTURE.md` Non-goals said "`scripts/*.py` are one-shot tooling
  invoked by hand" — no longer true of `check_repo.py` once CI ran it. Drift
  introduced by this repo's own CI change hours earlier, caught while writing
  ADR-0002.
- Dependency declarations across six skills, found by `docs-loop` row 5:
  `meta/my-skill-creator` (v1.0.1) now declares PyYAML; `dedupe-loop`
  (v1.1.2), `issue-loop` (v1.1.1), `parity-loop` (v1.2.1), `rust-migration`
  (v1.1.1) and `sovereignty-loop` (v1.1.1) each claimed "no extra
  dependencies" while requiring `jq`. `dedupe-loop` also documented a
  `ripgrep` dependency no script of its own has. Required (`jq`) vs.
  optional (`ripgrep`, guarded by `command -v`) is now stated per tool.
- Three verifiable `docs-loop` findings: `README.md`'s "each category's own
  README" claim (only `yt_research_for_cc/` has one), its stale
  `zip/dedupe-loop-v1.0.0.zip` example (now version-free so it can't rot),
  and `ARCHITECTURE.md`'s Structure section, which never mentioned
  `need_to_productize/` or `trying/` — both now described by what's
  checkable: `.skill` archives, no `SKILL.md`, skipped by the tooling.
- 18 tracked scripts were committed as `100644` despite starting with `#!` —
  every script in `dedupe-loop`/`issue-loop`/`parity-loop`/`sovereignty-loop`,
  both `yt_research_for_cc` scripts, and all three under `scripts/`. All now
  `100755`.
- `scripts/restore_exec_bits.py` — takes a shebang as an independent,
  decisive signal (read from the staged blob), which is the only thing that
  catches a *genuinely new* script; the content-match check couldn't, since
  a new file has no prior blob at `HEAD`. PR #4 added this detection to
  `build_skill_zips.py` only, so zips shipped correct while the index didn't.
  It now also chmods the file on disk, so a `core.fileMode=true` clone
  doesn't silently revert the fix on the next `git add -A`.
- `.gitattributes` added with `* text=auto eol=lf` — the synced copy of
  `repo-config`'s `audit.sh` had CRLF endings and failed on Linux with
  `$'\r': command not found`. Forces LF in the working tree on every
  platform so a Windows checkout and anything copied out of it carry LF;
  `.skill`/`.zip` marked `binary`. Same root cause as the exec-bit problem
  `restore_exec_bits.py` handles. Doesn't retroactively fix existing
  checkouts (`git add --renormalize .`) or already-synced skill copies.
- `my_loops/dedupe-loop` (v1.1.0 → v1.1.1) — `references/platform-directory.md`
  documented a `scripts/scan_platform_repos.sh` the skill doesn't have,
  copied in from a sibling that does. Reading it revealed the real gap:
  dedupe-loop has no clone path at all, so `PLATFORM_REPOS` entries must be
  checked out before step 1. Section rewritten, prerequisite stated in step
  1, and the missing clone path recorded in Limitations as a deliberate
  choice rather than an oversight ([#16](https://github.com/baileyrd/skill_pack/issues/16)).
- `web_dev/datastar-pro` (v1.0.0 → v1.0.1) — `references/core.md`'s TOC
  linked `#operators-in-expressions` against a heading that slugs to
  `#operators`, and listed it out of document order. Fixed the pointer, not
  the heading ([#17](https://github.com/baileyrd/skill_pack/issues/17)).
- Both were the two genuine findings from `docs-loop`'s first run; the other
  16 `broken` rows it reported were the documented cross-repo
  false-positive class and were correctly left alone.
### Security

<!-- ## [0.1.0] - YYYY-MM-DD
### Added
- Initial release -->
