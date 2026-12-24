# C++-baseline en bevindingen

Bron: [commit 4ec2336](https://github.com/MacMannes/homey-alarm-keypad/commit/4ec23361192ada3f129271365286e781ea89209a). 29 bestanden, inclusief meegeleverde Homeyduino-code, buildconfiguratie en documentatie. Statische analyse; geen reproduceerde runtimefouten.

## Functies en evidentie

| Onderdeel | Bron | Bestaand gedrag |
|---|---|---|
| Applicatie | [main.cpp](https://github.com/MacMannes/homey-alarm-keypad/blob/4ec2336/src/main.cpp) | Toetsen, PIN, commando's, display, Homey en HTTP |
| Staten | [States.h](https://github.com/MacMannes/homey-alarm-keypad/blob/4ec2336/src/States.h), [AlarmState.hpp](https://github.com/MacMannes/homey-alarm-keypad/blob/4ec2336/src/AlarmState.hpp) | Dubbele mode-definities |
| LED | StatusLEDs.hpp, LED.hpp | PWM, 500 ms toggles tijdens onbevestigde status |
| Backlight | Backlight.hpp | Start uit, aan bij toets, 60 s timeout |
| Wifi | WifiService.hpp | Verbinden tijdens boot; applicatie wacht op WiFi |
| Homey | lib/homey/Homey.cpp, Homey.h | Homeyduino 1.0.2; UDP/HTTP, lokale callback-interface |
| Config | config.h, wifi_config.h (genegeerd) | KEYPAD_2 actief; credentials compile-time buiten git |
| HTTP/OTA | main.cpp, platformio.ini | Tekstpagina met builddatum en uptime, ElegantOTA; geen volledige configuratie-UI |
| CI | .github/workflows/ci.yaml | PlatformIO-build bij push, testmap alleen README |
| Audio | tones.h, easteregg.hpp | Toets- en feedbackgeluiden en optionele muzikale easter egg |

## Legacy-bediening (behouden waar veilig)

Formaat: `<PIN>*<commando>#`; alleen PIN gevolgd door # kiest HOME. Voor PIN-wijziging: `<oude PIN>*99*<nieuwe PIN>#` (geen echte PIN opnemen).

| Code | Functie | Baseline |
|---|---|---|
| 0 | HOME | Standaardactie; niet hetzelfde als DISARMED |
| 1 | AWAY | Aanwezig |
| 2 | SLEEP | Aanwezig |
| 3 | ALERT | Aanwezig |
| 8 | SCHEDULE | Aanwezig |
| 9 | DISARMED | Constante bestaat; geen command handler/trigger |
| 77 | IP/buildinformatie | Aanwezig; blokkeert ca. 5 seconden |
| 88 | Herstart | Aanwezig |
| 99 | PIN wijzigen | Aanwezig; opslag/validatie verbeteren |
| 1990 | Easter egg | Optioneel; geen reconstructie van muzikale inhoud |

Rust moet invoer met ontbrekende, lege, extra, onbekende of niet-numerieke velden afwijzen, behalve de bewust behouden PIN-only HOME-syntax. Code 9 alleen activeren na bevestigde mapping en expliciete goedkeuring.

## Bevindingen en gevolgen

| ID | Bevinding | Ernst | Ontwerpmaatregel |
|---|---|---|---|
| B01 | PIN en afzonderlijke toetsen belanden in serial logs | Hoog | Geen geheimen of toetsen loggen |
| B02 | Vaste initiële PIN, geen rate limit en onvoldoende strikte parsing | Hoog | Provisioning, bounded input, persisted lockout |
| B03 | `changeAlarmState()` toont de aanvraag voordat Eufy bevestigt; succesgeluid voortijdig | Hoog | Gescheiden verified state en pending request |
| B04 | `state` start als HOME; onbekende waarden kunnen groene LED opleveren | Hoog | Unknown/synchronizing, nooit groen bij onbekend |
| B05 | Geen expliciete confirmatietimeout, trigger-resultaat niet gebruikt; Homey-ack zonder requestcorrelatie | Hoog | Timeout, freshness, match en gecontroleerde resync |
| B06 | Legacy Homeyduino heeft geen ingebouwde transportauthenticatie; OTA geen expliciete auth in applicatie | Hoog | Opt-in en isolatie; beveiligde OTA |
| B07 | Wifi wacht onbeperkt bij boot; geen expliciete reconnect-state machine | Gemiddeld | Onafhankelijke hardwareloop en backoff |
| B08 | Preferences wordt na PIN-save afgesloten en niet opnieuw geopend vóór tweede wijziging | Gemiddeld | Verifieer write/resultaat; test herhaalde wijzigingen |
| B09 | Bufferlengte en input-timeout niet begrensd | Gemiddeld | Bounded buffer, monotone timer, clear/reset |
| B10 | DISARMED-code bestaat maar niet volledig gekoppeld | Gemiddeld | Mapping/compatibiliteit testen; niet stil activeren |
| B11 | Homey capability state-update zonder expliciete registratie | Gemiddeld | Fixture/Flow-test; registratiewijziging expliciet beoordelen |
| B12 | Geen unit tests; C++ buildworkflow aanwezig | Gemiddeld | Hosttests, ESP32-build, HIL/testmatrix |

De ernst betreft het ontwerp van een alarmbedieningsapparaat, niet een bevestigde aanval of incidenteel defect. Publiceer geen operationele secrets; bestaande C++-versie blijft bruikbaar als functionele referentie.
