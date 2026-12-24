# Test- en acceptatieplan

Status: alle tests hieronder zijn **nog uit te voeren**. De C++-analyse is niet gelijk aan een build of hardwaretest. Noteer datum, commit, board/revisie, toolchain, backend/HA/Eufy-versie, waarneming en resultaat (PASS / FAIL / BLOCKED / NOT RUN) zonder PIN's of andere secrets.

## Automatische hosttests

| ID | Scenario | Acceptatie |
|---|---|---|
| U01 | Alle geldige commandos incl. PIN-only | Exact legacy syntax en juiste mode; 9 pas na goedkeuring |
| U02 | Verkeerde/lege/niet-numerieke PIN, malformed suffix, overflow, timeout | Geen alarmacties; input wissen |
| U03 | PIN change herhaaldelijk, write failure, corrupte opslag | Alleen succes bij correcte persist; fail-safe |
| U04 | Rate limit, reboot in lockout en recovery | Geen bypass, onafhankelijke herstelmogelijkheid |
| U05 | Startup zonder internet/broker | UNKNOWN/synchronizing, geen bevestigde HOME |
| U06 | Geldige aanvraag en transport-ACK | Pending; geen nieuwe bevestigde mode/succesgeluid |
| U07 | Verse matchende Eufy-observatie | Werkelijke status + eenmalige bevestiging |
| U08 | Timeout, stale, wrong session, duplicate, conflict | Geen false success/replay, resync indien vereist |
| U09 | Externe Eufy-mode change | Display volgt verse observatie zonder nieuwe trigger |
| U10 | Backendwissel met pending request | Afbreken; oude sessie ongeldig; nieuwe sync |
| U11 | Unknown mode/availability expiration | Niet groen of als disarmed tonen |
| U12 | Fake clock, timer-overflow/reboot, queue overflow | Deterministisch, bounded, safe error |

## Fysieke tests (op testboard, beide profielen indien beschikbaar)

| ID | Scenario | Acceptatie |
|---|---|---|
| H01 | Koude start + toetsen ingedrukt / randapparatuur aangesloten | Betrouwbare boot; geen ongevraagde acties |
| H02 | 12 toetsen, debounce, snelle invoer en multi-key/ghosting | Juiste invoer, ambiguïteit afgewezen |
| H03 | LCD contrast, 84×48 clipping, PIN mask en foutteksten | Leesbaar; geen PIN zichtbaar |
| H04 | Backlight bij toets, 60s timeout; LED-PWM/500ms legacy toggle | Vergelijkbaar met baseline; unknown/pending onderscheiden |
| H05 | Buzzer en LED-PWM tegelijkertijd | Geen channel/timer-conflict, input blijft reageren |
| H06 | USB herstart en power outage | Safe init; PIN/data correct; geen last-state als actuele zekerheid |
| H07 | Wifi outage, reconnect en snelle toetsen | UI blijft responsief, geen blokkade of replay |
| H08 | Verbonden vs TLS-handshake en OTA piekheap/stack | Geen OOM/crash; vastgelegde veiligheidsmarges |

## Backendtests

| ID | Scenario | Acceptatie |
|---|---|---|
| M01 | TLS correct / verkeerde certificaat of hostname | Alleen geldig certificaat; geen plaintext fallback |
| M02 | Per-device ACL en verkeerd topic | Onbevoegde writes/reads geweigerd |
| M03 | Broker/HA restart, discovery, LWT | Correct device + statusresync; geen duplicate entity |
| M04 | Stale retained status, duplicate QoS1 request, verlopen sessie | Geen onterechte bevestiging of fysieke replay |
| M05 | Eufy onbereikbaar terwijl broker online is | Expire/unknown; keypad niet als actuele zekerheid tonen |
| M06 | Alle zes Eufy-modi, ondersteunde delays en fysieke mode | Mapping per mode aantoonbaar; unsupported geweigerd |
| M07 | Eufy via onafhankelijke app wijzigen / optimistische HA update | Werkelijke mode volgen; optimistische update niet bevestigen |
| M08 | Request timeout/conflict met reeds veranderde Eufy-mode | Geen heruitvoering; actuele status resync |
| Y01 | Homey index, UDP pairing, master en typed actions/conditions | Exact vereiste wire fixtures en echte Homey pairing |
| Y02 | Bestaande Flows en status capability-update | Werking vergeleken, afwijking goedgekeurd |
| Y03 | Homey reconnect, restart, duplicate callback en triggerloop | Geen stale ACK of loop; gesynchroniseerd |
| Y04 | Legacy disabled, netwerkrestricties en geen GPIO RC | Alleen geselecteerde backend actief; ongeautoriseerde acties geweigerd |

Test Homey/HA eerst met fake Eufy of eigen testopstelling, daarna onder toezicht met toestemming voor werkelijke modewijzigingen. Verifieer fysieke mode onafhankelijk van een service-ACK. Niet testen door ongeautoriseerd een echt alarmsysteem uit te schakelen.

## Beheer/OTA en CI

| ID | Scenario | Acceptatie |
|---|---|---|
| A01 | Config provisioning en geheime waarden/logs | Geen secrets in repo, logs, MQTT, HTTP-response |
| A02 | Verkeerde auth, CSRF en te grote config request | Afwijzen, geen wijziging |
| A03 | Correct image, verkeerde target, damaged of unsigned image | Alleen geautoriseerde compatibele image |
| A04 | Afgebroken update / power loss / mislukte self-test | Boot oude gevalideerde slot of USB-recovery |
| A05 | Rollback naar C++ inclusief data | Werkende baseline op testhardware |
| C01 | Host fmt/clippy/tests en targetbuild | Pinned reproduceerbare build/test pass |
| C02 | Minimaal 7 dagen proefgebruik, reconnect-cycles, geheugenmeting | Geen crashes, onbedoelde acties, statusleugens of structurele heapdaling |

## Releasegate

Alle kritieke security/alarmlogica, supported hardware en actieve backendscenario's PASS. Ongeteste/unsupported functies expliciet disabled of gelabeld; owner review vereist voor afwijkingen en andere backend. Testbewijs in PR/release-notes, geen claims van certificering. Openstaande BLOCKED/FAIL op kritieke onderdelen blokkeren productie-ingebruikname.
