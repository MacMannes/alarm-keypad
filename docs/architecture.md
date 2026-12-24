# Architecture — proposal

## Decisions

- Rust with `std` on ESP-IDF, classic Xtensa ESP32. Use `esp-idf-svc` and related HAL from [esp-rs/esp-idf](https://github.com/esp-rs/esp-idf). Community-maintained bindings; pin and test versions; no claim of current buildability.
- Cargo workspace: `alarm-core` (host-testable logic) and `firmware` (ESP32-specific). Start with a simple event loop with bounded channels and separate network tasks where needed; no heavy async runtime without demonstrated need.
- One active backend (MQTT/HA or Homeyduino), never both at once. Switch backends only through authorized configuration, after aborting pending requests and resynchronizing; no automatic failover.
- Eufy is the physical source of truth. The keypad is a control device; no duplicate alarm control panel unless explicitly justified later.

```mermaid
flowchart TD
  H["Keypad, LCD, LEDs, buzzer"] <--> F["Hardware drivers / firmware"]
  F <--> C["Alarm Core: parser, PIN, reducer"]
  C <--> B{"Active backend"}
  B <--> M["MQTT / TLS"]
  B <--> Y["Homeyduino (opt-in)"]
  M <--> A["Home Assistant"]
  Y <--> O["Homey"]
  A <--> E["Eufy (authoritative state)"]
  O <--> E
  C -.-> S["Storage/config interface"]
```

## Planned modules

| Crate/module | Responsibility |
|---|---|
| alarm-core/command | Strict parser, PIN-free event representation after validation |
| alarm-core/pin | PIN policy, attempts, verifier interface, no plaintext logging |
| alarm-core/alarm | Typed mode, connection, state freshness and pending request |
| alarm-core/events | Pure reducer with explicit events/effects and time input |
| firmware/hardware | pins, keypad, display, leds, buzzer, backlight |
| firmware/backend | Shared contracts and MQTT/Homeyduino adapters |
| firmware/storage | Versioned NVS, secret provisioning, atomic/verified updates |
| firmware/wifi | Connection, reconnect/backoff, state events |
| firmware/webserver | Minimal diagnostics; optional authenticated configuration |
| firmware/ota | Image verification and update/rollback |
| home-assistant/ | Complete config/bridge with placeholders, only after integration tests |

## State model

Use separate types, conceptually:
- Mode: Home, Away, Sleep, Alert, Schedule, Disarmed.
- Observation: mode (optional), source, backendSession, freshness marker and receipt time.
- PendingRequest: requestId, target mode, monotonic deadline, backendSession; one at a time.
- Link: Connecting / Synchronizing / Online / Offline; separate Eufy/liveness status.
- UI: derived view of these values; success feedback only after a matching, recent observation.

| Event | Expected result |
|---|---|
| Boot/reconnect | Do not assume current mode; request sync and show synchronization |
| Valid command input, fresh backend status | One request; show pending, do not overwrite confirmed mode |
| API/MQTT transport acceptance | Still pending |
| New authoritative observation in active session | Update actual mode; only a matching result confirms pending |
| Divergent observation | Show actual mode; pending conflict/error, no success |
| Timeout/disconnect | End pending, no replay; expire or invalidate status, resync when possible |
| Unknown mode / stale / duplicate / wrong session | Do not use as new confirmation; log diagnostic reason only |
| External mode change | Show fresh actual state without unnecessary trigger |
| Backend switch | Invalidate pending, clear buffers, resync |

Homey has no native request ID in its legacy contract; we can only correlate a fresh, matching observation. There is no proof of causality without additional integration. See homeyduino.md. The MQTT bridge must be able to obtain an actual, non-optimistic observation.

## Hardware and UI performance

Keypad scanning, LEDs, display and buzzer must not wait on network I/O. Queue capacities and timeouts are bounded and tested; overflow causes a safe error and resync. Start with a single owner of state and UI, timer-based feedback; no blocking melodies in the main loop. Measure heap, task stack, reconnect and cold start before optimizing.

## Dependencies and tooling

ESP-IDF WiFi, HTTP, NVS, MQTT, OTA; LEDC for buzzer and brightness; `embedded-graphics`/PCD8544 driver where suitable; `serde`/`serde_json` for bounded JSON. Choose version numbers only after physically testing the toolchain and classic ESP32. Retain the C++ build/workflow as reference as long as needed; separate Rust CI.
