# Hardware en GPIO

## Vastgesteld uit repository

Board: ESP32 DOIT DevKit V1 (`esp32doit-devkit-v1` in PlatformIO). LCD: Nokia 5110 / PCD8544 (84×48 pixels). Keypad: 4 rijen, 3 kolommen, layout 1–9, *, 0, #. Buzzer en drie status-LED's. De code kiest momenteel KEYPAD_2.

| Functie | GPIO |
|---|---:|
| LCD RST | 16 |
| LCD CE | 17 |
| LCD DC | 2 |
| LCD DIN/MOSI | 23 |
| LCD CLK | 18 |
| LCD backlight | 22 |
| Buzzer | 15 |
| Rood | 32 |
| Oranje | 4 |
| Groen | 5 |

| Matrix | KEYPAD_1 (membraan) | KEYPAD_2 (zwart) |
|---|---:|---:|
| R1 | 13 | 12 |
| R2 | 12 | 33 |
| R3 | 14 | 25 |
| R4 | 27 | 27 |
| C1 | 26 | 14 |
| C2 | 25 | 13 |
| C3 | 33 | 26 |

Bronnen: `src/main.cpp`, `src/config.h`, `src/LED.hpp`, `src/Backlight.hpp`, `src/StatusLEDs.hpp` op de baseline.

## Modus en LED-gedrag

| Alarmmodus | Code | Eufy-string | Label | LED |
|---|---:|---|---|---|
| Home | 0 | home | THUIS | Groen |
| Away | 1 | away | AFWEZIG | Rood |
| Sleep | 2 | custom_1 | SLAPEN | Rood |
| Alert | 3 | custom_2 | ALERT | Oranje |
| Schedule | 8 | schedule | SCHEMA | Oranje |
| Disarmed | 9 | disarmed | DISARMED | Groen |

Legacy: knipperen bij onbevestigde status (toggle elke 500 ms), constant bij bevestiging; contrast 60, backlight-helderheid 8/10, status-LED 7/10, backlight 60 s na laatste toetsactiviteit uit. De LED-implementatie schaalt helderheid 1–10 naar PWM 25–255 (8-bit).

Rust-voorstel: gebruik dezelfde kleur bij geverifieerde modus; pending/unknown/offline krijgt onderscheidende indicator en LCD-tekst. Geen groene indicator voor onbekende of niet-geverifieerde status. Behoud historie niet als actuele zekerheid. Nieuwe signaalpatronen fysiek testen en door eigenaar laten goedkeuren.

## Implementatie

- Twee expliciete hardwareprofielen, selecteerbaar bij provisioning/build; geen pinnen dupliceren.
- Matrix-scanning met debounce, veilige high-impedance/idle-configuratie en beleid voor meerdere gelijktijdige toetsen (weigeren bij ambiguïteit).
- PCD8544 driver via SPI (of gecontroleerd GPIO als nodig); bevestig klok, contrast, timing, clipping en glyphs.
- LEDC/PWM-resources voor drie LED's, backlight en buzzer reserveren; controleer timer/channel-conflicten (buzzer verandert frequentie, LED's niet).
- Monotone timers, geen blocking delay in toetsenloop. Begrensde sound feedback kan onafhankelijk afspelen.
- Bevestig fysieke polariteit, stroombegrenzing, voeding, keypadbedrading en type buzzer; deze volgen niet volledig uit software.

## Verificatie vóór flashing

ESP32 GPIO2, GPIO5, GPIO12 en GPIO15 zijn strapping-pins. Bestaande bedrading niet zomaar wijzigen; controleer boot met voeding, actieve toetsen en aangesloten periferie. Meet flashcapaciteit en identificeer board/module/revisie, partitie-indeling en beschikbare heap. Test eerst op spare board indien beschikbaar.

Referentie: [ESP-IDF GPIO](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/gpio.html).

Dit is een functioneel pinregister, geen elektrisch schema of vastgestelde fysieke printlayout.
