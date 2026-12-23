# Architecture

This document describes the intended architecture. It is a design proposal, not a description of implemented functionality.

## High-level components

### 1. Desktop application / Print Agent

The desktop application is the main user-facing product. It should own:

- creator and recipient workflows;
- `.pjob` package reading and writing;
- cryptographic operations through vetted libraries;
- license and permit validation;
- local SQLite state;
- print-job orchestration;
- printer adapter selection;
- progress, cancellation, and error reporting;
- best-effort cleanup of temporary data.

The desktop app must not embed a cloud signing private key.

### 2. Optional cloud service (later)

The cloud service is not in the critical path for an already-authorized offline print. Potential responsibilities:

- accounts and creator identity;
- package distribution (optional);
- device registration;
- signed permit issuance;
- usage synchronization;
- revocation and key rotation;
- creator dashboard and customer management.

Possible future stack: FastAPI + PostgreSQL. Do not build this until the local workflow is proven and users demonstrate a need.

### 3. Printer adapters

All printer transports should implement a common interface. Candidate adapters:

- USB/serial;
- OctoPrint;
- Klipper/Moonraker;
- documented manufacturer APIs.

An adapter is responsible for transport-specific protocol behavior, connection state, job progress, cancellation, and error reporting. It should not make independent licensing decisions.

## Suggested module boundaries

| Module | Responsibility |
|---|---|
| `core` | Application orchestration and shared domain models |
| `packaging` | Container parsing, writing, version checks |
| `licensing` | Permit validation, expiry, authorization decisions |
| `storage` | SQLite persistence and transactional updates |
| `printers` | Adapter interface and transport implementations |
| `ui` | PySide6 views and user interaction |

Keep UI code out of cryptographic and licensing logic. Core behavior should be testable without a GUI or physical printer.

## Conceptual print flow

1. Open package and parse bounded metadata.
2. Validate format version and creator signature.
3. Authenticate the recipient / obtain the package key according to the eventual key design.
4. Check expiry, recipient/device constraints, and available permits.
5. Select printer and perform preflight checks.
6. Begin a local transaction that marks one permit consumed.
7. Commit permit consumption before sending the first print-starting command or G-code data.
8. Decrypt authenticated chunks and stream them through the selected adapter.
9. Monitor progress, report failures, and perform best-effort cleanup.
10. Synchronize usage with the service when online.

Permit consumption before starting the print avoids a simple race in which two concurrent attempts both use the same permit. It introduces a trade-off: a crash or disconnect immediately after consumption may use up a permit without producing a completed print. Recovery policy must be explicitly designed and tested.

## Data flow and trust boundaries

- Creator's original slicer and exported G-code are outside the application's trust boundary.
- The `.pjob` file is untrusted input; parsers must enforce size limits and reject malformed structures.
- The recipient's operating system and local machine are controlled by the recipient and cannot be fully trusted.
- Printer firmware, buffers, removable storage, and transport links may expose job data.
- The optional cloud service is a trust boundary for identity and permit issuance; signing-key operations need strong protection.

## Streaming design

Prefer bounded, authenticated decryption chunks and direct streaming to the printer adapter. Avoid writing a complete plaintext G-code file to disk where the transport allows streaming.

Some integrations (for example, systems that accept only complete uploaded files) may require staging plaintext or a different design. Do not claim that every adapter avoids persistent plaintext until it has been tested. Document the trade-off per adapter.

## Local state

SQLite is the initial candidate for local permit state and job history. Permit consumption must be transactional and safe against concurrent attempts.

Windows DPAPI / platform credential facilities, Linux Secret Service/keyring, and TPM-backed storage may improve local secret handling. They do not make a recipient-controlled machine tamper-proof or eliminate rollback attacks.

## Architectural rules

- No cryptographic implementation invented from scratch.
- No printer-specific protocol logic inside the UI.
- No cloud requirement for pre-issued offline permits.
- No full plaintext file on disk in the preferred serial streaming path.
- No claim of universal printer compatibility.
- No claim that deleting a local file erases all copies or remnants.
