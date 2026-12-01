# Feature: AWS Bedrock as AI provider (EU-only)

Status: done

Planned against: commit `02a3236`
Depends on: none. Interacts with `06-ai-call-resilience` (either order works — see below) and `08-project-context` (done; the classifier call goes through `call_ai()` and therefore through Bedrock automatically).

**If `06-ai-call-resilience` is implemented before this plan:** reuse `AI_TIMEOUT_SECONDS` / `AI_MAX_ATTEMPTS` in the Bedrock branch (`read_timeout=AI_TIMEOUT_SECONDS`, `retries={"max_attempts": AI_MAX_ATTEMPTS, "mode": "standard"}` — botocore's `max_attempts` counts the first call, like Gemini) and drop the "update plan 06" part of step 3. **If this plan is implemented first:** step 3 adds a Bedrock row to plan 06's table.

## Resume here
1. Start a fresh Claude Code session and run `/implement-step 09-bedrock-provider`. It implements the first unchecked step below and stops.
2. Test that step as described in "How to test", then `git commit`.
3. Repeat until all steps are ticked; the last step sets Status to `done`.

Before step 1: if the code has changed since the planning commit (`git diff 02a3236 -- meeting_processor/src`), check that "Approach" still matches the code. If it doesn't, update this plan before implementing.

## Goal
User story: *As user, I want to run the meeting processor against AWS Bedrock in an EU region, so that meeting transcripts (client data) are processed only inside the EU, as required for compliance — while staying free to pick any model Bedrock offers.*

Afterwards: `[ai] provider = "bedrock"` works like the other providers. The model is chosen by its Bedrock model ID in `config.toml` (Claude, Mistral, Nova, Llama, …). A config that could route requests outside the EU is rejected at startup.

## Out of scope
- Authentication other than a Bedrock API key (no IAM access keys, `~/.aws` profiles, SSO, assume-role). The user has a private AWS account and logs in as root; the Bedrock console's API-key flow creates a dedicated IAM user with `AmazonBedrockLimitedAccess` behind the scenes, so no IAM knowledge and **no root access keys** are needed.
- Retries for Bedrock — part of `06-ai-call-resilience` (see above). This plan only sets timeouts.
- Streaming responses.
- Model-specific request options (`additionalModelRequestFields`, reasoning/thinking budgets, temperature).
- Checking at startup whether the model is enabled in the account / available in the region — the first call fails with a clear AWS error instead.
- Application inference profile ARNs as `model` (only plain model IDs and `eu.` system inference profile IDs).
- Automatic warning before the API key expires.

## Approach
Verified with Context7 (AWS Bedrock user guide) during planning — re-check when implementing, the SDK changes often:
- A Bedrock API key is used by `boto3` via the `AWS_BEARER_TOKEN_BEDROCK` environment variable (bearer token auth). AWS's own example sets `os.environ['AWS_BEARER_TOKEN_BEDROCK']` in code before creating the client. Requires a recent `boto3` (bearer-token support arrived mid-2025) — determine the exact minimum version when implementing.
- The **Converse API** (`client.converse(...)`) is model-agnostic: same request/response shape for all Bedrock models.
- Inference profile IDs carry a geography prefix (`eu.`, `us.`, `apac.`, `global.`, …). `global.` and non-EU prefixes may process requests outside the EU even if the client region is in the EU. IDs without a prefix (`vendor.model…`) run in the client's region only.

**`config.example.toml`** — new section, `bedrock` added to the provider comment:
```toml
[bedrock]
api_key = "YOUR_BEDROCK_API_KEY"   # Bedrock console → API keys → long-term key (note its expiry date)
region  = "eu-central-1"           # Frankfurt; must be an EU region (eu-…)
model   = "YOUR_BEDROCK_MODEL_ID"  # e.g. an eu. inference profile ID from Bedrock → Cross-region inference
# max_tokens = 4096                # optional, default 4096; lower it if a model rejects the value
```

**`processor.py`:**
- `PROVIDERS` gets `"bedrock"`.
- `Config` gets `aws_region: str | None = None` and `max_tokens: int | None = None` (only set for Bedrock; other providers unchanged).
- `load_config()` for `provider == "bedrock"` (existing `api_key` / `model` placeholder checks apply as for the others), each failure a one-line `ConfigError`:
  - `region` is set and starts with `eu-` (case-insensitive check, stored stripped/lowercased); default in the template is `eu-central-1`.
  - The model ID's first dot-separated segment is not in `NON_EU_MODEL_PREFIXES = ("global", "us", "us-gov", "apac", "jp", "au", "ca")` (case-insensitive). Error text names the prefix and says to use the `eu.` profile ID instead. Hard error by decision — compliance requirement, not a warning. Comment in code: this is a blocklist; a future AWS geography prefix would pass unnoticed.
  - `max_tokens` (optional) is a positive integer; default `BEDROCK_DEFAULT_MAX_TOKENS = 4096` (same as the Claude branch).
- `call_ai()` — new `elif config.provider == "bedrock":` branch, SDK imported lazily like the others:
  - `os.environ["AWS_BEARER_TOKEN_BEDROCK"] = config.api_key` (process-local; the Automator Folder Action doesn't see shell env vars, so the key must come from `config.toml`). If the installed boto3 offers a client parameter for the bearer token, prefer that.
  - `boto3.client("bedrock-runtime", region_name=config.aws_region, config=botocore.config.Config(connect_timeout=10, read_timeout=BEDROCK_READ_TIMEOUT_SECONDS))` with `BEDROCK_READ_TIMEOUT_SECONDS = 300`. **Needed now, not only with plan 06:** botocore's default read timeout is 60 s, which long transcripts with the `mom` template can exceed — that would abort and retry (botocore's default legacy retries) a call that is still running, costing money and still failing.
  - `client.converse(modelId=config.model, system=[{"text": system_prompt}], messages=[{"role": "user", "content": [{"text": user_message}]}], inferenceConfig={"maxTokens": config.max_tokens})`.
  - Result: join the `text` of all content blocks in `response["output"]["message"]["content"]` that have a `text` key (skip e.g. `reasoningContent` blocks), `.strip()`. Empty result → `RuntimeError` with model ID and `stopReason`.
  - `response["stopReason"] == "max_tokens"` → `log.warning` that the output was truncated and `max_tokens` should be raised.
- `build_messages()`: `provider_label` gets `"bedrock": "Bedrock"` → `{AI_NAME}` = `Bedrock (<model ID>)`.
- Log lines "Identifying project via …" / "Sending to …" need no change (they print provider + model). Optionally append the region for Bedrock.

**`requirements.txt`:** `boto3>=<min version with bearer-token support>   # AWS Bedrock` under "AI Providers (install only what you use)". Dependency approved by the user during planning.

LLM output contract: unchanged (no template, frontmatter, `TEMPLATE_MARKERS` or regex changes).

## Manual AWS setup (user, before testing step 2)
Goes into the README in step 3; listed here so step 2 can be tested.
1. AWS console, region selector top right → **Europe (Frankfurt)**.
2. **Bedrock → Model catalog**: pick a model. For Anthropic models, AWS may ask for a one-time use-case form; a payment method on the account is required for marketplace models.
3. **Bedrock → API keys → long-term API key**: create it, choose an expiry, copy it into `[bedrock] api_key`. Put the expiry date in your calendar — after it, every call fails with an access-denied error.
4. **Bedrock → Cross-region inference** (or the model's catalog page): copy the `eu.…` inference profile ID into `[bedrock] model`. For a second test model, pick a non-Anthropic one (e.g. Amazon Nova or Mistral) available in Frankfurt.

## Steps
- [x] 1. Config: `bedrock` in `PROVIDERS`, new `Config` fields, constants (`NON_EU_MODEL_PREFIXES`, `BEDROCK_DEFAULT_MAX_TOKENS`, `BEDROCK_READ_TIMEOUT_SECONDS`), validation in `load_config()`, `[bedrock]` section in `config.example.toml`, `boto3` in `requirements.txt`, `"bedrock"` in `provider_label`.
- [x] 2. `call_ai()` Bedrock branch: bearer token from config, client with timeouts, Converse call, text-block join, empty-result error, truncation warning.
- [x] 3. Docs: `README.md` (repo root) — Bedrock setup for AWS beginners (the manual setup above, "never create root access keys", key expiry, the EU rule incl. why `global.` is rejected and that the prefix check is a blocklist), troubleshooting (access denied → key expired/wrong; model not found / access → enable model or wrong region; truncation warning → `max_tokens`). `CLAUDE.md` — provider list, `call_ai` (Bedrock via `boto3` Converse, bearer token from config, timeouts), config validation. Plan 06: add a Bedrock row to its table (or skip if 06 was done first, see top). Set Status to `done` and update the plan index.

## Acceptance criteria
- Given `provider = "bedrock"`, region `eu-central-1` and an `eu.` Claude model ID, a sample transcript produces an Obsidian note with title, `MOC:`, tags and template tag exactly as with Gemini; if some project has context, the log shows the classifier call and the note call both via `bedrock`.
- Given the same config with a non-Anthropic model ID available in Frankfurt, a note is produced without any code change.
- Given `region = "us-east-1"`, or a model ID starting with `global.` / `us.`, or the `YOUR_…` placeholder key, startup fails with a one-line `Config error: …` naming the problem, exit 1, no AI call.
- Given `max_tokens = 0` or `"abc"`, startup fails with a config error.
- Given an invalid or expired API key, processing fails with AWS's access-denied error in the log, and the file is **not** added to `meeting_processor_processed.txt`.
- Given a very low `max_tokens` (e.g. 50), the log shows the truncation warning.
- Switching back to `provider = "gemini"` works unchanged; `boto3` is not imported.

## How to test
Work in `meeting_processor/` with the venv active; `pip install -r requirements.txt` after step 1. Use a synthetic sample, e.g. `meeting-processor "samples/Roadmap Review_2026-04-02.vtt"`; remove its line from `logs/meeting_processor_processed.txt` before each re-run.

- **Step 1:** set `provider = "bedrock"` and try each invalid value from the acceptance criteria (US region, `global.` / `us.` model, placeholder key, bad `max_tokens`) → config error each time. With a valid config the run gets past config loading and fails in `call_ai` with `Unknown AI provider` (expected until step 2). Then `provider = "gemini"` → normal run.
- **Step 2:** (needs the manual AWS setup) normal run with the `eu.` Claude model → note in Obsidian, `{AI_NAME}` shows `Bedrock (…)`. Repeat with the non-Anthropic model. Temporarily `max_tokens = 50` → truncation warning. Temporarily break the key → access-denied error, file not marked. Restore.
- **Step 3:** read the README section and the CLAUDE.md change; follow the README setup text once against the real console to check the menu names.

## Open questions
- ~~Exact minimum `boto3` version~~ — resolved in step 1: bearer-token support from env var arrived in botocore 1.39.0; 1.39.12 fixed it to apply only to Bedrock services that support bearer auth. boto3 shares version numbers with botocore → `boto3>=1.39.12`.
- ~~Token as client parameter~~ — resolved in step 2: no. botocore reads the key only via `ScopedEnvTokenProvider` from `AWS_BEARER_TOKEN_<SIGNING_NAME>`; `boto3.client()` has no token argument. So `os.environ` it is (verified: requests to `bedrock-runtime.eu-central-1` carry `Authorization: Bearer …`).
- Exact console menu names (AWS renames them occasionally) — verified by the user during the step-3 test.
