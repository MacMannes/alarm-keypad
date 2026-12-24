# Migration and release procedure

## Branch policy

`main` remains the existing C++ production reference. `rust` is the documentation and development branch. Small feature commits/branches; no merge to main or release without review/explicit approval. Preserve relevant copyright and license notices (project GPL-3.0-only; original MIT notice retained; additional third-party terms apply). See [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md). Check provenance and rights of vendored library/assets before reuse.

## Preparation on macOS

1. Clone the repository and check out the rust branch.
2. Provide a USB data cable, working serial port and preferably a spare ESP32. Use the existing pin assignments as reference.
3. Read [esp-rs/esp-idf](https://github.com/esp-rs/esp-idf) and official toolchain/setup instructions. Classic ESP32 uses Xtensa target `xtensa-esp32-espidf`. Pin toolchain, Rust crates, ESP-IDF SDK and flash tool after verification.
4. Record exact build, flash and monitor commands and tool versions once hello world succeeds. These docs do not claim a successful build.
5. Inspect actual flash size, bootloader and partition table; preserve working firmware/build and, if possible, a secure full-flash backup in a protected local location. Verify restore procedure on test hardware. Backup may contain secrets; never commit it.
6. Install HA on the ODROID-N2+ and validate Eufy plus Mosquitto/ACL/TLS according to docs. Back up HA and use test mode/under supervision; no live alarm changes without explicit approval.

For an already cloned repository:
```bash
git fetch origin
git switch rust
git pull --ff-only
```
For first checkout of a remote branch, use `git switch --track origin/rust` if needed. No force pushes, hard resets or destructive cleanup of user work.

## Data and compatibility

Legacy Arduino Preferences namespace `keypad`, key `pinCode` (plaintext in old storage). Version the new NVS schema with its own namespace and verifier; do not copy plaintext into git or logs. Prefer setting a PIN again during provisioning of the new firmware; any local migration must be opt-in, testing atomic writes, incorrect/empty values and recovery. Retain old data for rollback as long as safe and authorized; erase only after a decision and tested recovery. WiFi credentials do not come from git; provision locally. Preserve device identity where needed for Homey/HA.

## First flash and rollback

- First Rust flash over USB on test hardware, not through existing ElegantOTA; partition table and bootloader may differ.
- Start with a minimal proof of concept and measure build size plus free heap. Determine feasibility of two OTA application slots plus NVS before choosing OTA partitions; do not assume all DevKits have the same flash size.
- Keep C++ source, pinned build/config and secure backup available. If migration fails: use the production alarm independently, put ESP32 in local recovery mode, restore original firmware/partitions in a controlled manner and verify configuration and operation.
- No secure boot/eFuse/flash encryption change until recovery path is demonstrated and approved.
- Introduce OTA only after testing image authenticity, partition compatibility, aborted upload, self-test and rollback.

## CI, releases and operational management

Work in small commits with test evidence. Add Rust host fmt/clippy/tests and target firmware build separately; pin actual toolchain. Do not remove existing C++ CI before the rollback strategy is accepted. No production credentials in CI. Verify resolved dependency licenses, retain notices, and meet applicable source and distribution obligations before release. Release artifact includes version, build ID, target, checksum and signing information. Follow [test plan](testing.md). Trial with separate backend/test setup; never two active backends. After at least seven days of representative stability and owner acceptance: discuss release/merge. Rollback procedure remains documented.

## Roles: ChatGPT / Codex via Pi Harness

- ChatGPT: architecture, docs, code review, GitHub commits and CI analysis.
- Codex or another local agent on the Mac with development environment access: build, USB flash, monitor and hardware tests.
- Both read AGENTS.md and document test results. GitHub is the shared source of truth, not chat history.
