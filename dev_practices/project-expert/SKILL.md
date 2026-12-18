---
name: project-expert
description: >-
  Builds a project expert: an in-repo subagent plus a path-scoped CLAUDE.md routing rule, backed
  by a handoff pack (SPEC, DECISIONS with why, rejected options and provenance, QA,
  OPEN_QUESTIONS), so threads and orchestrators ask it design questions instead of the user. It
  answers from the pack, logs defaults and escalates only intent, scope or taste. Works with or
  without a pack and with or without a design chat. Audits the repo with repo-config and fills
  its gaps in the same PR. Handoff mode builds from a chat; harvest mode
  from repo docs, merged PRs, remind-me and cards; refresh appends; resolve answers Claude Code's
  open questions. Cloud-safe, monorepo-aware. Decisions and questions are logged in remind-me
  first; the pack's DECISIONS.md and OPEN_QUESTIONS.md are sealed exports of that log, so
  nobody hand-writes them. Formerly project-handoff. Use for "hand this off", "build an expert for X",
  "harvest X", "apply project-handoff to X", "stop relaying questions between sessions".
compatibility: >-
  Best with the rusty-remind-me MCP server and GitHub access (gh or a connected repo). Without
  them it still produces the pack as files to drop into the repo. WebFetch is optional.
metadata:
  version: "2.3.0"
---

# project-expert

A kickoff prompt is a lossy summary of the design chat: it carries *what* to
build and drops the *why*, so Claude Code asks, and the user ends up relaying
questions between sessions. This skill leaves a **project expert** in the repo:
a subagent that answers design questions from a searchable pack and the saved
dialog, so threads ask it, not the user, and no question is asked twice. It
lives in the repo because CLAUDE.md and the agent file travel with the checkout;
mods and local config don't reach cloud sessions. Cloud sessions don't always
load `.claude/agents/`, so CLAUDE.md carries a fallback that runs the same file
by hand.

Modes (all share the core procedure below):

- **Handoff**: end of a design chat. Source is the chat.
- **Harvest**: no single chat; a grown project, with or without a pack. Source
  is repo docs, PRs, remind-me, cards. See [references/harvest.md](references/harvest.md).
- **Refresh**: pack exists, project moved on. Append what was decided since.
- **Resolve**: "answer the open questions for X". Read OPEN_QUESTIONS.md, answer
  from the record, write answers back.
- **Migrate**: v1.x repo (`project-expert.md` agent, per-project CLAUDE.md block).

## Provenance: the rule that makes the pack trustworthy

Every decision and answer carries one tag; implementers treat them differently.

| Tag | Meaning | Implementer may change it? |
|---|---|---|
| `[stated]` | The user said it, picked it from options, or it's a standing preference | No, ask first |
| `[agreed]` | Claude proposed, the user accepted (handoff only) | No, ask first |
| `[default]` | Claude's or an agent's choice, never discussed | Yes, record why |
| `[open]` | Undecided; needs the user | Take the reversible option, or ask if blocking |

Never promote a `[default]` because nobody objected. When unsure: `[default]`.
Harvest is stricter: `[stated]` needs a quote of the user's own words (their
prompt, a chat turn, a memory that quotes them) and there is no `[agreed]`.
Not quotes, so `[default]`: agent-written docs, PRs and reviews posted under the
user's login; "owner approved" claims in docs (a lead to chase, not a source);
a model-written memory that paraphrases the user. A verbatim "User:" turn in a
dialog capture counts as a quote even if a model saved the capture. Discount the
summaries, memories and transcripts an earlier run of this skill wrote (they
repeat its guesses), but you may lift a verbatim user turn out of one. Quotes
may be trimmed, not reworded.

## Layout and naming

- **Slug:** the repo name (tags, pack). Agent name is the slug with `_` as `-`.
  Register other spellings (board key, entity) as remind-me aliases.
- **Expert:** `.claude/agents/<slug>-expert.md`, agent name `<slug>-expert`.
- **Pack root `<root>`:** `docs/handoff/`; monorepo: `<project dir>/handoff/`.
  Write the literal root into the expert file.
- **Routing:** the root CLAUDE.md holds ONE "Project experts" table (path globs
  to expert) plus the cloud fallback rule. Add a row; never a second block. A
  repo with only AGENTS.md gets a CLAUDE.md and one pointer line in AGENTS.md.
  Monorepo rows scope to the project's own paths so other projects are unaffected.
- **Cloud fallback:** if `subagent_type: "<slug>-expert"` isn't available, read
  the agent file fresh, spawn a general-purpose Agent whose prompt is its body
  plus the question. That counts as the expert; improvising does not.
- **Escalation** is three tiers (answer, default, escalate); the expert is the
  single writer of settled answers. Use the template's wording as is.

## Log first

remind-me's numbered log is the one home of decisions and open questions; the
pack's DECISIONS.md and OPEN_QUESTIONS.md are views of it. Every mode follows this.

- **Write.** `remind_me_add` with `project: <slug>`, tags `[<slug>]` and
  metadata `tag` (`stated`, `agreed` or `default`), `source` (the locator, and
  for `stated` the user's quote) and `rationale`. A decision: `memory_type:
  decision`, `decision_ref: "next"`, `rejected` when options were weighed,
  `answers` for each question it settles. A question: `memory_type: question`,
  `question_ref: "next"`, `blocking` (`y` or `n`). Search first: an entry
  already logged is cited, never logged again. Never pick a number.
- **Cite.** SPEC.md, QA.md, PRs and cards cite the returned `D<n>`/`Q<n>`
  with its memory id and don't restate the text.
- **Render.** `<root>/DECISIONS.md` and `<root>/OPEN_QUESTIONS.md` are the
  output of `rusty-remind-me export --template decisions` and `--template questions`
  with `--project <slug>`, ending in the seal line. Never edit them by hand.
  Regenerate with that CLI where the store runs, or `remind_me_export_memories`
  where it is callable; a session with neither leaves the file as it is and says
  so, and the daily drift check flags it. Each file gets a row in the repo's
  `packs.tsv` with the seal check in CI (rusty-remind-me's
  `scripts/check_export_seals.sh`), and the repo and its map join the list in
  rusty-remind-me's `scripts/check_export_drift.sh` so the drift check covers it.
  `decision_ref: "next"` needs the project registered in remind-me
  (`remind_me_project`). If it is not, the write is refused: take the fallback
  below and ask the owner to register it.
- **A hand-written pack already there** is not converted inside a refresh or
  resolve. New entries are logged as above, and the file gets one index row
  each (global number, short title, memory id, `see log` for the why) until its
  own switch PR folds in what the log lacks and replaces it with the export.
- **No remind-me, or the write refused** (an unregistered project, a missing
  field): say so in the reply and the PR body. A new pack is hand-written in the
  templates' fallback format, numbered locally (with an existing decision log,
  DECISIONS.md is a short pointer to it that keeps its numbering), and its OPEN_QUESTIONS.md opens
  with `- [ ] remind-me unavailable: log these entries and switch the pack to
  the export (project-expert § Log first)`. An existing generated pack gets no
  hand row: return the entry as `UNLOGGED:` with its source for the next
  session with remind-me.

## Core procedure

1. **Fork: repo config, then pack.** No repo (the request, remind-me and the
   session's repos name none): build the pack as files and offer to create one
   (don't unasked). Otherwise run repo-config's audit on the repo. Any gap (all of
   it for a README-only repo) is filled by repo-config on the handoff branch
   before the pack, answering its questions from the sources so it asks only what
   they leave open; it adapts existing files, never overwrites. A new ADR folder
   becomes the existing decision log (its decisions are logged as § Log first). No repo-config
   installed: list the gaps in the PR body, don't hand-write the set. Then: is
   there already a pack? Before any sweep, glob
   `**/handoff/SPEC.md` and `.claude/agents/*-expert.md`, then check what is not
   on the default branch: open PRs and remote branches touching `**/handoff/` or
   `.claude/agents/`. PRs can't be searched by path, so list the open ones and then each one's
   changed file *names* with REST: `gh api repos/<o>/<r>/pulls/N/files --jq
   '.[].filename'`. The GitHub MCP `get_files` returns whole patches even with
   `perPage=1`, and `list_pull_requests` returns full bodies; avoid both when
   you must stay blind. A title proves nothing. An open PR that adds a pack **is the
   pack**: do not build a second. Report it and ask once: extend it, supersede
   it, or leave it. Pack on main: refresh (below) and wire only the expert and
   routing row. None anywhere: continue.
2. **Intake.** Fill this from the request, then the repo, then remind-me. Mark
   each `[stated]` or `[default]` and list the `[default]`s in the PR body. Ask
   only about what blocks.

   | Field | Default |
   |---|---|
   | slug, repo | repo name; the current repo |
   | pack root | `docs/handoff/`; monorepo `<project dir>/handoff/` |
   | scope globs | `**`; monorepo: project paths only (board `board_projects`, trying `_` and `-` spellings and using the key with cards; manifests; the user's list) |
   | existing decision log | search `DECISIONS.md`, ADR folders, the project's remind-me log; found means fold, don't fork |
   | design chat link | from the request, else `unknown`; never invent one |
   | remind-me tags / entity | `[<slug>]`, `{kind: project, name}`, plus `project-expert` |
   | reviewer | from the request, else none |
3. **Source** by mode (below). Imagine the engineer building this tomorrow and
   answer what sources settle; the rest is `[default]` or `[open]`. Never invent
   a decision: unsourced goes to OPEN_QUESTIONS. Report every source you could
   not read (an unreachable chat link, a share page that renders empty, a
   filtered-out board) instead of guessing its content.
4. **Close cheap gaps.** Ask only about `[open]` items that are blocking or
   expensive to reverse: at most 4 questions, one round, `AskUserQuestion`.
   Answers become `[stated]`. If nothing qualifies, ask nothing.
5. **Write the pack** from [references/templates.md](references/templates.md):
   SPEC.md (first lines `Design chat:` link and `remind-me tag:`), DECISIONS.md,
   QA.md, OPEN_QUESTIONS.md, the expert file, the routing row. DECISIONS.md and
   OPEN_QUESTIONS.md are rendered after step 6 (§ Log first). An existing ADR
   folder or log keeps its own numbers as each entry's `source`. QA.md holds
   pre-answered questions, each citing its source, only what sources settle.
   Keep volatile facts (test counts, board state) out unless re-verified. Keep
   it terse: the pack is searched, not read.
   **Commit what the pack cites.** Any document the spec or pack names as a
   reference (a concept doc, .docx, Claude Doc or artifact made in the chat) goes
   into the repo under `docs/concept/` or `<root>/sources/`, converted to Markdown
   (`pandoc -t gfm`; a Claude Doc via the Docs export `markdown`) and marked not
   binding. If it relies on charts, diagrams or images, add the `html` export beside
   it so the visuals survive. A chat link alone is not a source a
   cloud session can read. If you can't get the file, list it in OPEN_QUESTIONS
   and the PR body as unreadable; never leave a reference that points outside the repo.
6. **Persist to remind-me** (skip if absent and say so). Handoff: one
   `remind_me_auto_capture` of the full dialog, tags `[<slug>, project-expert]`,
   `metadata.chat_url`; that is the end-of-chat capture. Then log every
   decision, `[default]` included, and every `[open]` item as a question, as
   § Log first says; the `default` tag keeps a default revisable. Render
   DECISIONS.md and OPEN_QUESTIONS.md and add their `packs.tsv` rows. QA stays
   in the pack only. Harvest also adds one `fact`: date, sha, sources read,
   counts per tag.
7. **Deliver.** Reachable repo: branch `handoff/<slug>` from the default branch,
   or from the unmerged docs branch that holds the decision log (say so in the
   PR). One PR, the repo's PR template if any. Request the named reviewer; the PR
   author can't be one, so with none named say in the body that review is needed. The body lists
   the intake `[default]`s, every unreadable source, **every OPEN_QUESTIONS
   item you could not source**, and how the two files were rendered (or that
   remind-me was unavailable). `remind_me_add` the PR (opened, branch, why).
   No repo yet: `SendUserFile` (offer to create the repo; don't unasked).
   Handoff mode ends with a kickoff prompt of at most 6 lines pointing at
   `<root>/` and the first slice; the files are the source of truth.
8. **Acceptance.** Run [references/acceptance.md](references/acceptance.md)
   with a separate agent, not the author. A fail means not done. Also grep the
   spec and pack for every document they cite as a reference: each must resolve
   to a file in the repo or be listed as unreadable in OPEN_QUESTIONS.
9. **Wrap-up retro** (end of file).

## Handoff mode sources

Run `remind_me_search` on the project first. Find the design chat link from
`recent_chats` / `conversation_search` (the `url`); ask or record `unknown`. Work
through [references/implementer-questions.md](references/implementer-questions.md)
and write down every question you'd ask, usually 20 to 40; answer each from the
chat and tag it.

## Harvest mode sources

Follow [references/harvest.md](references/harvest.md): repo docs and the
existing log first, then remind-me, the chat link (try WebFetch; a share page
that renders without the conversation is *not* read), board cards, merged PRs.
Sweeps are tag + `query`; trimmed results are fetched with `remind_me_get`.

## Refresh mode

Pack exists. Re-harvest only what changed since `Harvested: <date> @ <sha>`;
log new decisions (§ Log first) and regenerate, never edit a row. Handled in
harvest.md.

## Resolve mode

When the user returns Claude Code's questions ("answer the open questions for
X"). Inside the repo the expert handles most; resolve is for its escalations
and pre-expert repos.

1. Collect questions: the user's, plus `<root>/OPEN_QUESTIONS.md`, else the
   project's open questions in remind-me (`memory_type: question`, and older
   `[<slug>, open-question]` action items).
2. Answer from the record: pack, then remind-me (`include_raw: true`), then the
   original chat at the `Design chat:` link. Tag each. Ask anything still `[open]`
   in one batched `AskUserQuestion`. Say plainly when the design never
   considered a question; that is how design gaps surface.
3. Write back as step 6: log each answer as a decision whose `answers` names
   the question, so the question reads answered in the export, and
   `remind_me_resolve` any older `open-question` action item it settles. Repo reachable:
   regenerate DECISIONS.md and OPEN_QUESTIONS.md, add QA.md entries, PR from a
   branch. Else write
   `<root>/RESOLVED-<date>.md` (answer, tag, target file) and send it.
4. Reply with a short answered / still-open list.

## Migrate mode

A repo with the old `.claude/agents/project-expert.md` or a per-project
CLAUDE.md block changes as one PR: rename the agent to `<slug>-expert.md`, set
its `name`, add the remind-me load step, precedence lines and § Log first
record step from the template;
replace the old block with the single "Project experts" table; keep the pack
untouched; run acceptance. Known: PythRust (PR #100).

## Wrap-up retro: handoff, harvest and first-time builds only

When a pack is delivered, run a [`meta/skill-retro`](../../meta/skill-retro)
pass on this skill, based on how the run went: did the fork and intake catch
what they should, was provenance hard to apply, did delivery work in this
environment, were any sources unreadable? Running it is automatic and safe
unattended; *applying* findings is a separate follow-up the user approves
through skill_pack's PR workflow. Refresh, resolve and migrate don't trigger it
(a few rows written back; a retro would outweigh the work). The user can ask.
