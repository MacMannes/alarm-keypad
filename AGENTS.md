# AGENTS.md — Alarm Keypad Rust migration

## Doel en status

Ontwikkel een leesbare, betrouwbare Rust-firmware voor het bestaande ESP32-alarmkeypad, met Home Assistant (MQTT) als primaire backend en Homeyduino als optionele compatibiliteitsbackend.

Dit is een migratie vanuit de C++/Arduino-firmware op commit `4ec23361192ada3f129271365286e781ea89209a`. De Rust-implementatie is bij aanmaak van deze documentatie nog niet gestart. `main` blijft de referentie voor de bestaande firmware tot de eigenaar een release en merge goedkeurt.

## Lees eerst

- [Roadmap](ROADMAP.md)
- [Architectuur](docs/architecture.md)
- [Hardware](docs/hardware.md)
- [Migratie](docs/migration.md)
- [Beveiliging](docs/security.md)
- [Testplan](docs/testing.md)
- [MQTT-contract](docs/mqtt-protocol.md) en [Homeyduino-contract](docs/homeyduino.md)

## Werkwijze voor iedere wijziging

1. Lees de betreffende bestaande C++-code en tests; leg verschillen vast.
2. Werk in kleine, reviewbare commits met één doel. Bewaar bestaande functionaliteit of documenteer een afwijking expliciet.
3. Schrijf gewone, idiomatische Rust; leesbaarheid gaat boven micro-optimalisatie.
4. Houd de alarm-core vrij van ESP32, netwerk, tijdbron en persistentie; geef tijd en gebeurtenissen expliciet door.
5. Gebruik getypeerde enums, bounded buffers, expliciete `Result`-foutafhandeling en betekenisvolle namen. Geen `unsafe` in eigen applicatiecode; geen `unwrap()` of `expect()` op runtime-I/O of onbetrouwbare input.
6. Laat netwerkcallbacks uitsluitend gevalideerde events aanbieden; één eigenaar verwerkt alarmstatus en UI. Geen lange blocking delays, onbeperkte wachtrijen of onnodige async-runtime.
7. Behoud pinbezetting, toetsencommando's en Homeyduino-identiteit tenzij de eigenaar een wijziging goedkeurt.
8. Pin geteste toolchain-, ESP-IDF- en dependencyversies; commit Cargo.lock voor de firmware. Verifieer API's tegen officiële documentatie. Voeg geen dependency toe zonder reden.
9. Beschrijf tests, resultaten, beperkingen en rollback in de commit/PR. Claim nooit een test die niet werkelijk is uitgevoerd.
10. Werk ROADMAP en de relevante docs bij wanneer een beslissing of acceptatiecriterium wijzigt.

## Veiligheidsinvarianten (verplicht)

- Eufy is bron van waarheid voor de actuele alarmmodus. Een API-acceptatie, MQTT-PUBACK of verzonden trigger is geen bevestiging van Eufy.
- Bij startup, reconnect, onbekende of verlopen status: expliciet synchroniseren; nooit stilzwijgend Home/Disarmed aannemen.
- De geselecteerde backend is de enige die alarmacties en gezaghebbende status aanlevert. Geen automatische failover tussen Homey en HA.
- Verkeerde, lege, ongeldige of te lange PIN/invoer: nooit een opdracht sturen. Strikte command parsing; geen PIN of afzonderlijke toetsen loggen. PIN-verificatie lokaal, geen PIN in MQTT, URL of log.
- Beperk pogingen ook na reboot; maak foutmeldingen duidelijk zonder geheime details.
- MQTT alleen via TLS met servercertificaatvalidatie, unieke devicecredentials en least-privilege ACL. Geen retained opdrachten of automatische replay na netwerkverlies.
- Legacy Homeyduino is geen beveiligd transport; expliciete opt-in en netwerkisolatie vereist. Geen generieke remote GPIO-bediening.
- Geen secrets, echte entity-ID's of privé-netwerkgegevens in git. Gebruik placeholders en lokale provisioning.
- OTA moet authenticatie, verificatie, passende partities en rollback hebben. Geen eFuse/secure-boot/flash-encryption wijzigingen zonder expliciete toestemming en herstelplan.

## Build en tests

Tot de Rust-workspace bestaat, zijn de onderstaande doelen nog geen uitvoerbare instructies:
- Host: `cargo fmt --all -- --check`, `cargo test -p alarm-core`, `cargo clippy -p alarm-core --all-targets -- -D warnings`.
- ESP32: aparte build met de gepinde Xtensa/ESP-IDF-toolchain; gebruik `xtensa-esp32-espidf`. Leg exacte setup- en flashcommando's vast na de proof of concept.
- Test alle gevallen uit [testing.md](docs/testing.md), inclusief echte hardware, reconnect, Eufy-confirmatie, Homey Flows en OTA rollback.
- CI moet hosttests en firmwarebuild gescheiden uitvoeren. Flash nooit productiehardware vanuit CI.

## Scope en goedkeuring

De eigenaar beslist over backendkeuze, Eufy-modusmapping, PIN-beleid en eventuele afwijkingen van bestaande bediening. Maak geen wijzigingen aan `main`, publiceer geen firmware, wijzig geen productie-alarmstatus, en flash geen fysiek apparaat zonder expliciete toestemming. Muzikale easter egg is niet-kritisch; hergebruik alleen bestaand materiaal als rechten en toestemming duidelijk zijn. Geen alarmbeveiliging verzwakken om een test te laten slagen.

Documentatie is Nederlandstalig; technische identifiers, code en commitberichten bij voorkeur in Engels.
