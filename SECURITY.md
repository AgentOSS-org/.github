# Security Policy

We take security vulnerabilities across all `AgentOSS-org` open-source projects seriously.

## Reporting a Vulnerability

- **Preferred:** Use GitHub **Private Vulnerability Reporting** ("Report a vulnerability" under the **Security** tab of the affected repository).
- **Email fallback:** Send details to **`security@agentoss.org`** with the repository name, affected version/commit, reproduction steps, and impact assessment.

Please do **not** open public GitHub issues for undisclosed security vulnerabilities.

## Scope & Custody Guarantees

- Core self-hosted binaries (`<name>d` and `<name>`) carry **zero telemetry** and **zero phone-home**.
- Public marketing websites live in separate `<repo>-site` repositories and never ship inside core release binaries.
- Every tagged release publishes **SHA256SUMS** and **GitHub Artifact Attestations (SLSA Build Level 3)** verifiable via `gh attestation verify`.
- We acknowledge security reports within 72 hours and coordinate fixes and advisories responsibly.
