# Feature: Bedrock Mantle endpoint (Claude via the Anthropic Messages API)

Status: done

Planned against: commit `af6d69e`
Depends on: 09-bedrock-provider

## Resume here
1. Start a fresh Claude Code session and run `/implement-step 10-bedrock-mantle`. It implements the first unchecked step below and stops.
2. Test that step as described in "How to test", then `git commit`.
3. Repeat until all steps are ticked; the last step sets Status to `done`.

Before step 1: if the code has changed since the planning commit (`git diff af6d69e -- meeting_processor/src`), check that "Approach" still matches the code. If it doesn't, update this plan before implementing.

## Goal
Since the redesigned Bedrock console (June 2026), the console's API-key flow creates **Mantle** keys (`MantleApiKey-…` IAM users with `bedrock-mantle:` permissions). Those keys are rejected by `bedrock-runtime`, which plan 09 uses. Afterwards `[bedrock] endpoint = "mantle"` lets the script call Claude through the `bedrock-mantle` endpoint with such a key — still EU-only, still configured in `config.toml`, no new dependency.

## Out of scope
- Non-Claude models on Mantle (OpenAI-compatible APIs). Mantle's `/anthropic/v1/messages` serves Claude only.
- Authentication other than a Bedrock API key (SigV4, SSO, assume-role) — as in plan 09.
- Cross-region / geographic profiles on Mantle. AWS's endpoint table lists cross-region inference as not supported on `bedrock-mantle`, and Anthropic's docs mark only some EU regions "in-region only"; where a plain model ID ends up in the other EU regions is not documented clearly enough for an EU-only rule.
- Changing the `runtime` path (default stays `runtime`, existing configs keep working unchanged).

## Approach
- `config.toml` → `[bedrock] endpoint = "runtime" | "mantle"` (optional, default `runtime`).
- `_validate_bedrock()` returns `(region, max_tokens, endpoint)`; new `Config.bedrock_endpoint`.
  - `endpoint` must be in `BEDROCK_ENDPOINTS`.
  - For `mantle`: `region` must be in the **allowlist** `MANTLE_EU_IN_REGION` = `eu-west-1` (Ireland), `eu-north-1` (Stockholm) — the EU regions that serve Claude "in-region only" per Anthropic's region table. Model ID's first dot-segment must be `anthropic` (plain ID, no `eu.`/`global.` prefix).
  - `max_tokens` default: `MANTLE_DEFAULT_MAX_TOKENS` (16000, like `CLAUDE_MAX_TOKENS`, because thinking counts toward it) for `mantle`, unchanged 4096 for `runtime`.
- `call_ai()`: new branch for `bedrock` + `mantle` using the already installed `anthropic` SDK: `anthropic.Anthropic(api_key=<Bedrock API key>, base_url="https://bedrock-mantle.<region>.api.aws/anthropic", timeout=300)`. The key is passed explicitly, so `ANTHROPIC_API_KEY` from the environment is never used or sent to AWS.
- The Claude-API branch and the Mantle branch share a new helper `_claude_messages()` (same text-block join, truncation warning and empty-text error as before — no behaviour change for `provider = "claude"`).
- No change to the LLM output contract, templates or regexes. `{AI_NAME}` stays `Bedrock (<model>)`.

## Steps
- [x] 1. Config: `endpoint` key, Mantle EU allowlist, model-prefix check, endpoint-specific `max_tokens` default, `Config.bedrock_endpoint`.
- [x] 2. `call_ai()`: Mantle branch via `anthropic.Anthropic(base_url=…)`; extract `_claude_messages()` and use it for the Claude branch too.
- [x] 3. Docs: `config.example.toml` (commented `endpoint` line), README (Bedrock section: which key type goes with which endpoint, Mantle setup, troubleshooting rows), `CLAUDE.md` (validation + `call_ai`), plan index.
- [x] 4. Live test with a Mantle key in `eu-west-1` (see "How to test"), then set Status to `done`. Result (2026-12-20): `anthropic.claude-sonnet-5` → full `summary` note; `anthropic.claude-sonnet-5-5` → `404 not_found_error … does not exist` in `eu-west-1`.

## Acceptance criteria
- Without `endpoint`, behaviour is exactly as before (plan 09).
- `endpoint = "mantle"` with `region = "eu-central-1"` (or any region outside the allowlist), with an `eu.`/`global.` model ID, or with `endpoint = "foo"` → one-line `Config error: …`, exit 1, no AI call.
- `endpoint = "mantle"`, `region = "eu-west-1"`, `model = "anthropic.claude-sonnet-5"`, valid Mantle key → note in Obsidian, footer `Bedrock (anthropic.claude-sonnet-5)`.
- Invalid key → `AuthenticationError 401` in the log, file not marked as processed.

## How to test
- Config errors: try each invalid value from the acceptance criteria → `Config error: …`.
- Live: `meeting-processor "samples/2026-03-10 Release Planning.json"` with the Mantle config above → note appears, log shows `Sending to bedrock (anthropic.claude-…)`.

## Open questions
- Whether Anthropic's "in-region only" list for Mantle grows (e.g. Frankfurt). Then extend `MANTLE_EU_IN_REGION`.
- Model availability on Mantle differs per model and region: in `eu-west-1` Sonnet 5 works, Sonnet 5.5 returned `does not exist` (Dec 2026). Re-check when newer models reach the in-region EU endpoints.
