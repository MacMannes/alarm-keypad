# Security design and threat model

Status: design; no security tests performed. This is a supplementary control device, not a certified alarm control panel. The existing Eufy alarm must continue to work independently.

## Threats and outcomes

| Threat | Control | Safe behavior on failure |
|---|---|---|
| PIN guessing / observation | Masking, strict input, rate limit, bounded buffer, no logging | No command |
| Network access | TLS, broker credentials, ACL, network segmentation | Do not connect / no command |
| Forged/stale state | Authority, sync, session, lease, actual observation | UNKNOWN/OFFLINE |
| Replay or duplicate command | IDs, sessions, deadline, deduplication, no retained request | No new execution |
| Legacy Homey HTTP | Opt-in and locally restricted peer/pairing | No legacy listener in MQTT mode |
| Unauthorized config/firmware | Authenticated provisioning, update verification, rollback | Reject change |
| Power loss, reboot, corrupt NVS | Versioned atomic storage, safe defaults, recovery | No universal PIN / no unverified state |
| Physical access to ESP32 | Threat model and optional NVS encryption, secure boot/flash encryption after assessment | Do not treat keypad as tamper-proof |

## PIN policy (proposal; owner decides)

- Initial provisioning requires a user-selected PIN in a local, authorized setup; no fixed default. Input is ASCII digits only and follows an explicitly selected length range (proposed 4–8, preferably longer; preserve existing length on controlled migration if justified).
- Use a random salt and a suitable maintained verifier/KDF; measure time/memory budget on hardware. Short PINs have low entropy; a hash alone does not prevent offline guessing. Consider a device-bound secret and NVS encryption after threat/recovery assessment. No custom cryptography.
- Compare verifier using an appropriate constant-time method, bound attempts, wipe/avoid unnecessary plaintext copies. Never log PIN, verifier, individual keypress or PIN change data.
- Proposal: after 5 failed attempts, an escalating temporary delay; explicitly agree maximum and recovery. Persist counters/lockout responsibly (consider flash wear and power loss); lockout must not disappear on reboot. If clock unavailable: conservative recovery procedure; no lockout bypass. Preserve independent access via Eufy app/physical control panel.
- Clear input after inactivity (proposed 30 s); maximum buffer derived from PIN/command syntax; overflow/invalid input clears entire request. PIN changes validate both old and new PIN and confirm only after successful write/readback. No success on failure.
- Recovery only via physical/authorized provisioning, no hardcoded master PIN or hidden bypass.

## Network and configuration

- Prefer local networking. MQTT over TLS, server certificate and hostname check, trustworthy time, unique credentials and restricted ACL. No anonymous access, no internet port forwarding.
- Configuration page only when explicitly enabled, time-bounded or locally physically activated; authenticated session, CSRF protection for mutations, request limits, no returning secrets. TLS where technically feasible; otherwise secure physical USB provisioning for the first version. Diagnostics limited to non-secret information.
- HA bridge validates all messages; maps only agreed modes to allowed Eufy entity. Never directly use untrusted payload as service/target.
- Homeyduino: legacy HTTP without strong auth; segregated local peers and explicit opt-in. Compatibility does not imply security; if network isolation cannot be demonstrated, do not enable legacy mode in production.

## Flash, OTA and secrets

NVS is not encryption by itself. Investigate NVS encryption (distinct from general flash encryption), secure boot and flash encryption based on board, revision, recovery and owner approval. Do not program eFuses or make irreversible changes during the proof of concept.

Firmware updates: authorized source, image integrity checks and cryptographic authenticity (e.g. signed image/manifest with secure key storage); correct board/partition/version; prevent incorrect or corrupt images from booting. A/B rollback if capacity allows, bounded boot self-test (I/O, storage, state initialization; network outages must not cause endless rollback), mark-valid only after sufficient local checks; demonstrate USB recovery.

No secrets in git, issues, CI logs, build artifacts, docs or screenshots. Actual provisioning data outside version control. Protect any flash backup as a secret because it may contain credentials and PIN information.

References: [ESP-IDF OTA](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/ota.html), [Flash Encryption](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/security/flash-encryption.html).
