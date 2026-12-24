# Alarm Keypad

This is a work in progress.

The existing ESP32 alarm keypad integrates with Homey. The Rust migration on the `rust` branch adds planned Home Assistant (MQTT) support alongside Homeyduino compatibility.

## WiFi Config

To compile this project, create a file named `wifi_config.h` in the `src` folder with this content:

```c
#ifndef WIFI_CONFIG_H
#define WIFI_CONFIG_H

#define WIFI_SSID "YourWiFiSSID"
#define WIFI_PASSWORD "YourWiFiPassword"

#endif
```

## Compile and Upload to ESP32

To compile and upload the code to the ESP32, you can use the PlatformIO command line interface. Make
sure you have PlatformIO installed and then run the following command in the root directory of your
project:

```bash
pio run -t upload && pio device monitor
```

## Use in Neovim

In order to use this project in Neovim, you will have to create the file `compile_commands.json`
file by running the following command:

```bash
pio run -t compiledb
```

## License

The project is licensed under [GNU GPL version 3](LICENSE.md) (GPL-3.0-only). The original MIT notice is preserved in [LICENSE-MIT.md](LICENSE-MIT.md). The legacy C++ firmware uses separately licensed third-party components, including ElegantOTA under AGPL-3.0. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for component licenses, attribution, open audit items and release conditions.
