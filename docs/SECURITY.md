# Security Model and Limitations

Security is a core design concern, but Protected Print must not promise more than a general-purpose desktop application can deliver.

This document is an initial threat model. It must be updated as implementation decisions are made and independently reviewed.

## Security goals

The project aims to:

- protect package contents at rest using authenticated encryption;
- detect unauthorized modification of package data and signed metadata;
- verify that authorization metadata was issued by a trusted signer;
- make casual reuse beyond the granted print-start quota harder;
- reduce unnecessary plaintext persistence on the host;
- provide clear, auditable permission and usage behavior.

## Out of scope / cannot be guaranteed

A recipient who controls their own computer may be able to:

- modify or patch the desktop application;
- inspect process memory or capture decrypted G-code;
- intercept USB/serial or network printer traffic;
- copy data from printer buffers, removable storage, or internal storage;
- snapshot and restore virtual machines or local application state;
- modify or replace the local SQLite database;
- inspect swap/pagefile, hibernation files, crash dumps, logs, backups, or filesystem remnants.

Therefore:

- offline software-only print quotas cannot be guaranteed tamper-proof;
- a package cannot be made impossible to copy or reverse-engineer;
- deleting temporary files cannot guarantee secure erasure;
- device binding raises the effort required for casual sharing but is not absolute;
- encryption protects data at rest and in transit only within the limits of key handling and the endpoint.

## Cryptographic design rules

- Use established, reviewed libraries and standard constructions.
- Do not design custom ciphers, signature schemes, or key derivation algorithms.
- Use authenticated encryption for payload confidentiality and integrity.
- Use digital signatures to authenticate creator/issuer metadata.
- Keep signing private keys out of distributed desktop clients and packages.
- Use a password KDF designed for password hashing/key derivation, with parameters reviewed for target hardware.
- Define nonce generation, key rotation, format versioning, and failure behavior before implementation.
- Avoid leaking sensitive metadata in cleartext headers.
- Treat every package as untrusted input; enforce strict parsing limits.

Candidate primitives such as AES-GCM, Ed25519, and Argon2id are design candidates only. Their use does not by itself make the system secure; the complete protocol and key lifecycle require review.

## Offline permits

The current proposal is to pre-issue distinct signed permits for a finite number of print starts. The client validates each permit and atomically marks it consumed before sending the first print-starting command/data.

This prevents straightforward reuse in an unmodified client with intact local state. It does not prevent a determined recipient from patching the application, rolling back state, cloning a machine, or capturing the job data.

The project must explicitly decide how to handle a power loss after a permit is consumed but before a print meaningfully begins. A simple, conservative first prototype may treat the permit as spent and document that behavior.

## Cleanup

The application may delete temporary files it created and request deletion from a printer service where supported. This is best-effort cleanup only. It cannot guarantee erasure from swap, crash dumps, backups, printer flash, removable media, or captured traffic.

## Responsible disclosure

Do not publish exploit details for a live security issue in a public issue. A private security contact will be added when the project has an appropriate monitored address or process. Until then, open a minimal public issue requesting a private channel without attaching exploit details.

## Release gate

Before any release that claims security properties:

- document the threat model and supported platforms;
- test malformed and oversized packages;
- test tampering and signature failures;
- test concurrent and replayed permit consumption;
- test local-state rollback scenarios;
- review key storage and lifecycle;
- obtain independent review of the cryptographic design;
- describe residual risks in user-facing documentation.
