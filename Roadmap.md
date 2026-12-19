# Roadmap

Tracked on the [project board](https://github.com/users/mwbreur/projects/1). Last updated 2026-12-19.

## Done (merged)

| Area | PRs |
| --- | --- |
| CI: Linux/Windows Python matrix, Rust tests, CodeQL, dependency audit | #9 |
| Release integrity: version gate, SBOM, provenance; macOS/Linux builds | #10, #26, #28, #29 |
| Central policy: deterministic local resolver | #11 |
| Audit history: local JSONL log, JSON/CSV export | #12 |
| GitHub App device-flow auth, least-privilege connection management | #13, #31 |
| Engine output bounds and child cleanup | #25 |
| Console: stale-response fix, responsive and accessible layout | #27, #30 |

## Open

| Issue | Topic |
| --- | --- |
| [#15](https://github.com/mwbreur/apsis/issues/15) | Redesign Console as a cohesive enterprise workspace |
| [#18](https://github.com/mwbreur/apsis/issues/18) | Repository/PR discovery controls, pagination, saved views |
| [#19](https://github.com/mwbreur/apsis/issues/19) | Complete GitHub App auth and least-privilege connection management |
| [#20](https://github.com/mwbreur/apsis/issues/20) | Auditable review history and exportable evidence |
| [#21](https://github.com/mwbreur/apsis/issues/21) | Organization policy profiles and policy-drift reporting |

## Not yet complete

- **Central policy:** trusted remote profile source, immutable revision pinning, approval workflow, Console drift UI.
- **Audit history:** central multi-user store, retention, tamper-evident storage, Console search.
- **Releases:** platform signing and notarization (builds are labeled unsigned); register the GitHub App and verify read-only permissions.
- **Access control:** role-based administration needs a trusted service; not simulated by UI flags.

## Product boundaries

Privileged workflows never execute untrusted PR code; Apsis never approves, merges or closes PRs; the standalone per-repository workflow stays viable without a hosted control plane.
