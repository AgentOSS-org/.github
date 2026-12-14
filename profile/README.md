# AgentOSS

Open-source infrastructure for AI agents and the humans operating them — self-hosted, Rust-native, zero telemetry, Apache-2.0 licensed.

**Catalog, architecture & docs:** [https://agentoss.org](https://agentoss.org)

## Repository Layout

- **`<project>`** — Core self-hosted server (`<name>d`), thin remote CLI (`<name>`), formal state models (`specs/`), and technical docs (`docs/`). Zero marketing code or telemetry.
- **`<project>-site`** — Public product website, AEO/SEO guides (`/llms.txt`), and release/enterprise interest capture, pinned to exact upstream releases via `upstream-pin.json`.
- **`agentoss-frontend`** — The umbrella catalog site at [https://agentoss.org](https://agentoss.org).

## Contributing & CLA

All core projects use **Apache-2.0** plus a single org-wide **Harmony CLA** ([`CLA.md`](../CLA.md)). Sign once on your first PR to any `AgentOSS-org` repository and you are cleared org-wide.
