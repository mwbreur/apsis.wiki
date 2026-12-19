# Release History

Full notes: [CHANGELOG](https://github.com/mwbreur/apsis/blob/master/CHANGELOG.md).

## 0.0.8
- GitHub App device-flow sign-in, `apsis credential-status`, credential details in Settings (#13).
- macOS DragNDrop build in its own workflow (#14); macOS and Linux platform support with SBOM and provenance.
- Responsive, accessible Console (#16).
- Fixed: bounded engine output and guaranteed child termination (#24); stale responses overwriting selection (#17).

## 0.0.7
- Token persists in Windows Credential Manager (keyring Windows feature was missing).
- Settings -> GitHub access to save/replace/remove the token; rejected token vs GitHub outage distinguished.
- Retry on GitHub 5xx; REST fallback when GraphQL detail query fails.

Earlier releases (0.0.3-0.0.6) are listed on the [releases page](https://github.com/mwbreur/apsis/releases).
