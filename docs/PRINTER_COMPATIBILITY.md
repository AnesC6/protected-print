# Printer Compatibility and Integration Plan

## Principle

Protected Print should work with ordinary printers and existing workflows. It must not require a custom controller or modified firmware as a general product requirement.

Compatibility will be earned and tested per printer, firmware, transport, and host operating system. Do not claim universal support.

## Initial priority: USB / serial

USB/serial is the proposed first transport because it is accessible, widely used, and can support incremental streaming on compatible firmware.

Research and testing must cover:

- port discovery and selection;
- baud rate and connection setup;
- firmware handshake and status responses;
- line numbering and checksums where required;
- acknowledgements, buffer limits, and resend behavior;
- pause, resume, cancellation, and emergency stop behavior;
- disconnects, timeouts, and printer errors;
- safe shutdown and reconnection behavior.

The first adapter should target one explicitly named printer/firmware combination. A simulator is useful for protocol development, but physical hardware testing is required before claiming compatibility.

## Later integrations

### OctoPrint

Investigate supported APIs, authentication, job upload/streaming behavior, progress reporting, cancellation, and file deletion. Determine whether the integration requires a complete plaintext file to be staged on the host or server.

### Klipper / Moonraker

Investigate documented APIs, upload requirements, job start/stop controls, authentication, and whether a protected streaming path is feasible without persistent plaintext.

### Manufacturer APIs

Only integrate documented, permitted interfaces. Record API limitations and supported model/firmware versions.

## Adapter interface (conceptual)

An adapter should eventually provide operations such as:

- discover / enumerate available printers;
- connect and disconnect;
- report capabilities and current state;
- perform preflight checks;
- stream a job source;
- report progress and errors;
- pause, resume, or cancel when supported.

The adapter transports print data; the application core remains responsible for authorization and permit consumption.

## Compatibility matrix

For every tested combination, record:

| Printer | Firmware | OS | Connection | Status | Notes |
|---|---|---|---|---|---|
| Not yet selected | — | — | — | Not tested | Initial research phase |

A feature is not supported merely because it works on one related model. Keep test evidence and known limitations with each entry.
