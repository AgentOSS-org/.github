# Contributing to AgentOSS

Thank you for contributing! All core `AgentOSS-org` repositories are **Apache-2.0** licensed, Rust-first, zero-telemetry open-source infrastructure.

## Quick Workflow

1. **Fork** the repository and create a focused branch from `main`.
2. **Verify locally before opening a PR:**
   ```bash
   cargo fmt --all -- --check
   cargo clippy --workspace --all-targets -- -D warnings
   cargo test --workspace
   ```
3. **Open a pull request** against `main` with a clear problem statement and test evidence.
4. **Sign the Harmony CLA once:** On your first PR to any `AgentOSS-org` repository, the `CLA Assistant` check will prompt you to comment:
   ```text
   I have read the CLA Document and I hereby sign the CLA
   ```
   You only ever sign once across the entire `AgentOSS-org` organization.

## Standards Every PR Must Pass

- **CLA Check (`CLA Assistant`):** Required for all human external contributors.
- **Formatting & Lints (`Format & Clippy`):** Clean `rustfmt` and zero `clippy -D warnings`.
- **Tests (`Test`):** Unit/integration tests pass; bug fixes include a regression test.
- **Supply Chain (`Supply Chain (cargo-deny)`):** Only Apache-2.0-compatible transitive dependencies; zero unpatched RustSec advisories.
- **Secrets (`Secrets Scan`):** Zero committed credentials, tokens, or private keys.
- **Scope Discipline:** Keep each project focused on its single core problem; discuss large architectural changes in an Issue first.

## Security Issues

Never report vulnerabilities in public issues. See [`SECURITY.md`](SECURITY.md).
