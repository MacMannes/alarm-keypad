# Hardware and GPIO

## Verified from the repository

Board: ESP32 DOIT DevKit V1 (`esp32doit-devkit-v1` in PlatformIO). LCD: Nokia 5110 / PCD8544 (84×48 pixels). Keypad: 4 rows, 3 columns, layout 1–9, *, 0, #. Buzzer and three status LEDs. The code currently selects KEYPAD_2.

| Function | GPIO |
|---|---:|
| LCD RST | 16 |
| LCD CE | 17 |
| LCD DC | 2 |
| LCD DIN/MOSI | 23 |
| LCD CLK | 18 |
| LCD backlight | 22 |
| Buzzer | 15 |
| Red | 32 |
| Orange | 4 |
| Green | 5 |

| Matrix | KEYPAD_1 (membrane) | KEYPAD_2 (black) |
|---|---:|---:|
| R1 | 13 | 12 |
| R2 | 12 | 33 |
| R3 | 14 | 25 |
| R4 | 27 | 27 |
| C1 | 26 | 14 |
| C2 | 25 | 13 |
| C3 | 33 | 26 |

Sources: `src/main.cpp`, `src/config.h`, `src/LED.hpp`, `src/Backlight.hpp`, `src/StatusLEDs.hpp` at baseline.

## Alarm modes and LED behavior

Existing display labels are intentionally preserved verbatim.

| Alarm mode | Code | Eufy string | Display label | LED |
|---|---:|---|---|---|
| Home | 0 | home | THUIS | Green |
| Away | 1 | away | AFWEZIG | Red |
| Sleep | 2 | custom_1 | SLAPEN | Red |
| Alert | 3 | custom_2 | ALERT | Orange |
| Schedule | 8 | schedule | SCHEMA | Orange |
| Disarmed | 9 | disarmed | DISARMED | Green |

Legacy: blink while status is unconfirmed (toggle every 500 ms), constant when confirmed; contrast 60, backlight brightness 8/10, status LED 7/10, backlight off 60 s after last key activity. LED implementation scales brightness 1–10 to PWM 25–255 (8-bit).

Rust proposal: use the same color for verified modes; pending/unknown/offline has a distinct indicator and LCD text. No green indicator for unknown or unverified state. Do not present history as current certainty. Physically test new signaling patterns and obtain owner approval.

## Implementation

- Two explicit hardware profiles, selectable during provisioning/build; no duplicate pin allocation.
- Matrix scanning with debounce, safe high-impedance/idle configuration and policy for simultaneous keys (reject ambiguity).
- PCD8544 driver via SPI (or controlled GPIO if necessary); verify clock, contrast, timing, clipping and glyphs.
- Allocate LEDC/PWM resources for three LEDs, backlight and buzzer; check timer/channel conflicts (buzzer changes frequency, LEDs do not).
- Monotonic timers, no blocking delay in keypad loop. Bounded sound feedback can play independently.
- Verify physical polarity, current limiting, supply, keypad wiring and buzzer type; software does not fully establish these.

## Verification before flashing

ESP32 GPIO2, GPIO5, GPIO12 and GPIO15 are strapping pins. Do not arbitrarily change existing wiring; check boot with power, active keys and attached peripherals. Measure flash capacity and identify board/module/revision, partition layout and available heap. Test on a spare board first if available.

Reference: [ESP-IDF GPIO](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/gpio.html).

This is a functional pin register, not an electrical schematic or verified physical PCB layout.
