# AgentOSS

Open-source infrastructure for AI agents and the humans operating them — self-hosted, Rust-native, zero telemetry, Apache-2.0 licensed.

**Catalog, architecture & docs:** [https://agentoss.org](https://agentoss.org)

## Repository Layout

- **`<project>`** — Core self-hosted server (`<name>d`), thin remote CLI (`<name>`), formal state models (`specs/`), and technical docs (`docs/`). Zero marketing code or telemetry.
- **`<project>-site`** — Public product website, AEO/SEO guides (`/llms.txt`), and release/enterprise interest capture, pinned to exact upstream releases via `upstream-pin.json`.
- **`agentoss-frontend`** — The umbrella catalog site at [https://agentoss.org](https://agentoss.org).

## Contributing

Bug reports and ideas are welcome in each project's issues. We are not taking pull requests from outside yet, and there is no [contributor agreement](../CLA.md) to sign today. See [CONTRIBUTING.md](../CONTRIBUTING.md).
