# Apsis

Apsis is a policy-aware pre-review system for GitHub pull requests. It combines deterministic checks, the repository's own linters and optional LLM-assisted review, and surfaces problems before a human maintainer spends time on the PR. It never approves, merges or closes pull requests.

Components: a Python review engine (`prbot`), a reusable GitHub Action, and a read-only Tauri 2 + SvelteKit desktop console (`gui`).

## Pages

- [Getting Started](Getting-Started): run Apsis locally, read-only
- [Installation](Installation): install on a repository
- [Configuration](Configuration): `.github/prereview.yml`, LLM providers, review identity
- [Commands](Commands): `/bot` PR comment commands and commit statuses
- [Security Model](Security-Model): workflow separation and trust boundaries
- [Apsis Console](Apsis-Console): the desktop app, sign-in and releases
- [Roadmap](Roadmap): status and open work
- [Release History](Release-History)

Source docs: [README](https://github.com/mwbreur/apsis#readme), [CHANGELOG](https://github.com/mwbreur/apsis/blob/master/CHANGELOG.md), [Project board](https://github.com/users/mwbreur/projects/1).
