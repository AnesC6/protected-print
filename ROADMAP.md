# Roadmap

This roadmap describes the intended direction, not a promise that every feature will ship. Priorities may change as technical research and user feedback arrive.

## Phase 0 — Validate the foundations

- [ ] Choose a first target printer and firmware combination for testing.
- [ ] Identify a simulator or safe test environment for G-code streaming.
- [ ] Research serial protocol behavior: flow control, acknowledgements, resend, line numbering, cancellation, and error recovery.
- [ ] Build a harmless sample G-code fixture.
- [ ] Document what can and cannot be securely enforced on an ordinary PC.
- [ ] Confirm a feasible approach for signing and encrypting package metadata and payloads.

**Exit criteria:** a written compatibility note and a tested technical plan for a first serial adapter. No claims of universal printer compatibility.

## Phase 1 — Local protected package prototype

- [ ] Specify a versioned `.pjob` container.
- [ ] Implement authenticated encryption using a vetted library and reviewed design.
- [ ] Define password-based key derivation and key handling.
- [ ] Add package integrity and creator-signature verification.
- [ ] Add clear invalid-password, malformed-package, and tampering errors.
- [ ] Create and open packages locally, without a cloud dependency.

**Exit criteria:** round-trip package tests, tamper detection, and documented format limitations.

## Phase 2 — Offline permits

- [ ] Define signed, individually identifiable print-start permits.
- [ ] Store local permit state in SQLite.
- [ ] Consume a permit atomically before the first print-starting command/data is sent.
- [ ] Define behavior for crashes, power loss, interrupted jobs, and retries.
- [ ] Add expiry and optional device binding only after threat-model review.
- [ ] Test replay, duplicate launches, local database modification, and backup/restore scenarios.

**Exit criteria:** deterministic tests for quota behavior and documented residual bypasses.

## Phase 3 — First printer adapter

- [ ] Implement a printer adapter interface.
- [ ] Implement USB/serial streaming for one explicitly supported printer/firmware combination.
- [ ] Stream decrypted data in bounded chunks without writing a complete plaintext G-code file to disk.
- [ ] Add progress, cancellation, disconnect handling, and printer error reporting.
- [ ] Test against simulator and physical hardware.

**Exit criteria:** repeatable end-to-end test on the documented hardware/firmware combination.

## Phase 4 — Desktop application

- [ ] Build creator and recipient flows with PySide6.
- [ ] Add drag-and-drop package opening and clear permission summaries.
- [ ] Add printer discovery/selection for supported adapters.
- [ ] Add job progress, history, and best-effort temporary-file cleanup.
- [ ] Package for Windows and Linux.

**Exit criteria:** a non-technical test user can create and print a sample protected job using the documented setup.

## Phase 5 — Optional cloud services

- [ ] Account and device registration.
- [ ] Permit issuance and synchronization.
- [ ] Revocation and signing-key rotation strategy.
- [ ] Creator dashboard and package distribution.
- [ ] Abuse prevention, privacy policy, operational monitoring, and backup strategy.

Cloud services must not be required for a valid pre-issued offline permit to work.

## Phase 6 — Additional integrations and ecosystem

- [ ] Evaluate OctoPrint integration.
- [ ] Evaluate Klipper/Moonraker integration.
- [ ] Evaluate manufacturer APIs where documented and permitted.
- [ ] Publish a tested printer compatibility matrix.
- [ ] Consider creator/business features based on demonstrated demand.

## Non-goals for the first release

- Building a slicer.
- Requiring custom printer firmware or proprietary hardware.
- Supporting every printer model immediately.
- Claiming impossible-to-copy files or unbreakable DRM.
- Building a marketplace, payment system, or enterprise cloud before validating the core workflow.
