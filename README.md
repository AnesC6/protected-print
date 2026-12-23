# Protected Print

**Make sharing a 3D print as simple as sharing a file — while keeping print permissions under the creator's control.**

Protected Print is an early-stage, open-source project exploring a simple, cross-platform way to package, share, authorize, and execute 3D print jobs.

A creator imports G-code exported by an existing slicer, configures permissions, and creates a protected `.pjob` package. A recipient opens that package in the desktop application, authorizes the job, selects a compatible printer, and prints.

The goal is to make this workflow approachable for ordinary 3D printing users — without requiring special printer hardware, custom firmware, or replacing their slicer.

> **Project status: pre-alpha / design and research.** The repository currently contains project documentation and an initial Python scaffold. No working package format, encryption implementation, licensing system, or printer integration is available yet. Do not use this project to protect valuable or confidential designs.

## Why this project?

Sharing a normal G-code file gives the recipient a reusable copy of the machine instructions. That may be perfectly fine for many projects, but designers and small manufacturers sometimes want to grant limited printing access instead — for example, two print starts, access for a particular recipient, or an expiry date.

Protected Print explores a user-friendly way to express and enforce those permissions.

## Intended workflow

1. **Create:** Export G-code from Cura, PrusaSlicer, OrcaSlicer, or another slicer.
2. **Protect:** Import the G-code, set permissions (such as print-start allowance, recipient access, and expiry), and create a `.pjob` package.
3. **Share:** Send the package through an ordinary file-sharing channel.
4. **Open:** The recipient opens the package in Protected Print and completes authorization.
5. **Print:** The recipient selects a compatible printer. The application validates the job and streams it to the printer.
6. **Account:** The application records local permit use and synchronizes usage with a service when available.

The intended experience is: **if someone can download a file and click Print, they should be able to use Protected Print.**

## Design principles

- **Works with existing workflows:** accept G-code from existing slicers; do not build another slicer.
- **No special hardware requirement:** target ordinary printers and existing connection methods.
- **Offline-capable:** support pre-issued offline print authorizations, with clear limitations.
- **Cross-platform:** prioritize Windows and Linux; keep the core portable.
- **Security-conscious and honest:** use established cryptographic libraries and document what software-only controls cannot guarantee.
- **Simple UX:** hide technical complexity from creators and recipients.
- **Modular integrations:** keep printer communication behind adapters.

## Planned technology

| Area | Initial choice |
|---|---|
| Language | Python |
| Desktop UI | PySide6 |
| Packaging / cryptography | Python `cryptography` |
| Password KDF | Argon2id (subject to design review) |
| Local state | SQLite |
| USB / serial | pySerial |
| Backend (later) | FastAPI + PostgreSQL |
| Tests | pytest |

These are provisional choices, not implemented capabilities.

## Repository layout

```text
protected-print/
├── docs/                 # Product, architecture, security and format docs
├── src/protected_print/  # Python application package
│   ├── core/
│   ├── packaging/
│   ├── licensing/
│   ├── printers/
│   ├── storage/
│   └── ui/
├── tests/
│   ├── unit/
│   ├── integration/
│   └── fixtures/
├── pyproject.toml
├── README.md
├── ROADMAP.md
├── CONTRIBUTING.md
└── LICENSE
```

## Development setup

Python 3.11 or newer is the initial target.

```bash
# Clone the repository
git clone https://github.com/AnesC6/protected-print.git
cd protected-print

# Create and activate a virtual environment
python -m venv .venv

# Linux
source .venv/bin/activate

# Windows PowerShell
# .venv\Scripts\Activate.ps1

# Install the project and development dependencies
python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
```

Run tests:

```bash
pytest
```

The initial scaffold is intentionally small. More dependencies will be added when a concrete milestone requires them.

## Current milestone

The first engineering milestone is a **local, simulated protected-print workflow**:

- define and document a versioned `.pjob` container;
- encrypt and authenticate a harmless sample G-code payload;
- verify package integrity and creator signatures;
- implement local print-start permits with atomic consumption;
- simulate a print, without connecting to a real printer;
- test quota enforcement, tampering, interruption, and duplicate attempts.

See [ROADMAP.md](ROADMAP.md) and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Important security limitations

Protected Print is not intended to provide unbreakable DRM or make G-code impossible to copy.

A recipient who controls their computer may be able to modify the application, inspect process memory, capture decrypted G-code, record printer traffic, or restore a previous local system state. Offline quotas on general-purpose computers cannot be made perfectly tamper-proof using software alone. Printer buffers, storage, logs, swap, crash dumps, and backups may also retain data.

The project aims to provide **practical access control and best-effort protection**, not absolute prevention of copying. Read [docs/SECURITY.md](docs/SECURITY.md) before relying on any future implementation.

## Contributing

Contributions, design feedback, printer compatibility reports, and security reviews are welcome. The project is early, so please open an issue before making large changes. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

The project is licensed under the Apache License 2.0. See [LICENSE](LICENSE).

---

This project is independent and is not affiliated with Cura, UltiMaker, Prusa Research, OrcaSlicer, or any printer manufacturer.
