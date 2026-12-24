# Roadmap — Alarm Keypad Rust

Status: 24 December 2026 — design phase; no Rust code implemented.

Goal: migrate the existing ESP32 firmware without replacing hardware, with secure Home Assistant integration (MQTT/TLS) and optional Homeyduino compatibility. See the [documentation index](docs/README.md).

## Phase 0 — Baseline and preparation

- [x] Statically analyze all 29 files at C++ baseline `4ec2336`.
- [x] Document hardware profiles, existing operation and relevant Homey contracts.
- [x] Adopt the GPL-3.0-only project license and preserve existing third-party license notices.
- [ ] Complete the resolved dependency and asset license audit; add a license gate to Rust CI when the workspace exists.
- [ ] Safely preserve the working firmware, flash/partition information and local configuration; no secrets in git.
- [ ] Get Home Assistant running on the ODROID-N2+ with an operational MQTT broker.
- [ ] Verify Eufy model, integration, six modes, actual state and external mode changes.
- [ ] Identify active Homey Flows and condition values.
- **Gate:** pin assignments and mode mapping confirmed; evidence of actual Eufy state; rollback possible.

## Phase 1 — Rust proof of concept

- [ ] Pin the ESP-IDF Rust toolchain on macOS and document a reproducible build/flash procedure.
- [ ] Test hello world, GPIO and boot behavior on the classic ESP32.
- [ ] Test both keypad profiles, LCD, LED PWM, backlight and buzzer.
- [ ] Test WiFi and MQTT/TLS certificate validation; measure memory use and firmware size.
- **Gate:** working physical I/O and stable networking without changing production alarm modes.

## Phase 2 — Alarm core

- [ ] Create a host-testable Rust crate; typed modes, separate connection state and pending request.
- [ ] Strict parser, bounded buffer and input timeout; compatible keypad operation.
- [ ] PIN provisioning/verification, attempt limiting and persistence interface.
- [ ] State machine: startup, resync, timeout, duplicate/stale results and external changes.
- [ ] Unit tests, fake clock and fake backend.
- **Gate:** unit tests pass; no optimistic state or commands on invalid input.

## Phase 3 — Home Assistant backend

- [ ] Implement MQTT contract and test TLS and per-device ACLs.
- [ ] Discovery, LWT, reconnect and resync; HA-side bridge/configuration.
- [ ] Eufy mapping for each explicitly verified mode; no invented entity IDs.
- [ ] Test HA/broker/Eufy outages, actual confirmation and replay protection.
- **Gate:** actual mode confirmed before success feedback; outages handled safely.

## Phase 4 — Homeyduino compatibility

- [ ] Minimal UDP discovery, index, registration, actions/condition and triggers.
- [ ] Fixture tests against existing wire protocol; test all actual Homey Flows.
- [ ] Opt-in/network restrictions and explicit backend selection; no remote GPIO.
- **Gate:** owner accepts any compatibility deviations and legacy risk.

## Phase 5 — Configuration and management

- [ ] NVS schema versioning and provisioning; fail safe on missing/corrupt data.
- [ ] Diagnostics, uptime, firmware version and optional authenticated configuration page.
- [ ] PIN change/reboot using keypad; verify successful persistence.
- **Gate:** reset, reboot and configuration migration tested; no secrets in logs.

## Phase 6 — OTA and release security

- [ ] Measure and document flash/partitions; A/B OTA if hardware and image size allow.
- [ ] Authentication, image integrity/verification, rollback and local recovery.
- [ ] Safely test interrupted update, invalid image and power loss.
- **Gate:** successful USB recovery and rollback before release. No irreversible eFuse changes.

## Phase 7 — Acceptance and deployment

- [ ] Host and ESP32 builds in CI; complete real acceptance test matrix.
- [ ] Test both hardware profiles if physically available.
- [ ] At least seven days of trial use in a separate test setup or under supervision.
- [ ] Compare behavior with C++ baseline; owner approves deviations.
- [ ] Obtain explicit release/merge approval.
- **Gate:** all critical criteria pass; original firmware remains recoverable.

## Open decisions

| Topic | Status |
|---|---|
| Active hardware profile | KEYPAD_2 in C++; physical confirmation required |
| Flash size and partition layout | Not measured |
| Eufy HomeBase model and HA integration | Not confirmed |
| HOME vs DISARMED and custom/schedule mapping | Verification required |
| Homey Flow dependencies and device identity | Not tested on live Homey |
| PIN length, recovery and rate-limit policy | Security proposal in security.md; owner approval required |
| Storage protection and secure boot | Separate decision after hardware/recovery assessment |
| Web configuration | Later extension; no full existing configuration UI |

Estimate: 30–58 development hours excluding long-running tests; dependent on hardware, integrations and local tooling. No committed schedule or release date.
