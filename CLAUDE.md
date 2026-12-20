# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A small macOS automation: meeting transcript (MacWhisper `.json`, Teams/Zoom `.vtt`, `.srt`, `.txt`) → LLM (Gemini / Claude / OpenAI / AWS Bedrock) → structured Markdown note written into an Obsidian vault via the Obsidian Local REST API plugin. Triggered by an Automator Folder Action watching `MacWhisper-Exports/` (sibling of `meeting_processor/`). Full setup and troubleshooting live in [README.md](README.md) at the repo root.

`reference/Pauls Whisper Script.py` is an unrelated reference script (reads `.whisper` ZIP files, calls the Anthropic API via raw `urllib`, creates a Bear note). It is not part of the pipeline.

## Workflow: plan first, then implement

Feature work is split into two separate sessions. The plan file is the contract between them — not the chat history.

- **Plans live in `docs/plans/`**, one file per feature, named `NN-<feature>.md` (e.g. `01-speaker-mapping.md`), created from [docs/plans/_template.md](docs/plans/_template.md).
- **Planning sessions** (Plan Mode, or `/plan-feature`): read and analyze code, ask questions, challenge the approach. Do not modify code — the only files you may write are in `docs/plans/`.
- **Implementation sessions** (fresh context, or `/implement-step`): read the plan file first. Implement **one step at a time**, then tick its checkbox in the plan and stop so the user can test and commit. Do not continue to the next step unprompted.
- **When reality differs from the plan** (a step is wrong, scope grows, an open question blocks): stop and propose a plan update instead of improvising in the code. Continue only after the plan file is updated.
- Respect the plan's "Out of scope" section.
- Ask before adding new dependencies to `requirements.txt`.

## Commands

There is no build, lint, or test suite.

```zsh
cd meeting_processor
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pip install -e .          # src layout: installs the `meeting-processor` command

# Process a specific transcript (Mode A — what Automator does)
meeting-processor "../MacWhisper-Exports/<export>.json"
meeting-processor "samples/Roadmap Review_2026-04-02.vtt"   # synthetic samples, one per format

# Scan WATCH_FOLDER for unprocessed supported files (Mode B — launchd style)
meeting-processor         # equivalent: python -m meeting_processor
```

Running it calls a real LLM API and writes to the live Obsidian vault (Obsidian must be running). Already-processed paths are recorded in `logs/meeting_processor_processed.txt` and skipped — remove the line to re-run a file. Logs go to `logs/meeting_processor.log` and stdout.

## Architecture (meeting_processor/src/meeting_processor/processor.py)

Secrets and machine-specific settings (AI provider, API key + model per provider, Obsidian host/key/folder) live in `meeting_processor/config.toml` (git-ignored; template `config.example.toml`). `load_config()` reads it with stdlib `tomllib` (hence Python ≥ 3.11), validates it, and returns a frozen `Config` dataclass for the selected provider (`PROVIDERS`); `main()` calls it once and passes `config` down through `process_meeting` → `build_messages` / `call_ai` / `write_to_obsidian`. Invalid config raises `ConfigError` → one-line log + exit 1, before any file is processed. Bedrock is EU-only by compliance requirement; `_validate_bedrock` enforces it at startup (hard errors, not warnings): `region` must start with `eu-` (stored lowercased → `Config.aws_region`), the model ID's first dot-segment must not be in `NON_EU_MODEL_PREFIXES` (`global`, `us`, `apac`, … — a blocklist; a new AWS geography prefix would pass unnoticed), optional `max_tokens` is a positive int (default `BEDROCK_DEFAULT_MAX_TOKENS`, or `MANTLE_DEFAULT_MAX_TOKENS` for Mantle → `Config.max_tokens`); optional `endpoint` is `runtime` (default) or `mantle` (`BEDROCK_ENDPOINTS` → `Config.bedrock_endpoint`). For `mantle` (plan 10) `region` must be in the allowlist `MANTLE_EU_IN_REGION` (EU regions that serve Claude in-region only) and the model ID must start with `anthropic.` (plain ID, no geo prefix). `aws_region` / `max_tokens` / `bedrock_endpoint` stay `None` for other providers. No env vars or `.env` for configuration (Automator doesn't see `~/.zshrc`) — the only env var, `AWS_BEARER_TOKEN_BEDROCK`, is set process-locally by `call_ai` from `config.toml`. Content lives in files, not in code: `meeting_processor/projects.toml` (`default_tags` + `[projects.<Name>]` tables with `wikilink`/`tags` and optional `context` / `description`; git-ignored because it holds real client names — template `projects.example.toml` with made-up projects (with descriptions), `context` documented there only in a comment; never put real client names in tracked files), `meeting_processor/project_context/*.md` (git-ignored; background files named in a project's `context` list), `meeting_processor/templates/*.md` (tracked) (one complete prompt per note type; name = file stem) and `meeting_processor/prompts/identify_project.md` (tracked; the classifier prompt — kept out of `templates/`, which would validate it as a note template). `load_content(config)` reads and validates all of them into a frozen `Content` dataclass (`projects`, `default_tags`, `templates`, `project_context` = project name → combined context text, only for projects with a non-empty `context`; `identify_prompt`; property `classifier_enabled` = any project has context or a `description`) and is called in `main()` right after `load_config()` — same `ConfigError` handling. Validation: template names match `^[a-z0-9][a-z0-9_-]*$` (they become tags and filename suffixes); every template contains the contract markers in `TEMPLATE_MARKERS` (`{TITLE}`, `{PROJECT_NAMES}`, `project:`, `extra_tags:`); `[template] active` exists; projects have a `wikilink` and a `tags` list; `context` (if present) is a list of strings, each naming an existing, non-empty, UTF-8 `.md` file inside `project_context/` (`_load_project_context`; multiple files are joined in order under `[File: <name>]` lines; `[]` = no context); `description` (if present) is a non-empty string; `identify_project.md` contains `{PROJECT_LIST}`; `Unknown` is reserved (`RESERVED_PROJECT`, appended to `{PROJECT_NAMES}` / `{PROJECT_LIST}` by code). `content` is passed down through `process_meeting` → `identify_project` / `build_messages` / `resolve_project_and_tags`. Paths are anchored to `PROJECT_DIR` (the `meeting_processor/` folder, two levels above `processor.py`), which is why an editable install (`pip install -e .`) is required. Logging is configured in `setup_logging()`, called from `main()`, not at import time. Entry points: the `meeting-processor` console script (`pyproject.toml`) and `__main__.py`.

Pipeline in `process_meeting()`:

1. **Template selection** (`select_template`) — a suffix right before the extension that names an existing template wins (`Call.mom.vtt` → `templates/mom.md`, case-insensitive); otherwise `[template] active` from `config.toml`. Unknown suffixes fall back to the default (`Review v1.2.vtt`). Shipped templates: `summary` (concise personal note) and `mom` (formal, exhaustive, attributed Minutes of Meeting). The template name is added as a fixed tag to every note. New note types = new `.md` file, no code change.
2. **`parse_transcript`** (in `transcripts.py`) — dispatches on the file extension via the `READERS` registry (`SUPPORTED_EXTENSIONS` is derived from it; Mode A skips other files with a log line, Mode B ignores them). Every reader returns `{date_display, date_prefix, transcript}` with a plain `Speaker: text` transcript, so everything downstream is format-agnostic.
   - `.json` — `parse_macwhisper_json`: a wrapped dict with `segments` + date metadata, or a bare array of segments.
   - `.vtt` / `.srt` — shared cue helpers: drop headers/`NOTE` blocks, cue IDs and timestamp lines; speaker from `<v Name>` (Teams) or a leading `Name: ` (Zoom/SRT), else `Unknown`; strip tags; merge consecutive same-speaker cues. File order is kept on purpose (Teams emits overlapping cues out of order — sorting by timestamp would split statements).
   - `.txt` — passed through unchanged.
   - Text files are decoded `utf-8-sig`, falling back to `cp1252`.
   - Date fallback chain (`resolve_date`): metadata (JSON only) → first valid `YYYY-MM-DD` in the filename → file mtime with a warning.

   To add a format, write a reader returning that dict and register it in `READERS`. Real transcripts for local testing go in `examples/` (git-ignored, never commit); `meeting_processor/samples/` holds synthetic ones.
3. **Project identification** (`identify_project`) — runs **only if `content.classifier_enabled`** (some project has context or a `description`); otherwise `project = None` and there is a single AI call as before. A separate `call_ai` with `identify_prompt` (`{PROJECT_LIST}` replaced by `_project_list`: one line per project, `- Name: description` with whitespace collapsed or `- Name` without one, ending with `- Unknown: none of the above`) and the same date + transcript user message (`_user_message`, no context). The prompt tells the model to pick a project on clear indications from its description even if the client name is never spoken, `Unknown` only if nothing fits. The raw response is logged at INFO before parsing (`Classifier raw answer: '…'`, `!r`, truncated to 200 chars). The first non-empty answer line, stripped of whitespace and the characters ``"'`*.``, is matched via `_lookup_project`; unmatched → warning + `RESERVED_PROJECT`. Logs `Project identified: X (context: files, N chars)` / `(no context)`. Must stay inside `process_meeting()` so a dry run never triggers it.
4. **`build_messages`** — injects `{DATE}`, `{AI_NAME}` (provider + configured model), `{PROJECT_NAMES}` (`_project_names`) into the selected template via `str.replace` (not `.format`, so braces in prompts are safe). If the identified `project` has context, `_user_message` puts it between date and transcript, preceded by `PROJECT_CONTEXT_HEADER` and wrapped in `--- begin/end project background ---`.
5. **`call_ai`** — dispatches on `config.provider`; SDKs are imported lazily so only the chosen one must be installed. Gemini uses the new `google-genai` SDK (`from google import genai`), not `google-generativeai`. Claude: newer models (e.g. Sonnet 5.5) think by default and thinking can't be disabled, so the response may start with `thinking` blocks — only `text` blocks are joined; `max_tokens=CLAUDE_MAX_TOKENS` (16000, thinking counts toward it; non-streaming, so don't go much higher); empty text → `RuntimeError`; `stop_reason == "max_tokens"` → truncation warning. Bedrock uses `boto3` (`>=1.39.12`) with the model-agnostic Converse API (`bedrock-runtime`, region from config): the Bedrock API key goes into `os.environ["AWS_BEARER_TOKEN_BEDROCK"]` (botocore reads it only from there — no client parameter); `read_timeout=BEDROCK_READ_TIMEOUT_SECONDS` (300 s; botocore's 60 s default is too short for long transcripts); only `text` content blocks are joined (reasoning blocks skipped); empty text → `RuntimeError` with model + `stopReason`; `stopReason == "max_tokens"` → truncation warning. botocore's default retries apply (standard mode, 3 attempts) until plan 06 sets them explicitly. With `endpoint = "mantle"`, Bedrock instead goes through the `anthropic` SDK against `https://bedrock-mantle.<region>.api.aws/anthropic` (Anthropic Messages API, Claude only), the Bedrock API key passed explicitly as `api_key` (never from the environment), `timeout=MANTLE_TIMEOUT_SECONDS`; the Claude branch and the Mantle branch share `_claude_messages()` (text-block join, truncation warning, empty-text `RuntimeError`).
6. **Post-processing contract with the LLM output** — the prompts instruct the model to:
   - leave `{TITLE}` literally in frontmatter; Python extracts the first `# H1` and injects it (`extract_title_from_h1`, `inject_title`). The H1 also becomes the note filename.
   - emit `project: "<projects.toml key>"` and an `extra_tags:` list; `resolve_project_and_tags` regex-rewrites these into `MOC: "[[wikilink]]"` (replacing the first `project:` line in place — `project:` never reaches the note) and a merged, deduplicated `tags:` block (project tags + `default_tags` + template-name tag + AI tags). The project lookup (`_lookup_project`) is case-insensitive and whitespace-trimmed (`_load_projects` therefore rejects names that differ only in case). `Unknown`/unmatched → `MOC: ""` and no project tags. When step 3 ran, its `project` is passed in and overrides the note call's `project:` answer (including `Unknown` → `MOC: ""`); a disagreement is only logged (`Note call answered project …`), so a note is never filed under one project but written with another's context. There is deliberately no vault existence check — `projects.toml` is the source of truth. The templates keep asking for `project:` (asking the AI for `MOC:` would invite invented note names).

   These regexes depend on the exact frontmatter shape in the templates — if you change field names or layout in any `templates/*.md`, update the corresponding regexes (and `TEMPLATE_MARKERS`), and vice versa. All templates must stay structurally in sync for these fields; `load_content` only checks that the markers are present, not the full layout.
7. **`write_to_obsidian`** — `PUT {config.obsidian_host}/vault/{config.obsidian_folder}/{filename}` with `verify=False` (localhost self-signed cert). Overwrites an existing note with the same title.

Prompts and generated notes follow the meeting's language (German or English).

## Documentation lookups

When you need library or API documentation (e.g. `google-genai`, `anthropic`, `openai`, `requests`, Obsidian Local REST API), use the Context7 MCP server to fetch current docs instead of relying on memory — these SDKs change frequently.
