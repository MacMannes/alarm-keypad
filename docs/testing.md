# Test and acceptance plan

Status: all tests below are **not yet run**. The C++ analysis is not equivalent to a build or hardware test. Record date, commit, board/revision, toolchain, backend/HA/Eufy version, observation and result (PASS / FAIL / BLOCKED / NOT RUN) without PINs or other secrets.

## Automated host tests

| ID | Scenario | Acceptance |
|---|---|---|
| U01 | All valid commands incl. PIN-only | Exact legacy syntax and correct mode; 9 only after approval |
| U02 | Wrong/empty/nonnumeric PIN, malformed suffix, overflow, timeout | No alarm actions; clear input |
| U03 | Repeated PIN change, write failure, corrupt storage | Success only on correct persistence; fail safe |
| U04 | Rate limit, reboot in lockout and recovery | No bypass, independent recovery option |
| U05 | Startup without internet/broker | UNKNOWN/synchronizing, no confirmed HOME |
| U06 | Valid request and transport ACK | Pending; no new confirmed mode/success sound |
| U07 | Fresh matching Eufy observation | Actual state + one-time confirmation |
| U08 | Timeout, stale, wrong session, duplicate, conflict | No false success/replay, resync if required |
| U09 | External Eufy mode change | Display follows fresh observation without new trigger |
| U10 | Backend switch with pending request | Abort; old session invalidated; new sync |
| U11 | Unknown mode/availability expiration | Do not show green or disarmed |
| U12 | Fake clock, timer overflow/reboot, queue overflow | Deterministic, bounded, safe error |

## Physical tests (on test board, both profiles if available)

| ID | Scenario | Acceptance |
|---|---|---|
| H01 | Cold start + keys pressed / peripherals attached | Reliable boot; no unsolicited actions |
| H02 | 12 keys, debounce, fast input and multi-key/ghosting | Correct input, reject ambiguity |
| H03 | LCD contrast, 84×48 clipping, PIN mask and error texts | Readable; no PIN visible |
| H04 | Backlight on keypress, 60s timeout; LED PWM/500ms legacy toggle | Comparable to baseline; distinct unknown/pending |
| H05 | Buzzer and LED PWM simultaneously | No channel/timer conflict, input remains responsive |
| H06 | USB reboot and power outage | Safe init; PIN/data correct; no last state as current certainty |
| H07 | WiFi outage, reconnect and fast keypresses | UI remains responsive, no blocking or replay |
| H08 | Connected vs TLS handshake and OTA peak heap/stack | No OOM/crash; documented safety margins |

## Backend tests

| ID | Scenario | Acceptance |
|---|---|---|
| M01 | Valid TLS / incorrect certificate or hostname | Valid certificate only; no plaintext fallback |
| M02 | Per-device ACL and incorrect topic | Unauthorized writes/reads rejected |
| M03 | Broker/HA restart, discovery, LWT | Correct device + state resync; no duplicate entity |
| M04 | Stale retained status, duplicate QoS1 request, expired session | No false confirmation or physical replay |
| M05 | Eufy unavailable while broker online | Expire/unknown; keypad does not present state as current certainty |
| M06 | All six Eufy modes, supported delays and physical mode | Mapping per mode demonstrated; unsupported rejected |
| M07 | Change Eufy via independent app / optimistic HA update | Follow actual mode; do not confirm optimistic update |
| M08 | Request timeout/conflict with already changed Eufy mode | No re-execution; resync actual state |
| Y01 | Homey index, UDP pairing, master and typed actions/conditions | Exact required wire fixtures and real Homey pairing |
| Y02 | Existing Flows and state capability update | Behavior compared, deviations approved |
| Y03 | Homey reconnect, restart, duplicate callback and trigger loop | No stale ACK or loop; synchronized |
| Y04 | Legacy disabled, network restrictions and no GPIO RC | Only selected backend active; unauthorized actions rejected |

Test Homey/HA first with fake Eufy or the owner's test setup, then under supervision with permission for real mode changes. Verify physical mode independently of a service ACK. Do not test by disabling a real alarm system without authorization.

## Management/OTA and CI

| ID | Scenario | Acceptance |
|---|---|---|
| A01 | Config provisioning and secrets/logs | No secrets in repo, logs, MQTT, HTTP response |
| A02 | Incorrect auth, CSRF and oversized config request | Reject, no change |
| A03 | Correct image, wrong target, damaged or unsigned image | Authorized compatible image only |
| A04 | Interrupted update / power loss / failed self-test | Boot old validated slot or USB recovery |
| A05 | Rollback to C++ including data | Working baseline on test hardware |
| C01 | Host fmt/clippy/tests and target build | Pinned reproducible build/test passes |
| C02 | At least 7-day trial, reconnect cycles, memory measurement | No crashes, unintended actions, misleading status or structural heap decline |

## Release gate

All critical security/alarm logic, supported hardware and active backend scenarios PASS. Explicitly disable or label untested/unsupported features; owner review required for deviations and other backend. Test evidence in PR/release notes, no certification claims. Outstanding BLOCKED/FAIL on critical items blocks production deployment.
