# MQTT / Home Assistant — protocol design v1

Status: design, not implemented. Example IDs are fictional. Actual HA entity IDs, Eufy modes and leases will be selected after integration testing. This document defines a custom device protocol, not Home Assistant's native MQTT alarm_control_panel contract.

## Roles

The ESP32 verifies the PIN locally and requests a mode. The HA-side bridge (preferably built-in MQTT integration plus a sufficiently reliable automation/script; otherwise a small bridge if YAML cannot implement the protocol reliably) translates the request to the actual Eufy entity, observes the device and confirms. Eufy remains authoritative. Successful service invocation is insufficient; the state/entity must demonstrably reflect the actual state read back from Eufy. Verify whether the community integration uses optimistic state updates. If reliable verification is impossible, that mode remains unavailable.

## Topic namespace

`alarm_keypad/<device_id>/`, with a unique, stable and URL/topic-safe device_id (e.g. a non-secret, locally provisioned identifier). No personal names or location information. Producer/consumer and ACL per device.

| Suffix | Producer → consumer | QoS | Retain |
|---|---|---:|---|
| availability | keypad → HA | 1 | yes (LWT offline) |
| backend/availability | HA bridge → keypad | 1 | yes (liveness lease, see below) |
| sync/request | keypad → HA bridge | 1 | no |
| sync/response | HA bridge → keypad | 1 | no |
| request | keypad → HA bridge | 1 | no |
| result | HA bridge → keypad | 1 | no |
| alarm/state | HA bridge → keypad | 1 | no in v1; optional retention later only as a hint |
| diagnostics | keypad → HA | 0/1 | optional, no secrets |

ACL: the keypad may publish only its own outbound topics and explicitly assigned Discovery configuration topics; it reads only its own inbound topics. The HA bridge may use the inverse set; no cross-device writes or unrestricted wildcards for keypads. No PIN, passwords, private certificate keys or raw keypress data in payloads.

## Sessions, freshness and replay

- TLS with broker hostname and valid server certificate. Unique credentials; no fallback to plain MQTT.
- Every new connection or active-backend switch starts with a new unpredictable session_id (CSPRNG). Start a clean session without an offline command queue; invalidate old sessions. Bridge issues a new handshake ID and bounded lease after challenge/sync. Bridge rejects requests from other or expired sessions.
- A request has unique request_id, current session_id and handshake token. Use short, agreed validity and a trusted, synchronized clock for bridge-side expiry (or a proven equivalent using a fresh, one-time server challenge). Keypad uses a monotonic deadline for its own response timeout. If time or handshake is invalid: no alarm control.
- Bridge deduplicates per device/session/request_id within the validity window; a duplicate must never initiate another Eufy action. Same ID with different payload: reject. QoS1 means at-least-once, not exactly-once.
- On timeout, disconnect or reboot: clear pending request, do not republish; bridge must not subsequently execute old requests. A physical change already performed cannot be undone by a timeout; request actual state again.
- `backend/availability` and any retained state are hints, not current certainty. Require a fresh non-retained sync/response and Eufy reachability/lease. Heartbeat stops on unavailability; keypad expires it on a monotonic timer. HA LWT alone says nothing about Eufy.

Concrete timing values will be calibrated during the proof of concept; proposed response deadline 10 s, heartbeat 10 s, lease 30 s. Verify exit/entry-delay behavior and select appropriate timeouts; no command replay.

## Messages (synthetic examples)

Sync request:

```json
{"version":1,"session_id":"demo-session","request_id":"demo-sync"}
```

Sync response with fresh authoritative observation:

```json
{"version":1,"session_id":"demo-session","request_id":"demo-sync","handshake_id":"demo-lease","mode":"home","reachable":true,"observed_at":"2026-12-24T12:00:00Z","lease_seconds":30}
```

Mode request:

```json
{"version":1,"session_id":"demo-session","handshake_id":"demo-lease","request_id":"demo-request-01","action":"set_mode","mode":"away","expires_at":"2026-12-24T12:00:10Z"}
```

Result following Eufy state readback:

```json
{"version":1,"session_id":"demo-session","request_id":"demo-request-01","result":"confirmed","mode":"away","observed_at":"2026-12-24T12:00:03Z"}
```

`result`: confirmed / rejected / timeout / unavailable / conflict; unconfirmed results must not produce success feedback. `alarm/state` provides external and other fresh observations with version, session, mode, reachable and observed_at; bridge uses a monotonic sequence within a session to check ordering. Version 1 has a fixed allowlist of fields/values; bound message size, strings, namespaces and JSON nesting. No arbitrary payloads to Eufy.

## Mapping

| Internal mode | Legacy Eufy string | HA mapping |
|---|---|---|
| home | home | to be verified |
| away | away | to be verified |
| sleep | custom_1 | to be verified |
| alert | custom_2 | to be verified |
| schedule | schedule | to be verified |
| disarmed | disarmed | to be verified; code 9 is inactive in the old handler |

Do not invent entity IDs or services; keep Home and Disarmed distinct. If a mode is unsupported: reject explicitly. Native Eufy alarm entity remains the primary HA alarm control panel. Keypad may expose diagnostic sensors, availability, backend and last confirmed mode as its own device; avoid a duplicate alarm control panel.

## HA Discovery and management

Stable device identifiers and unique entity unique_ids. Discovery via `homeassistant/<component>/<object_id>/config` (actual prefix configurable), republish on reconnect and HA birth (`homeassistant/status` by default) or carefully retained config; associate LWT with keypad availability. Validate diagnostic sensors, availability and state after HA restart. Provide concrete HA UI and YAML configuration only after Eufy entities, broker, supported modes and secret provisioning are established. No directly internet-accessible broker.

Official references: [MQTT](https://www.home-assistant.io/integrations/mqtt/), [MQTT Alarm control panel](https://www.home-assistant.io/integrations/alarm_control_panel.mqtt/). Community candidate: [ha-eufy-sdk](https://github.com/mega-yfue/ha-eufy-sdk); compatibility with the actual HomeBase, bridge version and real state must be demonstrated in a test setup.
