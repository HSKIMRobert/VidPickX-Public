# Security — VidPickX 3.0.0

[한국어](SECURITY_KO.md) · [Privacy](PRIVACY.md) · [Setup](SETUP.md)

This release is not a security certification or guarantee of complete security.

## Browser-only

New installations use site-specific grants by default; all-site HTTP/HTTPS access is optional. Review and revoke permissions when no longer needed. URL, request and file-destination checks reduce risk; they do not guarantee complete protection from network or filesystem races.

Browser-only includes no Native Host, Native runtime or runtime executables.

## Full Edition (planned)

Full Edition will be released separately after runtime provenance, security, licensing and redistribution requirements are addressed. Native networking is separate. Native Messaging uses the browser's standard allowed-origin policy and installed-manifest origin checks; a local process running as the same user is not independently authenticated by this boundary. Runtime and file protection must be maintained; use only the official supported installation configuration. Full Edition is not yet available for public installation.

## Reporting issues

For general bugs and feature requests, use the official repository's Issues when available. For suspected vulnerabilities, use the repository's Private Vulnerability Reporting channel once enabled; do not disclose vulnerability details publicly. Do not put private media URLs, access tokens, identifying logs or personal files in public issues. No maintenance SLA or vulnerability-free guarantee is promised.
