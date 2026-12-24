# Roadmap — Alarm Keypad Rust

Status: 24 december 2026 — ontwerp, geen Rust-code geïmplementeerd.

Doel: functionele migratie van de bestaande ESP32-firmware zonder hardwarevervanging, met veilige Home Assistant-integratie (MQTT/TLS) en optionele Homeyduino-compatibiliteit. Zie [documentatie-index](docs/README.md).

## Fase 0 — Baseline en voorbereiding

- [x] Statische analyse van alle 29 bestanden op C++-baseline `4ec2336`.
- [x] Hardwareprofielen, bestaande bediening en relevante Homey-contracten documenteren.
- [ ] Werkende huidige firmware, flash/partities en eigen configuratie veiligstellen; geen secrets in git.
- [ ] Home Assistant op ODROID-N2+ en MQTT-broker operationeel krijgen.
- [ ] Eufy-model, integratie, zes modi, daadwerkelijke status en externe statuswijzigingen verifiëren.
- [ ] Vaststellen welke Homey Flows en conditiewaarden actief zijn.
- **Gate:** pinbezetting en statusmapping bevestigd; bewijs van echte Eufy-status; rollback mogelijk.

## Fase 1 — Rust proof of concept

- [ ] ESP-IDF Rust-toolchain op macOS pinnen en reproduceerbare build/flash documenteren.
- [ ] Hello world, GPIO en bootgedrag op de klassieke ESP32 testen.
- [ ] Beide keypadprofielen, LCD, LED PWM, backlight en buzzer testen.
- [ ] Wifi + MQTT/TLS certificaatvalidatie, geheugengebruik en firmwaregrootte meten.
- **Gate:** fysiek werkende I/O en stabiel netwerk, zonder productiemodi te wijzigen.

## Fase 2 — Alarm core

- [ ] Host-testbare Rust-crate maken; enum voor modi, afzonderlijke verbinding en pending request.
- [ ] Strict parser, beperkte buffer en input timeout; compatibele toetsenbediening.
- [ ] PIN provisioning/verificatie, pogingen limiteren, persistence-interface.
- [ ] State machine: startup, resync, timeout, dubbele/stale resultaten en externe veranderingen.
- [ ] Unit tests, fake clock en fake backend.
- **Gate:** unit tests pass; geen optimistic state of opdracht bij ongeldige invoer.

## Fase 3 — Home Assistant backend

- [ ] MQTT-contract implementeren, TLS en per-device ACL testen.
- [ ] Discovery, LWT, reconnect en resync; HA-side bridge/configuratie.
- [ ] Eufy-mapping per expliciet bevestigde modus; geen ongefundeerde entity-ID's.
- [ ] HA-broker- en Eufy-storingen, echte bevestiging en replaybeveiliging testen.
- **Gate:** echte mode bevestigd vóór succesfeedback; outage veilig afgehandeld.

## Fase 4 — Homeyduino compatibiliteit

- [ ] Minimale UDP discovery, index, registratie, actions/condition, triggers.
- [ ] Fixture-tests tegen bestaand wire protocol; alle echte Homey Flows testen.
- [ ] Opt-in/netwerkrestricties en expliciete backendkeuze; geen remote GPIO.
- **Gate:** eigenaar accepteert eventuele compatibiliteitsafwijkingen en legacy-risico.

## Fase 5 — Configuratie en beheer

- [ ] NVS-versieschema en provisioning; fail-safe bij ontbrekende/corrupte data.
- [ ] Diagnostiek, uptime, firmwareversie en optionele beveiligde configuratiepagina.
- [ ] PIN wijzigen/reboot via keypad, succesvolle opslag bevestigen.
- **Gate:** reset, herstart en configuratiemigratie getest; geen geheimen in logs.

## Fase 6 — OTA en releasebeveiliging

- [ ] Flash/partities meten en vastleggen; A/B OTA indien hardware en imagegrootte passen.
- [ ] Authenticatie, integriteit/verificatie, rollback en lokale recovery.
- [ ] Afgebroken update, foutieve image en power loss veilig testen.
- **Gate:** herstel via USB en rollback succesvol voor release. Geen onomkeerbare eFuse-wijziging.

## Fase 7 — Acceptatie en ingebruikname

- [ ] Host- en ESP32-builds in CI; echte acceptatietestmatrix invullen.
- [ ] Beide hardwareprofielen testen indien fysiek beschikbaar.
- [ ] Minimaal zeven dagen proefgebruik met aparte testopstelling of onder toezicht.
- [ ] Werking vergelijken met C++-baseline; afwijkingen door eigenaar goedgekeurd.
- [ ] Release/merge expliciet laten goedkeuren.
- **Gate:** alle kritieke criteria pass; originele firmware herstelbaar.

## Openstaande beslissingen

| Onderwerp | Status |
|---|---|
| Actief hardwareprofiel | KEYPAD_2 in C++; fysieke bevestiging vereist |
| Flashgrootte en partitie-indeling | Niet gemeten |
| Eufy HomeBase-model en HA-integratie | Niet bevestigd |
| HOME vs DISARMED en custom/schedule-mapping | Verificatie vereist |
| Homey Flow-afhankelijkheden en apparaatidentiteit | Niet op live Homey getest |
| PIN lengte, recovery en rate-limit beleid | Veilig ontwerpvoorstel in security.md; eigenaar keurt goed |
| Opslagbeveiliging en secure boot | Apart besluit na hardware- en recoveryonderzoek |
| Webconfiguratie | Latere uitbreiding; geen volledige oude webinterface |

Schatting: 30–58 ontwikkeluren exclusief duurtests; afhankelijk van hardware, integratie en beschikbare ontwikkelomgeving. Geen vaste planning of releasebelofte.
