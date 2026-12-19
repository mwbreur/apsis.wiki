# Configuration

Settings live in `.github/prereview.yml`.

## LLM providers

```yaml
llm:
  provider: hermes            # or anthropic
  review_model: NousResearch/Hermes-4-70B
  small_model: NousResearch/Hermes-4-14B   # triage; falls back to review_model
```

- **Hermes / OpenAI-compatible** (vLLM, SGLang, Ollama, llama.cpp, hosted): set `APSIS_LLM_BASE_URL`, plus `APSIS_LLM_API_KEY` if required. Use the exact model IDs the server exposes (e.g. `hermes3:8b` for Ollama).
- **Anthropic:** `llm.provider: anthropic`, `pip install '.[anthropic]'`, `ANTHROPIC_API_KEY` (action input `anthropic-api-key`).
- Most checks run without a model.

## Review identity

Repository variable `APSIS_REVIEW_IDENTITY`:

- `bot`: GitHub Actions bot, or an optional GitHub App via `APSIS_APP_ID` / `APSIS_APP_PRIVATE_KEY`.
- `user`: the account owning `APSIS_USER_REVIEW_TOKEN` (fine-grained token limited to the reviewed repo).

Token permissions: read Actions and Contents; write Issues, Pull requests and Commit statuses; Checks read for App tokens. `APSIS_REVIEW_RUNNER` selects a dedicated runner (e.g. one serving Hermes locally).

## Fix modes

`comment`, `suggest` and `commit` control how fixes are applied. In `comment` mode nothing is committed, even by `/bot fix`. `autofix.llm_fix: true` runs LLM fixes automatically in commit mode (extra model call). `comments.tag_author: true` mentions the PR author.

## Checks

`checks.ci.required` lists the exact check names or status contexts to wait for (e.g. `[test]`). `execution` controls which tools run in analysis: `never`, or `same-repo` (default).
