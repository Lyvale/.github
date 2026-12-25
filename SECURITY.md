# Security Policy

[简体中文](SECURITY.zh-CN.md)

## Reporting a Vulnerability

**Please do not disclose security vulnerabilities in public Issues or Pull Requests.**

Report vulnerabilities privately using either method:

1. **GitHub Private Vulnerability Reporting** *(preferred)*: open the affected repository's **Security** tab → **Report a vulnerability**.
2. **Email**: send a private report to [`security@lyvale.com`](mailto:security@lyvale.com).

Please include as much of the following as possible:

- Affected repository, product name, and version / commit hash;
- Operating system version and privilege level (standard user vs. administrator);
- Clear reproduction steps or a minimal sanitized proof-of-concept;
- Potential impact and any suggested mitigation.

## Scope Highlights

- Local IPC (Named Pipe) unauthorized access, token leakage, or parent-child isolation bypass;
- Plaintext credential leakage from DPAPI storage or incomplete log redaction;
- Path traversal, symlink escape, or unintended deletion of critical system directories;
- Crashes, out-of-bounds reads/writes, OOM, or command injection when handling untrusted input;
- Root certificate handling, proxy restoration, or privilege escalation issues;
- Any violation of the zero built-in WebView / least-privilege boundary.

For non-security UI or functional bugs, please use the standard Issue templates.

## Supported Versions

Prior to `1.0`, security fixes are provided only for the latest released version of each repository.
