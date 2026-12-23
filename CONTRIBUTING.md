# Contributing

Thanks for your interest in Protected Print! The project is at an early research and prototyping stage. Clear discussion and small, reviewable contributions are especially valuable.

## Before starting

1. Read [README.md](README.md), [ROADMAP.md](ROADMAP.md), and the relevant documents in `docs/`.
2. Search existing issues and discussions.
3. For substantial changes, open an issue first to discuss the problem and proposed approach.
4. Avoid implementing cryptographic protocols or security-sensitive behavior without an explicit design discussion.

## Development

- Python 3.11+ is the initial target.
- Create a virtual environment and install development dependencies with `python -m pip install -e ".[dev]"`.
- Run tests with `pytest`.
- Keep modules focused and printer-specific behavior behind adapters.
- Add tests for bug fixes and new behavior.
- Prefer type hints, clear names, and small functions.
- Do not commit real G-code, private keys, passwords, tokens, personal data, or printer logs containing sensitive information.

## Security issues

Please do not publish exploitable vulnerabilities or sensitive security findings in public issues. Until a private security contact is configured, open a minimal issue asking for a private contact channel without including exploit details.

## Pull requests

A good pull request should:

- explain the problem and why the change is needed;
- describe the implementation and alternatives considered;
- include tests or explain why tests are not applicable;
- update documentation when behavior or security assumptions change;
- avoid unrelated formatting or refactoring.

## Design principles

Contributions should preserve the project's core goals:

- ordinary users should not need to understand G-code or cryptography;
- use existing slicers and ordinary printers;
- prefer established cryptographic primitives and libraries;
- state security limitations honestly;
- do not imply that offline software-only quotas are tamper-proof;
- do not write complete plaintext job files to disk unless a specific integration requires it and the trade-off is documented.

By participating, you agree that contributions are submitted under the repository's Apache-2.0 license, unless explicitly agreed otherwise.
