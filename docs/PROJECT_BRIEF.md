# Project Brief

## Product vision

Make sending someone a limited-use 3D print as easy as sending them a PDF.

Protected Print is a cross-platform desktop application and package format for distributing 3D print jobs with configurable access permissions. It should make controlled printing understandable to ordinary creators and recipients, without special hardware, custom firmware, or replacing existing slicers.

## Problem

A conventional G-code file can be copied and reused after it is shared. Some designers, creators, and small manufacturers want to authorize a limited number of print starts, restrict access to a recipient or device, or set an expiry date.

The product explores practical access control around a print job, rather than promising absolute copy prevention.

## Product direction

The chosen direction combines two ideas over time:

- **File-based distribution:** the creator produces a custom `.pjob` package and shares it through ordinary channels such as email, Telegram, or cloud drives.
- **Printer management:** the desktop application eventually manages compatible printers, jobs, progress, and cleanup.

The first implementation should be a protected-file reader/writer. Design it so it can grow into a broader printer-management application, but do not compete with slicers or full printer-management platforms in the first milestone.

## Intended users

Initial hypotheses to validate:

- independent 3D designers who sell or license printable designs;
- small print businesses that outsource production;
- engineering teams sharing controlled production jobs.

The first target should be a real user group with a costly, recurring problem. Demand and willingness to pay have not yet been validated.

## Creator workflow

1. Slice a model in existing software (Cura, PrusaSlicer, OrcaSlicer, etc.).
2. Import exported G-code into Protected Print.
3. Configure permissions: print-start allowance, password/recipient authorization, expiry, and optional device constraints.
4. Create a signed and encrypted `.pjob` package.
5. Share the package using any normal file-transfer channel.

## Recipient workflow

1. Install/open Protected Print.
2. Open the `.pjob` file.
3. Authenticate and review the granted permissions.
4. Select a compatible printer.
5. Run preflight checks.
6. Start printing.
7. The application records permit consumption and reports job status.

The intended licensing rule is **consume authorization at print start**, not when the file is merely opened.

## Offline behavior

Offline printing is a core requirement. A creator/service may pre-issue a finite number of signed permits. The recipient's application validates and consumes them locally, then synchronizes usage when connectivity returns.

Offline permits on a general-purpose computer cannot be made perfectly tamper-proof. A recipient with control of the machine may patch the client, roll back local state, clone a VM, inspect memory, or capture printer traffic. The product must explain this honestly.

## Printer integration strategy

Start with USB/serial communication to one well-documented, compatible printer/firmware combination. Use a common adapter interface so future integrations can include:

- USB/serial;
- OctoPrint;
- Klipper/Moonraker;
- documented manufacturer network APIs.

Compatibility is not universal. Some network services expect a complete file to be staged on the host, which may conflict with streaming decrypted content without persistent plaintext. Each integration needs a documented security and compatibility assessment.

## Package concept

The proposed `.pjob` container may include:

- format version and job identifier;
- non-sensitive display metadata;
- encrypted G-code payload;
- authenticated-encryption parameters;
- signed license/permit metadata;
- creator signature and integrity information;
- optional compatibility hints.

The package must not contain a plaintext decryption key. Thumbnail previews are optional and may leak model geometry, so omit them by default until their privacy implications are understood.

The final binary format and key-wrapping scheme are not yet specified. See [PJOB_FORMAT.md](PJOB_FORMAT.md).

## Security and trust model

The project should use established cryptographic libraries and standard primitives, subject to design review. Candidate building blocks include authenticated encryption (such as AES-256-GCM), digital signatures (such as Ed25519), and a password KDF (such as Argon2id). These are candidates, not a finalized protocol.

The creator/service signing private key must not be embedded in the desktop client. Client applications should verify signatures using trusted public keys.

See [SECURITY.md](SECURITY.md) for the threat model and explicit non-guarantees.

## Proposed stack

- Python 3.11+
- PySide6 desktop UI
- `cryptography` for reviewed cryptographic primitives
- Argon2id password KDF (subject to review)
- SQLite for local permit state
- pySerial for the first USB/serial adapter
- pytest for tests
- FastAPI and PostgreSQL only when a cloud service is justified

## First milestone

Build a local prototype that can:

1. take harmless sample G-code;
2. encrypt it into a `.pjob` package;
3. unlock and verify the package;
4. enforce a two-start local permit quota;
5. simulate a print operation;
6. consume a permit atomically at print start;
7. reject a third attempt;
8. detect package tampering and test interruption/crash cases;
9. avoid writing a complete plaintext G-code file during the simulated/streaming path.

Do not start with accounts, payments, marketplace features, or a full cloud backend.

## Open decisions

- First printer and firmware target.
- Simulator and physical hardware access for protocol testing.
- Exact `.pjob` container layout and versioning policy.
- Password-based key derivation and key distribution design.
- How to handle power loss after permit consumption but before meaningful printing.
- Device binding requirements and privacy implications.
- How to protect local permit state against rollback as far as practical.
- Whether the cloud service is operated by the project or can be self-hosted.
- Which integrations can stream safely versus requiring temporary file staging.

## Product promise

The user experience should be simple. Security claims should remain precise: the product can make casual unauthorized reuse harder and provide controlled authorization workflows, but cannot guarantee that a determined recipient cannot recover or reproduce the G-code.
