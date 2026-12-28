# Security policy

Cosmic Canvas processes HTML documents locally in a browser or VS Code editor. Author scripts are disabled by default in the editor preview; trusted-script mode is opt-in. Do not use it with untrusted documents.

## Reporting a vulnerability

Please do not post exploitable details, private HTML documents, credentials or personal data in public issues. Use private vulnerability reporting via the repository's **Security** tab if available. Otherwise, open a minimal issue requesting a private reporting channel without disclosing the vulnerability.

Include a minimal synthetic reproduction, affected version, platform, expected versus actual behavior and the likely impact when reporting privately.

See the [threat model](docs/threat-model.md) for the preview sandbox and communication boundaries. No response SLA or support guarantee is implied; reports are handled as maintainer availability permits.
