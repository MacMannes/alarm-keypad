# Homeyduino — compatibility contract

Status: baseline verified in the vendored library; Rust adapter not built yet. Source: [Homey.h](https://github.com/MacMannes/homey-alarm-keypad/blob/4ec2336/lib/homey/Homey.h), [Homey.cpp](https://github.com/MacMannes/homey-alarm-keypad/blob/4ec2336/lib/homey/Homey.cpp), [main.cpp](https://github.com/MacMannes/homey-alarm-keypad/blob/4ec2336/src/main.cpp).

## Protocol baseline

| Field | Existing |
|---|---|
| version | 1.0.2 |
| id | Alarm Keypad |
| type | homeyduino |
| class | remote |
| Discovery | UDP 46639, index response |
| Inbound HTTP | TCP 46639 |
| Master | registers IP and port; initially unknown, default port 9999 |
| Transport | Plain HTTP; no built-in authentication |

Index JSON contains id, version, type, class, master and api list with name/type; remote configuration fields only when enabled (not for existing application). The existing library listens for UDP, returns index and supports HTTP index, master registration and action/condition dispatch. Use a robust, bounded HTTP parser, correct framing and JSON escaping; do not literally port the legacy parser.

## Compatibility requirements

| Registration | Type | Argument / result | Semantics |
|---|---|---|---|
| Set Alarm State | act | numeric legacy mode | current code applyState, may trigger; verify actual Flow use |
| handleEufyStateChange | act | Eufy string (trim/lowercase) | update after observed Eufy mode, no new trigger |
| Get Alarm State | con | numeric result code | new code: fresh confirmed mode only; error when unknown (verify Flow compatibility) |
| setAlarmToHome | trg | Boolean true | request HOME |
| setAlarmToAway | trg | Boolean true | request AWAY |
| setAlarmToSleep | trg | Boolean true | request SLEEP |
| setAlarmToAlert | trg | Boolean true | request ALERT |
| setAlarmToSchedule | trg | Boolean true | request SCHEDULE |
| getAlarmState | trg | null type, legacy empty string | request current mode |
| state | cap | Number | legacy outbound capability update; not explicitly registered in setup |

Legacy mode codes 0/1/2/3/8/9 and Eufy strings are in hardware.md. Do not add a disarm trigger without a decision on compatibility and Eufy mapping. Preserve registration/name/argument type; test device pairing and existing Flow cards on real Homey. Compatibility with a particular Homey version has not yet been established.

Index, endpoint and envelope contract: regular responses follow the existing library using type `t` and value `r`; outgoing emit uses type and argument in JSON. Legacy type identifiers: String, Number, Boolean, null; act/con/cap/trg. Create golden fixtures from the baseline and capture on the owner's test LAN before claiming wire protocol validation.

## Safe subset and deviations

- Only required application endpoints, discovery, master registration and outbound triggers. No remote GPIO/configuration, generic raw event output or arbitrary callbacks.
- Explicit opt-in; network restrictions for trusted Homey (firewall/VLAN and source allowlist where technically possible); no access from the internet or guest network. An IP allowlist is not cryptographic authentication.
- Master registration only during an explicit pairing/configuration window, bound to configured peer; verify existing Homey can pair under these rules. Never accept arbitrary masters. No automatic switch to MQTT.
- For Set Alarm State validate mode, distinguish command from status and prevent trigger loops. Prevent remote bypass of keypad PIN where applicable; Homey authorization remains necessary. Discuss existing Flow semantics explicitly.
- Homeyduino has no built-in request ID. A valid, fresh callback after a request can only confirm that Eufy reports the requested mode; not proven causality or a correlated ACK. On divergence or timeout: resync and error, no retry. Do not trust cached state as current after reconnect.
- No success sound based solely on TCP success; derive state updates from observed Eufy mode.

## Tests

1. Fixture tests for index, registration, actions/conditions, emits, typed responses and failures.
2. Safely handle incomplete HTTP, wrong types, invalid mode, oversized payloads and garbage UDP.
3. Pairing and restart of Homey/keypad, DHCP changes and resync in an isolated owner-controlled test network.
4. Compare all existing Flows; observe Eufy mode changes through Homey and external app.
5. Test connectivity loss, timeout, duplicate callback, stale/conflicting mode and trigger loops.
6. Owner approves any incompatibility before replacing the old firmware.

Reference: [official Homeyduino app](https://homey.app/nl-nl/app/com.athom.homeyduino/Homeyduino/).
