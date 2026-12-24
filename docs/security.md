# Beveiligingsontwerp en dreigingsmodel

Status: ontwerp; geen beveiligingstest uitgevoerd. Dit is een aanvullend bedieningsapparaat, geen gecertificeerde alarmcentrale. Het bestaande Eufy-alarm moet onafhankelijk blijven werken.

## Dreigingen en resultaten

| Dreiging | Controle | Veilig gedrag bij fout |
|---|---|---|
| PIN raden / observeren | Masking, strikte invoer, rate limit, bounded buffer, geen logging | Geen opdracht |
| Toegang tot netwerk | TLS, brokercredentials, ACL, netwerksegmentatie | Niet verbinden / geen opdracht |
| Vervalste/stale status | Authority, sync, sessie, lease, werkelijke observatie | UNKNOWN/OFFLINE |
| Replay of dubbel commando | IDs, sessies, deadline, dedup, geen retained request | Geen nieuwe uitvoering |
| Homey legacy HTTP | Opt-in en lokaal beperkte peer/pairing | Geen legacy-listener in MQTT-modus |
| Onbevoegde config/firmware | Geauthenticeerde provisioning, update-verificatie, rollback | Weiger wijziging |
| Stroomuitval, reboot, corrupt NVS | Versioned atomic opslag, safe defaults, recovery | Geen universele PIN / geen ongeverifieerde status |
| Fysieke toegang tot ESP32 | Dreigingsmodel en optionele NVS-encryption, secure boot/flash-encryption na onderzoek | Keypad niet als tamper-proof beschouwen |

## PIN-beleid (voorstel, eigenaar beslist)

- Eerste provisioning vereist een gebruikersgekozen PIN in een lokale, geautoriseerde setup; geen vaste standaard. Invoer uitsluitend ASCII-cijfers en een expliciet gekozen lengtebereik (voorstel 4–8 met voorkeur voor langere PIN; behoud bestaande lengte bij gecontroleerde migratie indien verantwoord).
- Gebruik een random salt en passende, onderhouden verifier/KDF; time/memory budget op hardware meten. Korte PIN's hebben weinig entropie; een hash alleen beschermt niet tegen offline gokken. Overweeg apparaatgebonden secret en NVS-encryption na threat/recovery-onderzoek. Geen zelfontworpen cryptografie.
- Vergelijk verifier met geschikte constant-time methode, begrens pogingen, wipe/geen onnodige plaintext kopieën. Geen PIN, verifier, individuele toets of PIN-wijzigingsgegevens loggen.
- Voorstel: na 5 mislukte pogingen oplopende tijdelijke wachttijd, maximum en recovery expliciet vaststellen. Persist counters/lockout op verantwoorde wijze (flashwear en stroomuitval meenemen); bij reboot mag lockout niet verdwijnen. Als klok niet beschikbaar: conservatieve herstelprocedure; geen lockout-bypass. Bewaar onafhankelijke toegang via Eufy-app/fysieke alarmcentrale.
- Invoer na inactivity wissen (voorstel 30 s), maximale buffer afgeleid van PIN/command syntax; overflow/invalid input wist de hele aanvraag. PIN-wijziging valideert oude én nieuwe PIN en bevestigt uitsluitend na geslaagde write/readback. Geen success bij fout.
- Recovery alleen na fysieke/geautoriseerde provisioning, geen hardcoded master PIN of verborgen bypass.

## Netwerk en configuratie

- Bij voorkeur lokaal netwerk. MQTT via TLS, servercertificaat en hostname check, veilige klok, unieke credentials, beperkte ACL. Geen anoniem toegang, geen internet port-forward.
- Config page alleen wanneer expliciet ingeschakeld, tijdgebonden of lokaal fysiek geactiveerd; geauthenticeerde sessie, CSRF bescherming voor mutaties, requestlimieten, geen secrets teruggeven. TLS waar technisch haalbaar; anders veilige, fysieke USB-provisioning als eerste versie. Diagnostiek beperkt tot niet-geheime gegevens.
- HA bridge valideert alle messages, koppelt alleen overeengekomen modes aan toegestane Eufy-entity. Niets direct uit onbehandelde payload als service/target gebruiken.
- Homeyduino: legacy HTTP zonder sterke auth; gescheiden lokale peers en bewust opt-in. Compatibiliteit is niet hetzelfde als veiligheid; indien netwerkisolatie niet aantoonbaar is, legacy-modus niet voor productie activeren.

## Flash, OTA en geheimen

NVS is op zichzelf geen encryptie. Onderzoek NVS-encryption (anders dan algemene flash-encryption), secure boot en flash encryption aan de hand van board, revisie, recovery en eigenaar-toestemming. Geen eFuse programmeren of onomkeerbare wijzigingen tijdens proof of concept.

Firmware-update: geautoriseerde bron, image-integriteitscontrole en cryptografische authenticiteit (bijv. ondertekende image/manifest met veilige sleutelopslag); correcte board/partitie/versie; voorkomen dat verkeerde of beschadigde image boot. A/B rollback indien ruimte, beperkte boot self-test (I/O, storage, state init; netwerkstoring mag niet oneindig rollback veroorzaken), pas mark-valid na voldoende lokale checks; demonstratie USB-recovery.

Geen secrets in git, issues, CI-log, buildartefacten, documentatie of screenshots. Werkelijke provisioningdata buiten versiebeheer. Bescherm eventuele flashbackup als secret, omdat die credentials en PIN-informatie kan bevatten.

Referenties: [ESP-IDF OTA](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/ota.html), [Flash Encryption](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/security/flash-encryption.html).
