# Migratie- en releaseprocedure

## Branchbeleid

`main` blijft de bestaande C++-productiereferentie. `rust` is de documentatie- en ontwikkelbranch. Kleine featurecommits/branches; geen merge naar main of release zonder review/expliciete goedkeuring. Bewaar relevante copyright- en licentienotices (root MIT; controleer herkomst en rechten van meegeleverde library/assets vóór hergebruik).

## Voorbereiding op macOS

1. Clone repository en checkout rust-branch.
2. Zorg voor USB-data-kabel, werkende seriële poort en bij voorkeur spare ESP32. Gebruik bestaande pinbezetting als referentie.
3. Lees [esp-rs/esp-idf](https://github.com/esp-rs/esp-idf) en de officiële toolchain/setup-instructies. Klassieke ESP32 gebruikt Xtensa target `xtensa-esp32-espidf`. Pin toolchain, Rust crates, ESP-IDF SDK en flash-tool na verificatie.
4. Leg exacte build-, flash- en monitorcommando's en toolversions vast zodra hello-world slaagt. Deze docs claimen geen geslaagde compile.
5. Inspecteer werkelijke flashgrootte, bootloader en partitietabel; bewaar werkende firmware/build, en indien mogelijk een veilige volledige flashbackup op een lokale beveiligde locatie. Controleer restore-procedure op testhardware. Backup kan secrets bevatten; nooit in git.
6. Installeer HA op ODROID-N2+ en valideer Eufy en Mosquitto/ACL/TLS volgens docs. Maak HA-backup en gebruik testmodus/onder toezicht; geen live alarmwijzigingen zonder expliciete toestemming.

Voor reeds gekloonde repository:
```bash
git fetch origin
git switch rust
git pull --ff-only
```
Bij eerste checkout van een remote branch zo nodig `git switch --track origin/rust`. Geen force-push, reset-hard of destructive cleanup op gebruikerswerk.

## Data en compatibiliteit

Legacy Arduino Preferences namespace `keypad`, key `pinCode` (plaintext in oude opslag). Nieuwe NVS-schema versioneren met eigen namespace en verifier; geen plaintext kopiëren naar git of logs. Kies voorkeur opnieuw PIN/provisioning op de nieuwe firmware; eventuele lokale migratie alleen opt-in, test atomische writes, verkeerde/lege waarden en recovery. Behoud oude gegevens voor rollback zolang veilig en geautoriseerd; wis pas na besluit en getest herstel. WiFi-credentials komen niet uit git; provision lokaal. Bewaar device identity waar nodig voor Homey/HA.

## Eerste flash en rollback

- Eerste Rust-flash via USB op testhardware, niet via bestaande ElegantOTA; partitietabel en bootloader kunnen verschillen.
- Maak eerst een minimale proof of concept en meet buildgrootte plus vrije heap. Bepaal haalbaarheid van twee OTA-appslots plus NVS voordat OTA-partities gekozen worden; niet aannemen dat iedere DevKit dezelfde flashgrootte heeft.
- Houd C++ bron, gepinde build/config en veilige backup beschikbaar. Bij fout tijdens migratie: productiealarm onafhankelijk gebruiken, ESP32 in lokale herstelmodus brengen, gecontroleerd originele firmware/partities terugzetten en configuratie/werking verifiëren.
- Geen secure-boot/eFuse/flash-encryption verandering voordat herstelpad aantoonbaar en goedgekeurd is.
- Voer OTA pas in als image-authenticiteit, partitiecompatibiliteit, afgebroken upload, self-test en rollback getest zijn.

## CI, release en operationeel beheer

Werk in kleine commits met testbewijs. Voeg Rust host fmt/clippy/tests en targetfirmware-build afzonderlijk toe; werkelijke toolchain pinnen. Bestaande C++ CI niet verwijderen voordat de rollbackstrategie is aanvaard. Geen productie-credentials in CI. Release-artifact met versie, build-ID, target, checksum en ondertekeningsinformatie. Volg [testplan](testing.md). Proefgebruik met aparte backend/testopstelling; niet twee backends tegelijk. Na minimaal 7 dagen representatieve stabiliteit en eigenaaracceptatie: release/merge bespreken. Rollbackprocedure blijft gedocumenteerd.

## Rollen ChatGPT / Codex via Pi Harness

- ChatGPT: architectuur, docs, code review, GitHub-commits en CI-analyse.
- Codex of andere lokale agent op Mac met toegang tot de ontwikkelomgeving: compileren, USB-flash, monitor, hardwaretests.
- Beide lezen AGENTS.md en documenteren testresultaten. GitHub is de gedeelde bron van waarheid, niet de chatgeschiedenis.
