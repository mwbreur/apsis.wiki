# Security Model

- The bot can comment, label, set statuses and (with a push token) push fix commits. It never approves, merges or closes PRs.
- **PR code runs only in the analysis job** (read-only token, no secrets; token also removed from the step environment).
- **The privileged job never executes PR code.** It applies patches with `git apply` (hooks/fsmonitor off, global and system git config ignored), keeping only hunks on lines the PR adds, recomputed from the GitHub API.
- **Lint results are self-reported by the PR** and are a convenience; the repo's real CI is the authority. Forged results can only affect findings for the PR's current commit.
- **Tool choice comes from the base branch** (which linters, enforcement, pinned versions). uv never reads PR config.
- Analysis artifacts are untrusted and validated against the current PR head.
- LLM findings are advisory unless a repo opts into stricter policy.
- A PR must never supply the trusted policy used to evaluate itself.
- The Console is read-only and never holds a GitHub App private key.
- Engine output is bounded (200 KB) and child processes are terminated on timeout.

## Release integrity

Release builds are gated on matching Python, npm, Cargo and Tauri versions, and publish a SHA-256 manifest, SPDX SBOM and provenance attestation. Builds are labeled unsigned until platform signing is configured.
