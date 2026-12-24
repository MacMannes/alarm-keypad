# Third-party notices and license policy

## Project license and scope

Alarm Keypad is developed as open-source firmware under **GPL-3.0-only** for the project as a combined work, subject to the applicable licenses and terms of separately licensed third-party components. See [LICENSE.md](LICENSE.md) for the unmodified GNU GPL version 3 text.

The original project-specific code was published under the MIT License, Copyright (c) 2025 André Mathlener. The original notice is preserved verbatim in [LICENSE-MIT.md](LICENSE-MIT.md). This license clarification does not revoke the existing MIT grant for the code originally offered under MIT. It does not purport to relicense another copyright holder's code or assets.

The legacy C++ firmware includes GPL-covered components and links additional third-party libraries, including ElegantOTA (AGPL-3.0). The additional GNU AGPL network-interaction terms may apply to the combined legacy firmware under the GPL/AGPL section 13 combination provisions. The root GPL text alone is not a complete license statement for that firmware. Keep all component licenses and satisfy their applicable conditions before distributing source or binaries. This notice is a preliminary inventory, not evidence that every distribution obligation has been satisfied.

The planned Rust firmware will use the project GPL-3.0-only license and replace ElegantOTA with ESP-IDF OTA functionality. Do not copy third-party code or assume that a translation changes its license. Review licenses of actual Rust dependencies, including transitive dependencies, before release.

## Vendored Homeyduino library

- Location: `lib/homey/`.
- Upstream: [athombv/homey-arduino-library](https://github.com/athombv/homey-arduino-library); see [its GPL license](https://github.com/athombv/homey-arduino-library/blob/master/LICENSE).
- The [Homeyduino project credits](https://github.com/athombv/com.athom.homeyduino#license-and-credits) identify Renze Nicolai as the developer and Athom B.V. as copyright holder (2017); Homey and Homeyduino are trademarks of Athom B.V.
- License: GNU GPL version 3 as declared upstream; the library's original license text is included in [lib/homey/LICENSE](lib/homey/LICENSE).
- The vendored header reports protocol/library version 1.0.2. Exact upstream revision and all historical modifications have not yet been established. The baseline containing the vendored code is [4ec2336](https://github.com/MacMannes/homey-alarm-keypad/commit/4ec23361192ada3f129271365286e781ea89209a).
- This documentation change restores the license text and attribution; it does not change library code. Before publishing a modified version, identify changes and dates and include required notices.

## Legacy dependency inventory

`platformio.ini` specifies version ranges, not a fully locked dependency graph. The versions below are the declared lower bounds or upstream reference versions. The actual resolved packages, copyright notices and transitives must be inspected for every release.

| Component | Declared version | Upstream license evidence |
|---|---|---|
| Homeyduino | vendored, 1.0.2 in header | [GPL v3](https://github.com/athombv/homey-arduino-library/blob/master/LICENSE) |
| Arduino ESP32 framework | selected by PlatformIO espressif32; not pinned | [LGPL v2.1 framework license](https://github.com/espressif/arduino-esp32/blob/master/LICENSE.md); actual framework and bundled components may have additional terms |
| Keypad | ^3.1.1 | [GPL v3 at 3.1.1](https://github.com/Chris--A/Keypad/blob/3.1.1/LICENSE) |
| Adafruit PCD8544 Nokia 5110 LCD library | ^2.0.3 | [BSD license at 2.0.3](https://github.com/adafruit/Adafruit-PCD8544-Nokia-5110-LCD-library/blob/2.0.3/license.txt), plus upstream attribution requirements |
| AsyncTCP | ^3.4.0 | [LGPL v3 at v3.4.0](https://github.com/ESP32Async/AsyncTCP/blob/v3.4.0/LICENSE) |
| ESPAsyncWebServer | ^3.7.7 | [LGPL v3 at v3.7.7](https://github.com/ESP32Async/ESPAsyncWebServer/blob/v3.7.7/LICENSE) |
| ElegantOTA | ^3.1.7 | [AGPL v3 at 3.1.7](https://github.com/ayushsharma82/ElegantOTA/blob/3.1.7/LICENSE) |

Reference copies of upstream license texts are in [licenses/](licenses/). These do not replace the exact attribution, source and license requirements of the resolved components. In particular, see [AGPL v3](licenses/AGPL-3.0.txt) section 13 and [GPL v3](LICENSE.md) section 13 for the combination provisions, as well as [LGPL v3](licenses/LGPL-3.0.txt), [LGPL v2.1](licenses/LGPL-2.1.txt), and [Adafruit's BSD notice](licenses/Adafruit-PCD8544-BSD.txt). Adafruit PCD8544 also depends on Adafruit GFX and BusIO; they and remaining transitives are not yet audited.

## Legacy musical easter egg

`src/easteregg.hpp` attributes the implementation to pdxiv and links to [the upstream Arduino example](https://github.com/pdxiv/monkey-island-pc-speaker-theme-on-arduino). The licensing of the code and the rights to the underlying musical work are separate. No rights clearance for that material has been established. The root software license does not grant those rights. Do not include or reproduce the easter egg in a new distributed firmware or Rust implementation unless the necessary rights are explicitly confirmed. Remove or disable it from new release artifacts if clearance is unavailable. Existing firmware source is unchanged in this documentation commit.

## New Rust firmware and dependencies

The proposed ESP-IDF Rust bindings are available from [esp-rs/esp-idf](https://github.com/esp-rs/esp-idf) and historically use MIT or Apache-2.0 licensing; verify the exact selected versions, ESP-IDF components and all other resolved dependencies. The Rust firmware has not yet been built.

Before any release:

- [ ] Record exact resolved dependency versions, license expressions and copyright notices, including transitive dependencies, generated/embedded assets and ESP-IDF/Arduino components where applicable.
- [ ] Add an automated Rust dependency license check to CI (e.g. cargo-deny after the workspace exists). Investigate every unknown or incompatible license; do not silently allow it.
- [ ] For distributed firmware, provide applicable license notices and corresponding source, build/installation materials and any required source offer or network-source access, according to the actual combined work and licenses.
- [ ] Verify modifications and provenance of vendored code; retain applicable notices.
- [ ] Resolve musical asset rights or omit the affected material from new release artifacts.
- [ ] Review the final license set before publishing or distributing any firmware.

No firmware build, release, dependency upgrade, code modification or legal certification is part of this license documentation change.
