# Architectuur — voorstel

## Besluiten

- Rust met `std` op ESP-IDF, klassieke Xtensa ESP32. Gebruik `esp-idf-svc` en gerelateerde HAL vanuit [esp-rs/esp-idf](https://github.com/esp-rs/esp-idf). Community-onderhouden bindings; pin en test versies; geen claim van huidige buildbaarheid.
- Cargo workspace: `alarm-core` (host-testbare logica) en `firmware` (ESP32-specifiek). Eerst eenvoudige event-loop met begrensde kanalen en aparte netwerktaken waar nodig; geen zware async-runtime zonder aantoonbare noodzaak.
- Eén actieve backend (MQTT/HA of Homeyduino), niet beide tegelijk. Backendwissel alleen via bevoegde configuratie, na het afbreken van pending opdrachten en resync; geen automatische failover.
- Eufy is de fysieke bron van waarheid. Keypad is bedieningsapparaat; geen duplicerend alarm control panel tenzij later expliciet gerechtvaardigd.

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

## Beoogde modules

| Crate/module | Verantwoordelijkheid |
|---|---|
| alarm-core/command | Strikte parser, PIN-vrije eventrepresentatie na validatie |
| alarm-core/pin | PIN-beleid, pogingen, verifier-interface, geen plaintext logging |
| alarm-core/alarm | Getypeerde mode, verbinding, statusactualiteit en pending request |
| alarm-core/events | Pure reducer met expliciete events/effecten en tijdinput |
| firmware/hardware | pins, keypad, display, leds, buzzer, backlight |
| firmware/backend | Gemeenschappelijke contracten en MQTT/Homeyduino-adapters |
| firmware/storage | Versioned NVS, secret provisioning, atomic/verified updates |
| firmware/wifi | Verbinding, reconnect/backoff, status events |
| firmware/webserver | Minimale diagnostiek; optionele geauthenticeerde configuratie |
| firmware/ota | Image-verificatie en update/rollback |
| home-assistant/ | Pas na integratietests complete config/bridge met placeholders |

## State model

Gebruik aparte types, conceptueel:
- Mode: Home, Away, Sleep, Alert, Schedule, Disarmed.
- Observatie: mode (optioneel), source, backendSession, freshness marker en ontvangstmoment.
- PendingRequest: requestId, beoogde mode, monotone deadline, backendSession; één tegelijk.
- Link: Connecting / Synchronizing / Online / Offline; aparte Eufy/liveness status.
- UI: derived view van deze gegevens; succesfeedback alleen na passende, recente waarneming.

| Event | Verwacht resultaat |
|---|---|
| Boot/reconnect | Geen actuele modus aannemen; sync vragen en tonen |
| Geldige command input, verse backendstatus | Eén verzoek; pending weergeven, bevestigde modus niet overschrijven |
| API/MQTT transportaccept | Nog steeds pending |
| Nieuwe gezaghebbende observatie in actieve sessie | Werkelijke mode bijwerken; alleen passend resultaat bevestigt pending |
| Afwijkende observatie | Werkelijke mode tonen; pending conflict/fout, geen succes |
| Timeout/disconnect | Pending beëindigen, geen replay; status vervallen of onbekend, resync zodra mogelijk |
| Onbekende mode / stale / duplicate / verkeerde sessie | Niet als nieuwe bevestiging gebruiken; log alleen diagnostische reden |
| Externe mode change | Verse werkelijke status tonen, zonder onnodige trigger |
| Backend switch | Pending ongeldig, buffers legen, nieuwe sync |

Homey heeft geen native request-ID in het legacy-contract; we kunnen alleen een verse, passende observatie correleren. Er is géén bewijs van causaliteit zonder aanvullende integratie. Zie homeyduino.md. MQTT-bridge moet een werkelijke, niet-optimistische observatie kunnen verkrijgen.

## Hardware- en UI-prestaties

Toetsenscan, LED, display en buzzer mogen niet wachten op netwerk-I/O. Queue-capaciteiten en timeouts zijn begrensd en getest; overflow resulteert in veilige fout en resync. Start met single owner voor status en UI, timergebaseerde feedback; geen blocking melodieën in hoofdloop. Meet heap, task stack, reconnect en koude start vóór optimalisatie.

## Dependencies en tooling

ESP-IDF wifi, HTTP, NVS, MQTT, OTA; LEDC voor buzzer en brightness; `embedded-graphics`/PCD8544-driver indien geschikt; `serde`/`serde_json` voor begrensde JSON. Geen versienummers kiezen voordat toolchain en klassieke ESP32 fysiek getest zijn. Houd bestaande C++ build/workflow als referentie zolang nodig; Rust CI gescheiden.
