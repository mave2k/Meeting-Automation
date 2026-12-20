# Meeting Processor

Automatically turns meeting transcripts (MacWhisper, MS Teams, Zoom, …) into structured Obsidian notes using an AI model of your choice.

**Workflow:**
Record → Transcribe (MacWhisper) or download the transcript (Teams, Zoom) → Save it to the watch folder → Folder watcher triggers script → Formatted note appears in Obsidian

---

## Requirements

- macOS (Automator is required for the folder watcher)
- [MacWhisper](https://goodsnooze.gumroad.com/l/macwhisper) (Pro recommended for speaker recognition)
- [Obsidian](https://obsidian.md) with the [Local REST API](https://github.com/coddingtonbear/obsidian-local-rest-api) plugin installed and enabled
- Python 3.11 or newer (check with `python3 --version`)
- An API key for at least one supported AI provider (see below)

---

## Supported AI Providers

| Provider | `provider` value | Section in `config.toml` | Get an API key |
|---|---|---|---|
| Google Gemini | `gemini` | `[gemini]` | [aistudio.google.com](https://aistudio.google.com) |
| Anthropic Claude | `claude` | `[claude]` | [console.anthropic.com](https://console.anthropic.com) |
| OpenAI GPT | `openai` | `[openai]` | [platform.openai.com](https://platform.openai.com) |
| AWS Bedrock (EU-only; Claude, Mistral, Nova, Llama, …) | `bedrock` | `[bedrock]` | AWS console — see [AWS Bedrock (EU-only)](#aws-bedrock-eu-only) |

The model for each provider is set by `model` in its section.

Only the SDK for your chosen provider needs to be installed.

---

## Supported Transcript Formats

| Extension | Typical source | How it is read |
|---|---|---|
| `.json` | MacWhisper export | Speaker + text per segment; date from the export's metadata if present |
| `.vtt` | MS Teams, Zoom, other meeting tools | Speaker from `<v Name>` (Teams) or a leading `Name: ` (Zoom); timestamps, cue IDs and formatting tags are removed; consecutive cues of the same speaker are merged into one turn |
| `.srt` | Subtitle exports | Same as `.vtt` (speaker from a leading `Name: `) |
| `.txt` | Any plain-text transcript or notes | Passed to the AI unchanged — no speaker detection |

Every format is turned into the same `Speaker: text` transcript before it goes to the AI, so the note looks the same regardless of the source. Other file types (e.g. `.pdf`, `.docx`) are skipped with `Skipping unsupported file type` in the log. MS Teams' default `.docx` download is not supported — download the transcript as `.vtt` instead.

**Meeting date** — determined in this order:
1. The date in the file's metadata (MacWhisper `.json` with metadata only)
2. The first `YYYY-MM-DD` date anywhere in the filename, e.g. `MDM Core Team Sync_2026-09-17.vtt` or `2026-05-12 Client Call.srt`
3. The file's modification time (logged as a warning)

Teams and Zoom transcripts carry no date inside the file, so put the date in the filename.

**Note type** — add a template name right before the extension to pick a different note template for that file, e.g. `Steering Committee 2026-06-03.mom.vtt` for formal Minutes of Meeting. Works for every format. See [Note Templates](#note-templates).

**Samples** — `meeting_processor/samples/` contains one synthetic file per format (invented names and content) for trying things out without a real meeting.

---

## Note Templates

A note template is a Markdown file in `meeting_processor/templates/` holding the complete instruction (prompt) for the AI, including the note layout it should produce. The file name without `.md` is the template name.

| Template | Produces |
|---|---|
| `summary` | Concise personal reference note — distilled bullets, brevity over completeness |
| `mom` | Formal, exhaustive Minutes of Meeting with attributions, suitable for sending to participants |

**Which template is used**
1. If the transcript's filename has a template name right before the extension, that template is used: `Client Call.mom.vtt` → `templates/mom.md`. Case doesn't matter.
2. Otherwise the default from `config.toml` is used:
   ```toml
   [template]
   active = "summary"
   ```
   A suffix that is not a template name is ignored, so `Review v1.2.vtt` simply uses the default.

The template name is added to the note's tags (`summary`, `mom`, …), so you can filter notes by type in Obsidian. The log shows which template was used for each file.

**Adding a new note type** — no code change needed:
1. Copy an existing template, e.g. `templates/summary.md` → `templates/steering.md`.
2. Edit the instructions and the note layout.
3. Use it with `Call.steering.vtt`, or make it the default with `active = "steering"`.

Rules for templates (checked on every run — a broken template stops the run with a one-line error before anything is processed):
- **Filename:** lowercase letters, digits, `-` and `_` only (`steering.md`, `client-call.md` — not `My Template.md`), because the name becomes a tag and a filename suffix.
- **Required markers:** every template must contain `{TITLE}`, `{PROJECT_NAMES}`, `project:` and `extra_tags:`. The script relies on them to set the note title, link the MOC and build the tag list (`project:` is where the AI names the project; the script turns that line into `MOC:`) — keep the frontmatter part of an existing template as it is and only change the rest.

**Placeholders** the script fills in before sending the template to the AI:

| Placeholder | Replaced with |
|---|---|
| `{DATE}` | Meeting date (see [date determination](#supported-transcript-formats)) |
| `{AI_NAME}` | Provider and model, e.g. `Gemini (gemini-2.5-flash)` |
| `{PROJECT_NAMES}` | The project names from `projects.toml`, plus `Unknown` |
| `{TITLE}` | Left for the AI to copy into the frontmatter; the script later replaces it with the note's `# H1` heading, which also becomes the filename |

---

## Project Context

You can give the AI background knowledge about a project — who is who, how names are spelled, what the abbreviations mean — so that notes of that project's meetings get names, roles and terms right.

**Setup**
1. Create the folder `meeting_processor/project_context/` (next to `projects.toml`). It is ignored by git, because context files usually contain real client information.
2. Write one or more Markdown files there, e.g. `project_context/halvorsen_context.md`.
3. List them in the project's table in `projects.toml`:
   ```toml
   [projects.Halvorsen]
   wikilink = "Halvorsen MOC"
   tags     = ["halvorsen"]
   context  = ["halvorsen_context.md"]

   # Several projects may share a file, and a project may list several files
   [projects.Clarion]
   wikilink = "Medivia MOC"
   tags     = ["medivia", "clarion", "vantix"]
   context  = ["medivia_programme.md", "clarion_team.md"]
   ```
   `context` is optional; `context = []` means no context. Sub-folders inside `project_context/` are fine (`["medivia/team.md"]`); files outside it are not allowed.

**What makes a good context file** — short and factual. Keep it to what helps the AI understand and spell the meeting correctly:
- People and their roles (client side and your side)
- Correct spellings of names, companies, systems and products
- Glossary: abbreviations and internal terms ("second plant" = plant Bergen)
- Project goals and the current phase

Leave out meeting history and past decisions — the AI is told the context is background and must not report it as discussed or decided, but the less there is to confuse with the meeting, the better. Example:
```markdown
# Halvorsen rollout
- Halvorsen project lead: Dr. Ingrid Solberg (client side)
- Anna Weber: our project manager; James Okafor: our technical lead
- "Second plant" = plant Bergen, go-live August 2026
```

**How it works** — as soon as at least one project has `context` or a `description`, every meeting is processed in two AI calls:
1. **Project identification** — a short call sends the transcript with the project list — each project with its `description`, if it has one — (`prompts/identify_project.md`) and asks which project it belongs to. The AI picks a project when the transcript clearly points to it (people, systems or topics from its description), even if the client name is never mentioned, and answers `Unknown` only if nothing fits. The log shows the AI's raw answer and the result: `Classifier raw answer: 'Halvorsen'`, then `Project identified: Halvorsen (context: halvorsen_context.md, 4,213 chars)`, or `(no context)` for a project without context files and for `Unknown`.
2. **Note** — the normal call with the note template; if the identified project has context files, their text is sent along with the transcript, clearly marked as background.

The identified project is the one that counts: it decides the note's `MOC:` link and project tags, so a note is never filed under one project but written with another project's background. If the note call names a different project, the log says `Note call answered project '…' — using identified project '…'`.

**Cost** — the transcript is sent twice, so each meeting costs roughly one extra transcript's worth of input tokens and takes about 5–15 seconds longer. Without any `context` or `description` in `projects.toml` there is only one call, exactly as before.

---

## Setup

### 1. Get the code and create the watch folder

```zsh
mkdir -p ~/Projects
git clone https://github.com/mave2k/Meeting-Automation.git ~/Projects/Meeting\ Automation
mkdir -p ~/Projects/Meeting\ Automation/MacWhisper-Exports
```

The code then lives in:
```
~/Projects/Meeting Automation/meeting_processor/src/meeting_processor/processor.py
```

`logs/` is created automatically on the first run. The paths in this README and in the Automator script assume this location — if you clone elsewhere, adjust them.

### 2. Create a Python virtual environment

```zsh
cd ~/Projects/Meeting\ Automation/meeting_processor
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install -e .          # installs the `meeting-processor` command (editable)
```

**What these commands do**

- **`.venv`** is a private toolbox for this project: its own Python plus its own libraries, isolated from the rest of your Mac. This is why Automator calls `.venv/bin/meeting-processor` instead of a system Python.
- **`pip install -r requirements.txt`** installs the libraries the script depends on (Gemini/Claude/OpenAI SDKs, `boto3` for AWS Bedrock, `requests`) into the toolbox.
- **`pip install -e .`** registers this project's own code in the toolbox. It reads `pyproject.toml`, which tells pip the project name, where the code is (`src/`), where to take the dependency list from (`requirements.txt`) and which command to create (`meeting-processor`, which runs `main()` in `processor.py`). "Editable" (`-e`) means the toolbox points at your source files instead of copying them, so edits to `processor.py` take effect immediately.

You only need to rerun the install commands if you recreate the `.venv`, add a library to `requirements.txt` (rerun the first), or change the entry point in `pyproject.toml` (rerun the second).

### 3. Configure the script

A fresh clone contains only templates for your personal settings. Create two files from them in `meeting_processor/` — both are ignored by git, so your keys and client names never get committed:

| Create | From | Contains |
|---|---|---|
| `config.toml` | `config.example.toml` | API keys, AI provider and model, Obsidian connection, default note template |
| `projects.toml` | `projects.example.toml` | Your projects (MOC link + tags) and the tags added to every note |

The script won't run until both exist; if one is missing or incomplete, it stops with a one-line `Config error: …` that names the file and the problem.

**API keys, provider, models, Obsidian** — these live in `config.toml`, which is ignored by git so your keys never get committed. Create it from the template:

```zsh
cd ~/Projects/Meeting\ Automation/meeting_processor
cp config.example.toml config.toml
```

Then open `config.toml` and fill in:

```toml
[ai]
provider = "gemini"            # gemini | claude | openai | bedrock

[gemini]
api_key = "your-key-here"
model   = "gemini-2.5-flash"   # change model here if needed
                               # for AWS Bedrock see "AWS Bedrock (EU-only)" below

[obsidian]
host    = "https://127.0.0.1:27124"
api_key = "your-key-here"      # Obsidian → Settings → Local REST API
folder  = "+/Meetings"         # folder path inside your vault

[template]
active = "summary"             # default note template (a file in templates/)
```

Only the selected provider needs a key and model; the sections of the other providers may keep their `YOUR_…` placeholders. The script checks the file on every run and stops with a one-line `Config error: …` in the log if something is missing — before calling the AI or writing to Obsidian.

**Projects and tags** — live in `projects.toml`, which is ignored by git because it contains your real client names. Create it from the template, which holds made-up example projects:

```zsh
cp projects.example.toml projects.toml
```

Then replace the examples with one table per project you want to track:
```toml
# Tags added to every note regardless of project
default_tags = ["meeting", "transcript"]

[projects.Halvorsen]
wikilink = "Halvorsen MOC"   # exact name of an existing MOC note → MOC: "[[Halvorsen MOC]]"
tags     = ["halvorsen"]     # tags always applied for this project

[projects."Medivia Health"]  # names with spaces need quotes
wikilink = "Medivia MOC"
tags     = ["medivia"]
```

The AI picks the project name from these keys based on the transcript content (`Unknown` if none fits — so `Unknown` can't be used as a project name). The script then writes the project's `wikilink` into the note as the parent link `MOC: "[[…]]"`. Several projects may share one MOC (e.g. a sub-project, a partner company, or `Internal` → your own company's MOC, each with its own tags — see `projects.example.toml`).

- The AI's answer is matched ignoring case and surrounding spaces (`internal` finds `Internal`), so two project names that differ only in case are not allowed.
- If the answer is `Unknown` or not a configured project, the note gets `MOC: ""` and no project tags — the script never links to a note name that isn't in `projects.toml`.
- `wikilink` is **not** checked against your vault. A typo gives a broken (greyed-out) link — fix the name in `projects.toml`.

The AI also generates 2–4 additional content-specific tags automatically. Project tags, `default_tags`, the template name and the AI tags are merged and deduplicated before writing to Obsidian.

**Project descriptions (optional)** — by default the AI only sees the bare project names, so a meeting that never mentions the client by name ends up as `Unknown`. A short `description` lets it recognise the project from what is discussed:
```toml
[projects.Atlas]
wikilink    = "Halvorsen MOC"
tags        = ["halvorsen", "atlas"]
description = "Rollout of the Atlas platform at Halvorsen: migration waves, cutover, interfaces. People: Jane Doe, Erik Lund."

[projects.Internal]
wikilink    = "Northbridge Consulting MOC"
tags        = ["internal"]
description = """
Northbridge-internal meetings without client participants: \
staffing, recruiting, team rituals.
"""
```
A good description is one or a few sentences with what actually comes up in that project's meetings:
- typical topics and the phase the project is in
- systems, products and platforms (often named more often than the client)
- people who regularly attend (client side and your side)
- how it differs from overlapping projects (e.g. `Internal` vs. your own company's sales meetings, a sub-project vs. its parent)

`description` is optional; if present it must not be empty. Multi-line descriptions (`"""…"""`) are joined into one line for the AI. As soon as any project has a `description` (or `context`), project identification runs as a separate AI call before the note — see [Project Context → How it works](#project-context).

**Project context (optional)** — a project can list Markdown files with background knowledge (`context = ["halvorsen_context.md"]`) that are sent to the AI with that project's meetings. See [Project Context](#project-context).

**Note templates** — the note format is defined by the Markdown files in `templates/`; `summary` is used by default. See [Note Templates](#note-templates) to change the layout or add a new note type.

### 4. Set up the Automator Folder Action

1. Open **Automator** → New Document → **Folder Action**
2. Set the watched folder to `~/Projects/Meeting Automation/MacWhisper-Exports`
3. Add a **Run Shell Script** action with Shell: `/bin/zsh` and Pass input: `as arguments`
4. Paste the contents of [`meeting_processor/automator/folder-action.sh`](meeting_processor/automator/folder-action.sh) (a reference copy — Automator does not read the file, so paste it again after changing it)

Every file dropped into the folder is passed on; the script itself decides whether the format is supported and skips the rest. Hidden files (`.DS_Store`) and folders are ignored. Each run is logged to `logs/automator.log` with its exit code. (Older versions of this script had an `if [[ "$f" == *.json ]]` filter — replace it with the current version, otherwise `.vtt`, `.srt` and `.txt` files never reach the script.)

5. Save the Folder Action

To verify it is active: right-click the watch folder in Finder → **Services → Folder Actions Setup** → confirm the action is listed and checked.

### 5. Test manually

Before relying on the Automator trigger, run the script directly on a real export:

```zsh
cd ~/Projects/Meeting\ Automation/meeting_processor
source .venv/bin/activate
meeting-processor ~/Projects/Meeting\ Automation/MacWhisper-Exports/your-export.json
```

A new note should appear in your Obsidian vault within a few seconds. Check `logs/meeting_processor.log` for detailed output.

---

## Daily Workflow

**MacWhisper**
1. Record the meeting in MacWhisper with speaker recognition enabled
2. When done: **Export** in MacWhisper with these settings:
   - Style: `Transcript`
   - Format: `.json`
   - Grouping: `People`
3. Save the export to `~/Projects/Meeting Automation/MacWhisper-Exports/`
4. The Automator action fires automatically → note appears in Obsidian in ~30 seconds

**MS Teams / Zoom**
1. Download the meeting transcript as `.vtt` (Teams: in the meeting's Recap → Transcript → Download → `.vtt`; Zoom: the cloud recording's transcript file)
2. Make sure the filename contains the meeting date as `YYYY-MM-DD` (Teams usually adds it; otherwise rename) — add `.mom` (or another template name) before `.vtt` for Minutes of Meeting
3. Save it to `~/Projects/Meeting Automation/MacWhisper-Exports/` — the rest is the same

---

## Output Format

The note layout is defined by the template (see [Note Templates](#note-templates)). With the default `summary` template, each note contains:

- **Frontmatter** — `title`, `type`, `date`, `participants`, `MOC` (link to the project's MOC note), `summary`, `tags`:
  ```yaml
  ---
  title: "Halvorsen Rollout Sync – Approval Workflow"
  type: meeting
  date: 2026-07-07
  participants:
    - Anna Weber
    - James Okafor
  MOC: "[[Halvorsen MOC]]"
  summary: "Pilot plant is live; approval workflow must be faster before the second plant."
  tags:
    - halvorsen
    - meeting
    - transcript
    - summary
    - approval-workflow
  ---
  ```
- **TL;DR** — 2–3 sentence overview
- **Context** — why the meeting happened
- **Key Discussion Points** — one bullet per topic
- **Decisions** — explicit outcomes, or "None recorded"
- **Action Items** — checkbox list with owners
- **Open Questions** — follow-ups (omitted if none)

The `mom` template produces a more formal and complete structure with speaker attributions. The note filename matches the `title` frontmatter field exactly.

---

## Log Files

All logs are written relative to the script location in `logs/`:

| File | Written by | Contains |
|---|---|---|
| `automator.log` | Automator shell script | File detection events, start/finish timestamps |
| `meeting_processor.log` | Python script | Parsing, AI call, Obsidian write, errors with full tracebacks |
| `meeting_processor_processed.txt` | Python script | Paths of all successfully processed files (prevents reprocessing) |

---

## Troubleshooting

| Symptom | What to check |
|---|---|
| `Config error: config.toml not found` | Copy `config.example.toml` to `config.toml` in `meeting_processor/` and fill it in |
| `Config error: … is not valid TOML` | Syntax error in `config.toml` — the message names the line; values must be in double quotes |
| `Config error: [ai] provider = …` | `provider` must be exactly `gemini`, `claude`, `openai` or `bedrock` |
| `Config error: [bedrock] region …` | `region` is missing or not an EU region — use an `eu-…` region, e.g. `eu-central-1` (see [AWS Bedrock (EU-only)](#aws-bedrock-eu-only)) |
| `Config error: [bedrock] model uses the "global." inference profile …` (or `us.`, `apac.`, …) | That profile may process data outside the EU — copy the model's `eu.…` inference profile ID instead |
| `Config error: [bedrock] max_tokens = … — must be a positive integer` | Write it as a number without quotes (`max_tokens = 8192`), or remove the line to use the default 4096 |
| `Config error: [<section>] api_key is empty or a placeholder` | Fill in that key (or `model`/`host`/`folder`, whichever is named) in `config.toml` |
| `Config error: config.toml: [template] active is missing` | Add the `[template]` section with `active = "summary"` to `config.toml` (see `config.example.toml`) |
| `Config error: Template '…' not found in templates/` | `[template] active` names a template that doesn't exist — the message lists the available ones; check spelling |
| `Config error: Template templates/….md is missing required marker(s): …` | Put the named marker(s) back into that template — copy the frontmatter block from `templates/summary.md` |
| `Config error: Invalid template filename '…'` | Rename the file in `templates/` to lowercase letters, digits, `-` or `_` only (e.g. `My Template.md` → `my-template.md`) |
| `Config error: No templates found` | `templates/` is missing or empty — restore it with `git checkout -- templates/` |
| `Config error: projects.toml …` | The message names the problem: file missing (copy `projects.example.toml` to `projects.toml`), invalid TOML, a project without `wikilink` or `tags`, a project named `Unknown` (reserved), or two projects that differ only in case (`Halvorsen` / `halvorsen`) |
| `Config error: projects.toml: [projects.…] context must be a list of .md filenames` | Write `context` as a list in square brackets, even for one file: `context = ["x_context.md"]`, not `context = "x_context.md"` |
| `Config error: [projects.…] context file '…' must be a .md file` | Context files must be Markdown — rename the file (and the entry) to end in `.md` |
| `Config error: [projects.…] context file '…' must be inside project_context/` | The entry contains `..` or an absolute path — move the file into `project_context/` and list it by its name (or `subfolder/name.md`) |
| `Config error: [projects.…] context file '…' not found in project_context/` | Check the spelling of the file name in `projects.toml` against the file in `project_context/` |
| `Config error: project_context/ not found` | A project has `context` but the folder doesn't exist — create `meeting_processor/project_context/` next to `projects.toml` |
| `Config error: [projects.…] context file '…' is empty` | Write some content into the file, or remove it from `context` |
| `Config error: [projects.…] context file '…' is not valid UTF-8` | Re-save the file as UTF-8 in your editor |
| `Config error: projects.toml: [projects.…] description must be a non-empty string` | Write a description in quotes (`description = "…"`) or remove the line |
| `Config error: prompts/identify_project.md …` | The project identification prompt is missing or lost its `{PROJECT_LIST}` marker — restore it with `git checkout -- prompts/identify_project.md` |
| Wrong project identified / wrong `MOC` with context or descriptions configured | `Classifier raw answer: '…'` shows exactly what the AI answered, `Project identified: …` what the script made of it (it decides the MOC, not the note call). `Classifier answer '…' matches no project` means the AI answered a name that isn't in `projects.toml`. Sharpen the project's `description` (systems, people, topics; delimitation from similar projects) or make the project key closer to how the project is named in meetings |
| AI call fails with 401 / invalid API key | The key in the selected provider's section of `config.toml` is wrong or was rotated |
| Bedrock: `AccessDeniedException` / `UnrecognizedClientException` mentioning the API key or token | The Bedrock API key in `[bedrock] api_key` is wrong, deleted or **expired** — create a new one (see [AWS Bedrock (EU-only)](#aws-bedrock-eu-only), step 3). The file is not marked as processed, so it is retried on the next run |
| Bedrock: `AccessDeniedException … don't have access to the model` | The model isn't enabled for your account yet — open it in the Bedrock model catalog (Anthropic: submit the one-time use-case form) and check that the console region is Frankfurt |
| Bedrock: `ValidationException … model identifier is invalid` / `ResourceNotFoundException` | Typo in `[bedrock] model`, or the model isn't offered in your `region` — copy the ID again from the console in the same region |
| Bedrock: `ValidationException … on-demand throughput isn't supported` | The model can only be called through an inference profile — use its `eu.…` ID instead of the plain `vendor.model…` ID |
| Bedrock: `ValidationException` mentioning `maxTokens` | The model allows fewer output tokens than `[bedrock] max_tokens` — lower it |
| Log warning `Bedrock output was truncated at max_tokens = …` | The note was cut off — raise `[bedrock] max_tokens` in `config.toml` (e.g. `8192`) and re-run the file |
| Bedrock: `AccessDeniedException … Authentication failed: Please make sure your API Key is valid` although the key is active | The key may be a **Mantle** key (IAM user `MantleApiKey-…`, the default of the Bedrock console since mid-2026). Those don't work with `bedrock-runtime` — set `endpoint = "mantle"` (see [Bedrock Mantle endpoint](#bedrock-mantle-endpoint-claude-only)) |
| Mantle: `AuthenticationError 401 … security token … is invalid` | The key in `[bedrock] api_key` is wrong, deleted or expired, or the IAM user lacks `bedrock-mantle:` permissions (e.g. a `BedrockAPIKey-…` key from the legacy console is meant for `endpoint = "runtime"`) |
| `Config error: [bedrock] endpoint = "mantle" needs an EU region …` | Mantle is only allowed in `eu-west-1` (Ireland) or `eu-north-1` (Stockholm) — see [Bedrock Mantle endpoint](#bedrock-mantle-endpoint-claude-only) |
| `Bedrock returned no text (… stopReason: …)` | The model answered without text; `stopReason` says why (e.g. `content_filtered` → the model's guardrail blocked it). Try again or use another model |
| Nothing happens after export | Finder → right-click watch folder → Services → Folder Actions Setup → confirm action is checked |
| `ModuleNotFoundError` | Confirm the venv is activated; re-run `pip install -r requirements.txt` |
| Obsidian write fails (401) | `[obsidian] api_key` in `config.toml` is wrong — copy it again from Obsidian → Settings → Local REST API |
| Obsidian write fails (404) | `[obsidian] folder` in `config.toml` does not exist in your vault — create it first |
| `MOC` is empty (`MOC: ""`) | The AI answered `Unknown` or a name that isn't in `projects.toml` — the log line `Project unresolved: '…'` shows its answer (with project context or descriptions configured: the `Classifier raw answer: …` and `Project identified: …` lines). Without a `description`, the project name in `projects.toml` must loosely match how the project is mentioned in the transcript; add a `description`, adjust the key name or add the project |
| `MOC` link is greyed out / "create note" in Obsidian | The `wikilink` in `projects.toml` doesn't match an existing note exactly (it is not checked against the vault) — fix the spelling |
| Wrong or missing title | Check `logs/meeting_processor.log` for the extracted H1 value; the AI may have omitted the heading |
| Date is today instead of meeting date | The file has no date metadata (MacWhisper bare-array JSON, all `.vtt`/`.srt`/`.txt`) and no `YYYY-MM-DD` in its filename, so the file modification time was used — put the date in the filename |
| `Skipping unsupported file type` | The extension is not `.json`, `.vtt`, `.srt` or `.txt` — e.g. a Teams `.docx` transcript; download it as `.vtt` instead |
| `.vtt`/`.srt`/`.txt` files are never picked up | The Automator script still has the old `if [[ "$f" == *.json ]]` filter — remove it (see setup step 4) |
| Everyone shows as `Unknown` | The `.vtt`/`.srt` file has no speaker names (neither `<v Name>` nor `Name: ` in the cues); for `.txt` this is expected — it is passed through without speaker detection |
| Wrong note type (e.g. summary instead of MoM) | The template name must come directly before the extension and match a file in `templates/`: `Call.mom.vtt`, not `Call.vtt.mom` or `Call mom.vtt`; the log line `Processing (template: …)` shows which one was used |

---

## Switching AI Provider

Change one line in `config.toml`:

```toml
[ai]
provider = "claude"   # was "gemini"
```

Make sure `api_key` and `model` in the `[claude]` section are filled in and the SDK is installed (`pip install anthropic`). No code changes needed — the note's footer shows the configured model.

---

## AWS Bedrock (EU-only)

Use `provider = "bedrock"` when transcripts (client data) may only be processed inside the EU. Bedrock offers models from several vendors (Anthropic Claude, Mistral, Amazon Nova, Meta Llama, …); you pick one by its Bedrock model ID, and switching models needs no code change. The script talks to all of them through the same Bedrock API (Converse).

### One-time setup in the AWS console

You only need your normal AWS console login — no IAM knowledge and no access keys. AWS console menu names change from time to time; if one doesn't match, look for the closest equivalent.

1. **Region:** in the region selector at the top right, choose **Europe (Frankfurt)** (`eu-central-1`). Keys, model access and model IDs are shown per region, so stay in Frankfurt for all following steps.
2. **Pick a model:** **Amazon Bedrock → Model catalog**. Open the model you want to use.
   - Anthropic models: AWS asks once for a short use-case form before the first use.
   - Models sold through the AWS Marketplace need a payment method on the account.
3. **Create an API key:** **Amazon Bedrock → API keys → Generate long-term API key**.
   - Choose an expiry (e.g. 90 or 365 days) and **put the expiry date in your calendar** — after it, every call fails with an access-denied error until you create a new key.
   - Copy the key immediately (it is shown only once) into `[bedrock] api_key` in `config.toml`.
   - Behind the scenes, AWS creates a dedicated IAM user (`BedrockAPIKey-…`) that may only use Bedrock. If the key leaks, delete that user or the key in the IAM console.
   - **Never create access keys for your root user** (IAM → Security credentials → Access keys). They would give full control over your AWS account and are not needed here.
4. **Copy the model ID:** **Amazon Bedrock → Cross-region inference** (or the model's catalog page) lists inference profiles. Copy the ID that starts with **`eu.`** (e.g. `eu.anthropic.claude-…`) into `[bedrock] model`.
5. **Optional but recommended:** set a monthly budget alert under **Billing and Cost Management → Budgets** — Bedrock bills per token to your AWS account.

Then in `config.toml`:

```toml
[ai]
provider = "bedrock"

[bedrock]
api_key = "your-bedrock-api-key"
region  = "eu-central-1"                  # must be an EU region (eu-…)
model   = "eu.anthropic.claude-…"         # the eu. inference profile ID from step 4
# max_tokens = 4096                       # optional: maximum length of the AI's answer
```

Run `pip install -r requirements.txt` once (installs `boto3`), then test with a sample transcript (see [Setup step 5](#5-test-manually)). The note's footer shows `Bedrock (<model ID>)`.

`max_tokens` limits the length of the AI's answer (default 4096). If a long `mom` note is cut off, the log shows `Bedrock output was truncated …` — raise it (e.g. `8192`). If a model rejects the value, lower it.

### How the EU rule is enforced

The script checks two things at startup and refuses to run (`Config error: …`) if either could send data outside the EU:

- **`region` must start with `eu-`.** This is where the request is sent.
- **The model ID must not start with a non-EU geography prefix.** Model IDs come in three kinds:
  - `eu.vendor.model…` — an EU inference profile: AWS may process the request in any of several European regions (the profile's page in the console lists them). **Use this one.**
  - `vendor.model…` (no prefix) — processed only in your `region`. Allowed, but many newer models can't be called this way (`on-demand throughput isn't supported` → use the `eu.` ID).
  - `global.…`, `us.…`, `apac.…`, `jp.…`, `au.…`, `ca.…`, `us-gov.…` — these profiles may route the request **outside the EU even though your `region` is in the EU**, so they are rejected.

Limits of this check:
- The prefix check is a **blocklist**. If AWS introduces a new geography prefix, it would not be rejected until it is added to `NON_EU_MODEL_PREFIXES` in `processor.py`. Use `eu.` IDs and you are on the safe side.
- AWS's `eu-` regions include **London (`eu-west-2`) and Zurich (`eu-central-2`)**, which are in Europe but not in the EU. If your compliance rule means EU member states strictly, don't use those regions, and check the destination regions listed on the `eu.` profile's page.

The API key itself stays on your Mac: it is read from `config.toml` and handed to the AWS SDK only for the running script.

### Bedrock Mantle endpoint (Claude only)

Since mid-2026 the Bedrock console's **API keys** page creates keys for the newer `bedrock-mantle` endpoint by default (the IAM user behind them is named `MantleApiKey-…`). The default setup above uses `bedrock-runtime` and needs a `BedrockAPIKey-…` key; a Mantle key is rejected there with `Authentication failed`. To use a Mantle key, add `endpoint = "mantle"`:

```toml
[bedrock]
api_key  = "your-mantle-api-key"
endpoint = "mantle"
region   = "eu-west-1"                    # Ireland, or "eu-north-1" (Stockholm)
model    = "anthropic.claude-sonnet-5"    # plain ID, no eu./global. prefix
# max_tokens = 16000                      # optional, default 16000 on Mantle
```

- **Claude only.** Mantle serves Claude through the Anthropic Messages API (`https://bedrock-mantle.<region>.api.aws/anthropic`). The script uses the `anthropic` SDK that `requirements.txt` already installs — no extra package.
- **EU rule on Mantle:** only regions in which Claude runs *in-region only* are allowed (`MANTLE_EU_IN_REGION` in `processor.py`, currently Ireland and Stockholm). In other EU regions (e.g. Frankfurt) Mantle can only route Claude through geographic or global routing, which isn't documented precisely enough to guarantee EU-only processing. This is an allowlist: a region AWS adds later stays blocked until it is added.
- **Model IDs** are plain, e.g. `anthropic.claude-sonnet-5`, `anthropic.claude-opus-5`. Not every model is served in every region: in `eu-west-1`, `anthropic.claude-sonnet-5` works, `anthropic.claude-sonnet-5-5` answered `404 … does not exist` (Dec 2026). Some models also have extra access criteria (check the model's page in the Bedrock console).
- The key goes only to AWS; `ANTHROPIC_API_KEY` from your environment is never used for Mantle.

---

## File Structure

```
Meeting Automation/
├── README.md                  ← this file
├── CLAUDE.md                  ← project guidance for Claude Code
├── docs/plans/                ← feature plans (see "Developing new features")
├── reference/                 ← unrelated reference scripts, not part of the pipeline
├── MacWhisper-Exports/        ← drop transcripts here (.json, .vtt, .srt, .txt) — not in git
└── meeting_processor/
    ├── config.toml            ← your keys, provider, models, Obsidian (not in git)
    ├── config.example.toml    ← template for config.toml (in git)
    ├── projects.toml          ← your projects (MOC wikilink + tags) and default tags (not in git)
    ├── projects.example.toml  ← template for projects.toml with made-up projects (in git)
    ├── project_context/       ← optional background files per project (not in git)
    ├── templates/             ← note templates (prompt + layout), one .md per note type
    │   ├── summary.md
    │   └── mom.md
    ├── prompts/
    │   └── identify_project.md ← prompt for the project identification call
    ├── pyproject.toml         ← packaging + `meeting-processor` entry point
    ├── src/meeting_processor/
    │   ├── processor.py       ← main code (config + content loading, pipeline, main())
    │   ├── transcripts.py     ← one reader per transcript format → `Speaker: text`
    │   └── __main__.py        ← enables `python -m meeting_processor`
    ├── samples/               ← synthetic example transcripts, one per format
    ├── automator/
    │   └── folder-action.sh   ← reference copy of the Automator Folder Action script
    ├── requirements.txt       ← Python dependencies
    ├── .venv/                 ← Python virtual environment
    └── logs/
        ├── automator.log
        ├── meeting_processor.log
        └── meeting_processor_processed.txt
```

---

## Developing new features

New features are planned in `docs/plans/` before they are implemented, using Claude Code (`/plan-feature`, then `/implement-step`). See [docs/plans/README.md](docs/plans/README.md) for the workflow.
