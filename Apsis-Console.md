# Apsis Console

A read-only Tauri 2 + SvelteKit desktop app for browsing repositories and pull requests, running `apsis review --dry-run` and `apsis sweep --dry-run`, testing LLM endpoints and watching live engine progress. It never writes to GitHub.

## Sign-in

- **Personal token**, stored in the OS credential store (Windows Credential Manager). Settings -> GitHub access saves, replaces or removes it.
- **GitHub App device flow** (0.0.8): keyring-backed refresh tokens, cancellable login, fatal vs transient refresh failures. Each user supplies the App's Client ID; Device Flow must be enabled on the App. `apsis credential-status` and Settings show credential kind, scopes and repository access.

## UI

Responsive layout (breakpoints 1280/1024/960/800 px), visible focus outlines, Escape closes dialogs and the detail panel. Stale repository/PR responses cannot overwrite the current selection.

## Releases

Windows NSIS, macOS (DragNDrop, separate `macos.yml` workflow on tag push) and Linux builds, with SBOM and provenance. See [Release History](Release-History) and the [releases page](https://github.com/mwbreur/apsis/releases). See `gui/README.md` in the repo for run and auth notes.
