# Getting Started

Requires Python 3.10+.

```bash
git clone https://github.com/mwbreur/apsis.git
cd apsis
python3 -m venv .venv && source .venv/bin/activate
python -m pip install -e .
export GITHUB_TOKEN=...   # any token that can read the repo
```

Print the comment the bot would post, without writing anything:

```bash
apsis --dry-run review OWNER/REPO 123
apsis --dry-run --use-git-credentials review OWNER/REPO 123   # reuse Git HTTPS credentials
apsis --dry-run review OWNER/REPO 123 --fresh-model           # bypass cached model review
```

Scan a backlog and write a report:

```bash
apsis --dry-run sweep OWNER/REPO --limit 50 --report backlog.md
```

Other commands:

```bash
apsis llm-check            # test the configured LLM endpoint (read-only)
apsis credential-status    # credential kind, scopes, reachable repositories
apsis --dry-run --workspace /tmp/repo review OWNER/REPO 123   # also run linters/fixers
```

## What a review does

1. **Tier 0 checks (no model):** failing CI, merge conflicts, branch behind base, PR size, code without tests, empty description / no linked issue, leaked secrets, conflict markers, junk/binary files, overlap with other open PRs.
2. **The repo's own linters**, auto-detected: ruff, ruff-format, black, gofmt, rustfmt, prettier, eslint. A tool runs only if the repo's CI, hooks, justfile, Makefile or package scripts enforce it; pinned versions are respected; only lines added by the PR are reported.
3. **Optional LLM review** (advisory unless the repo opts into stricter policy).
