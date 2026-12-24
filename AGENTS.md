# AGENTS.md — Alarm Keypad Rust migration

## Goal and status

Develop readable, reliable Rust firmware for the existing ESP32 alarm keypad, with Home Assistant (MQTT) as the primary backend and Homeyduino as an optional compatibility backend.

This is a migration from the C++/Arduino firmware at commit `4ec23361192ada3f129271365286e781ea89209a`. The Rust implementation had not yet started when this documentation was created. `main` remains the reference for the existing firmware until the owner approves a release and merge.

## Read first

- [Roadmap](ROADMAP.md)
- [Architecture](docs/architecture.md)
- [Hardware](docs/hardware.md)
- [Migration](docs/migration.md)
- [Security](docs/security.md)
- [Test plan](docs/testing.md)
- [MQTT contract](docs/mqtt-protocol.md) and [Homeyduino contract](docs/homeyduino.md)

## Workflow for every change

1. Read the relevant existing C++ code and tests; document differences.
2. Work in small, reviewable, single-purpose commits. Preserve existing functionality or explicitly document deviations.
3. Write plain, idiomatic Rust; readability takes priority over micro-optimization.
4. Keep the alarm core independent of ESP32, networking, clock sources and persistence; pass time and events explicitly.
5. Use typed enums, bounded buffers, explicit `Result` error handling and meaningful names. No `unsafe` in application code; no `unwrap()` or `expect()` on runtime I/O or untrusted input.
6. Have network callbacks submit validated events only; a single owner processes alarm state and UI. No lengthy blocking delays, unbounded queues or unnecessary async runtime.
7. Preserve pin assignments, keypad commands and Homeyduino identity unless the owner approves a change.
8. Pin tested toolchain, ESP-IDF and dependency versions; commit Cargo.lock for the firmware. Verify APIs against official documentation. Justify every dependency.
9. Describe tests, results, limitations and rollback in the commit/PR. Never claim a test that has not actually been run.
10. Update ROADMAP and relevant docs when a decision or acceptance criterion changes.

## Mandatory safety invariants

- Eufy is the source of truth for the actual alarm mode. API acceptance, an MQTT PUBACK or a sent trigger does not confirm the Eufy state.
- At startup, reconnect, or when state is unknown or stale: explicitly synchronize; never silently assume Home or Disarmed.
- Only the selected backend may issue alarm actions and supply authoritative state. No automatic failover between Homey and HA.
- Incorrect, empty, invalid or overlong PIN/input: never send a command. Strict command parsing; never log a PIN or individual keypresses. Verify PIN locally; no PIN in MQTT, URLs or logs.
- Limit attempts across reboots; provide understandable errors without exposing secrets.
- MQTT only over TLS with server certificate validation, unique device credentials and least-privilege ACLs. No retained commands or automatic replay after network loss.
- Legacy Homeyduino is not a secure transport; explicit opt-in and network isolation are required. No generic remote GPIO control.
- No secrets, real entity IDs or private network details in git. Use placeholders and local provisioning.
- OTA requires authentication, verification, suitable partitions and rollback. No eFuse, secure boot or flash encryption changes without explicit approval and a recovery plan.

## Build and tests

Until the Rust workspace exists, these targets are not yet runnable instructions:
- Host: `cargo fmt --all -- --check`, `cargo test -p alarm-core`, `cargo clippy -p alarm-core --all-targets -- -D warnings`.
- ESP32: separate build using the pinned Xtensa/ESP-IDF toolchain; use `xtensa-esp32-espidf`. Document exact setup and flashing commands after the proof of concept.
- Test all cases in [testing.md](docs/testing.md), including real hardware, reconnect, Eufy confirmation, Homey Flows and OTA rollback.
- CI must run host tests and firmware builds separately. Never flash production hardware from CI.

## Scope and approval

The owner decides backend selection, Eufy mode mapping, PIN policy and any deviations from existing operation. Do not modify `main`, publish firmware, change the production alarm state or flash a physical device without explicit approval. The musical easter egg is non-critical; reuse only existing material if rights and permission are clear. Never weaken alarm security to make a test pass.

## Language

Use English for all repository contents: code, identifiers, comments, documentation, tests, commit messages, pull requests, issues, and technical UI/configuration strings unless preserving existing localized user-facing text. Preserve existing Dutch keypad display labels as intentional product behavior unless the owner requests localization changes. Communicate with the owner in Dutch by default; conversation language does not change repository language.

## Licensing and attribution

Use GPL-3.0-only as the project's license for new firmware code, subject to third-party terms. Preserve the existing MIT notice. Read [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) before introducing, copying or adapting code, adding a dependency, or preparing a release. Retain applicable upstream licenses and copyright notices. Identify changes and provenance of vendored code. Verify all resolved direct and transitive licenses, including assets; add a CI license check when the Rust workspace exists. Never copy or include the legacy musical easter egg in new firmware without necessary rights. Do not claim that license documentation alone establishes full compliance.
