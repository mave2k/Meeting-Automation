# Feature: Project descriptions for the project classifier

Status: done

Planned against: commit `c128c4e`
Depends on: none (`08-project-context` is done — this plan builds on its classification call). Interacts with `07-watch-folder-config`: the classifier must stay inside `process_meeting()` so `--dry-run` never triggers it.

## Resume here
1. Start a fresh Claude Code session and run `/implement-step 05-project-descriptions`. It implements the first unchecked step below and stops.
2. Test that step as described in "How to test", then `git commit`.
3. Repeat until all steps are ticked; the last step sets Status to `done`.

Before step 1: if the code has changed since the planning commit (`git diff c128c4e -- meeting_processor/src`), check that "Approach" still matches the code. If it doesn't, update this plan before implementing.

## Goal
The classification call (`identify_project()`, plan 08) today sees only bare project names (`Halvorsen, Atlas, Blackwyse, Internal, Unknown`) and is told "Do not guess". A meeting that never says the client's name but talks about the client's systems (e.g. the "Atlas platform") therefore ends up as `Unknown` → empty `MOC:`, no project tags, no project context. Claude follows "Do not guess" strictly; Gemini guesses — so results also differ by provider. Afterwards every project can carry a short `description` (typical topics, systems, people) that the classifier sees, the classifier assigns a project whenever the transcript contains clear indications from that description, and its raw answer is logged so a classification can be traced.

## Out of scope
- Deterministic (non-AI) project detection: keyword rules, participant lists, filename hints.
- Giving the classifier the project context files (too large, grows with every project).
- Changing the note templates (`templates/*.md`) or `TEMPLATE_MARKERS` — `{PROJECT_NAMES}` stays as is there; when the classifier runs it overrides the note call's `project:` answer anyway (plan 08).
- A reason/explanation line in the classifier answer (decided: log the raw answer only).
- Changing how a chosen project is resolved to `MOC:` and tags.
- Merging or removing projects (e.g. Internal vs Blackwyse overlap) — a data decision for the user, addressed through the descriptions.
- Real client names in tracked files (this plan, `projects.example.toml`, README) — use the made-up projects.

## Approach
**`projects.toml` / `projects.example.toml`** — optional `description` per project (string; TOML `"""…"""` for multiple lines is fine):
```toml
[projects.Halvorsen]
wikilink    = "Halvorsen MOC"
tags        = ["halvorsen", "atlas"]
context     = ["halvorsen.md"]
description = "Halvorsen group: Atlas platform rollout, master data, data quality. People: Jane Doe, Erik Lund."

[projects.Internal]
wikilink    = "Blackwyse MOC"
tags        = ["internal"]
description = "Blackwyse-internal meetings without client participants (staffing, recruiting, internal initiatives)."
```
`projects.example.toml` gets descriptions for its made-up projects plus a comment explaining what a good description contains.

**`processor.py`:**
- `_load_projects()` — accept optional `description`; if present it must be a non-empty string, else `ConfigError` (one line, like the other fields).
- New helper `_project_list(content) -> str` — renders one line per project, `- <Name>: <description>` or `- <Name>` without description, plus a final `- Unknown: none of the above` (`RESERVED_PROJECT`). Multi-line descriptions: collapse whitespace to single spaces so each project stays one line.
- `prompts/identify_project.md` — replace `{PROJECT_NAMES}` with a new `{PROJECT_LIST}` placeholder (rendered by `_project_list`). Reword the strictness: choose the project whose description matches when the transcript contains clear indications (names, systems, topics from its description, even if the client name itself never appears); answer `Unknown` only if no project fits. Answer format unchanged: exactly one name on the first line, nothing else.
- `load_content()` — the `identify_project.md` marker check changes from `{PROJECT_NAMES}` to `{PROJECT_LIST}` (error message accordingly).
- `identify_project()` — render via `_project_list`; log the raw response at INFO before parsing, truncated to 200 chars, e.g. `Classifier raw answer: 'Halvorsen'` (use `!r` so whitespace/markdown is visible). Parsing (first non-empty line, strip, `_lookup_project`) unchanged.
- `process_meeting()` — run the classifier when **any project has context or a description** (today: context only). Keep it inside `process_meeting()`. Without either, behaviour is unchanged: a single AI call. A small helper or `Content` property (e.g. `classifier_enabled`) is fine; decide during implementation.

**LLM output contract:** unchanged. Note templates, `project:` / `extra_tags:` regexes and `TEMPLATE_MARKERS` are not touched.

## Steps
- [x] 1. Accept and validate optional `description` in `_load_projects()`; add descriptions + explanatory comment to `projects.example.toml`. Not used anywhere yet. (Afterwards the user writes real descriptions into the git-ignored `projects.toml`.)
- [x] 2. Add `_project_list()`; switch `prompts/identify_project.md` to `{PROJECT_LIST}` with the reworded strictness; update the marker check in `load_content()`; log the raw classifier answer in `identify_project()`.
- [x] 3. Run the classifier when any project has context **or** a description (`process_meeting()`), still only inside `process_meeting()`.
- [x] 4. Update README (projects section: `description` field, what a good description contains — typical topics, systems, people, delimitation from overlapping projects; classifier now also runs with descriptions only) and CLAUDE.md (Architecture: `description`, `_project_list`, `{PROJECT_LIST}`, run condition, raw-answer log). Set Status to `done` and update the plan index.

## Acceptance criteria
- A project with `description` appears with it in the classifier prompt; a project without appears with its name only; the list ends with `- Unknown: none of the above`.
- `description = ""` (or a non-string) gives a one-line config error at startup; projects without `description` keep working.
- `identify_project.md` without `{PROJECT_LIST}` gives a one-line config error.
- A real transcript that never mentions the client's name but its systems/topics from the description is classified as that project — with Claude **and** with Gemini.
- A clearly unrelated meeting still yields `Unknown` (`MOC: ""`).
- No project with context or description → exactly one AI call, as before.
- Every classifier run logs `Classifier raw answer: '…'`.

## How to test
- Step 1: start with an empty `description = ""` → config error; remove it → normal run.
- Step 2: print the rendered classifier prompt once (e.g. a short Python snippet calling `_project_list(load_content(load_config()))`) and check the list.
- Steps 2–3: re-run a real transcript from `examples/` (or the MacWhisper export) whose client name is never spoken: remove its line from `logs/meeting_processor_processed.txt`, run `meeting-processor "<file>"` with `provider = "claude"`, then with `provider = "gemini"`. Check the log lines `Classifier raw answer`, `Project identified`, `Project resolved`, and `MOC:` / tags in the Obsidian note.
- Step 3: temporarily remove all `context` and `description` entries → log shows no `Identifying project` line, one AI call.

## Open questions
- None blocking. The user writes the real descriptions in `projects.toml` after step 1 — most important: the delimitation between overlapping projects (Internal vs Blackwyse) and the system/people names of projects whose client name is rarely spoken.
