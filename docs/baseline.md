# C++ baseline and findings

Source: [commit 4ec2336](https://github.com/MacMannes/homey-alarm-keypad/commit/4ec23361192ada3f129271365286e781ea89209a). 29 files, including vendored Homeyduino code, build configuration and documentation. Static analysis; no runtime defects reproduced.

## Features and evidence

| Component | Source | Existing behavior |
|---|---|---|
| Application | [main.cpp](https://github.com/MacMannes/homey-alarm-keypad/blob/4ec2336/src/main.cpp) | Keypresses, PIN, commands, display, Homey and HTTP |
| States | [States.h](https://github.com/MacMannes/homey-alarm-keypad/blob/4ec2336/src/States.h), [AlarmState.hpp](https://github.com/MacMannes/homey-alarm-keypad/blob/4ec2336/src/AlarmState.hpp) | Duplicate mode definitions |
| LEDs | StatusLEDs.hpp, LED.hpp | PWM, 500 ms toggles while state is unconfirmed |
| Backlight | Backlight.hpp | Off at startup, on at keypress, 60 s timeout |
| WiFi | WifiService.hpp | Connect at boot; application waits for WiFi |
| Homey | lib/homey/Homey.cpp, Homey.h | Homeyduino 1.0.2; UDP/HTTP, local callback interface |
| Config | config.h, wifi_config.h (ignored) | KEYPAD_2 active; compile-time credentials outside git |
| HTTP/OTA | main.cpp, platformio.ini | Text page with build date and uptime, ElegantOTA; no full configuration UI |
| CI | .github/workflows/ci.yaml | PlatformIO build on push, test directory contains README only |
| Audio | tones.h, easteregg.hpp | Keypress and feedback sounds and optional musical easter egg |

## Legacy operation (preserve where safe)

Format: `<PIN>*<command>#`; PIN alone followed by # selects HOME. PIN change: `<old PIN>*99*<new PIN>#` (do not include an actual PIN).

| Code | Function | Baseline |
|---|---|---|
| 0 | HOME | Default action; not the same as DISARMED |
| 1 | AWAY | Present |
| 2 | SLEEP | Present |
| 3 | ALERT | Present |
| 8 | SCHEDULE | Present |
| 9 | DISARMED | Constant exists; no command handler/trigger |
| 77 | IP/build information | Present; blocks for approximately 5 seconds |
| 88 | Restart | Present |
| 99 | Change PIN | Present; improve storage/validation |
| 1990 | Easter egg | Optional; no reconstruction of musical material |

Rust must reject inputs with missing, empty, extra, unknown or nonnumeric fields, except for intentionally preserved PIN-only HOME syntax. Enable code 9 only after verified mapping and explicit approval.

## Findings and consequences

| ID | Finding | Severity | Design control |
|---|---|---|---|
| B01 | PIN and individual keypresses appear in serial logs | High | Do not log secrets or keys |
| B02 | Fixed initial PIN, no rate limiting, insufficiently strict parsing | High | Provisioning, bounded input, persisted lockout |
| B03 | `changeAlarmState()` shows request before Eufy confirms; premature success sound | High | Separate verified state and pending request |
| B04 | `state` starts as HOME; unknown values may illuminate green LED | High | Unknown/synchronizing, never green for unknown |
| B05 | No explicit confirmation timeout; trigger result unused; Homey acknowledgement without request correlation | High | Timeout, freshness, match and controlled resync |
| B06 | Legacy Homeyduino lacks built-in transport authentication; no explicit OTA auth in application | High | Opt-in and isolation; secure OTA |
| B07 | WiFi waits indefinitely at boot; no explicit reconnect state machine | Medium | Independent hardware loop and backoff |
| B08 | Preferences closes after PIN save and does not reopen before a second change | Medium | Verify write/result; test repeated changes |
| B09 | Unbounded input buffer and no input timeout | Medium | Bounded buffer, monotonic timer, clear/reset |
| B10 | DISARMED code exists but not fully connected | Medium | Test mapping/compatibility; do not silently enable |
| B11 | Homey state capability update without explicit registration | Medium | Fixture/Flow tests; explicitly assess registration change |
| B12 | No unit tests; C++ build workflow exists | Medium | Host tests, ESP32 build, HIL/test matrix |

Severity reflects the design of an alarm control device, not a confirmed attack or reproduced fault. Do not publish operational secrets; the existing C++ version remains the functional reference.
