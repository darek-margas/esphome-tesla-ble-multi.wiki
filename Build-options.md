# Build options

What the component sets in the ESP-IDF configuration, what our board configs change, and what to copy into your own YAML.

## Set by the component (nothing to do)

| Option | Why |
|---|---|
| `CONFIG_BT_GATTC_CACHE_NVS_FLASH` | Caches each car's Bluetooth service table, so a reconnect after a hand-over skips service discovery. |
| `CONFIG_BT_LOG_HCI_TRACE_LEVEL_ERROR` | Stops every planned hand-over logging Bluetooth HCI warnings. |
| `CONFIG_BT_LOG_BTM_TRACE_LEVEL_ERROR` | Stops every hand-over logging `BT_BTM: Deleting unpaired device`. Harmless: Teslas never bond over Bluetooth; the car pairing is the key stored on the ESP32. |
| `CONFIG_MBEDTLS_PEM_WRITE_C`, `CONFIG_MBEDTLS_PEM_PARSE_C` | Each car's private key is stored as PEM text. ESPHome 2026.10 builds Mbed TLS without PEM, which breaks the build. Worse, without PEM **reading** the stored key couldn't be loaded at boot, so a new key would be made and every car would need pairing again. |

## Fitting a 4 MB board

A 4 MB chip leaves 1.75 MB for each of the two OTA slots. With ESPHome 2026.10 the M5Stack NanoC6 firmware outgrew that by 3.5 KB.

- **Optimizing for size doesn't help:** ESPHome already builds for size (`esp32: framework: advanced: compiler_optimization`, default `SIZE`) and sets the compiler flags itself, overriding anything under `sdkconfig_options`. Don't add `CONFIG_COMPILER_OPTIMIZATION_*` lines; they do nothing.
- **Bigger partitions aren't an option:** a new partition layout can't be installed over the air. Every device would need flashing over USB.
- **What we do:** the NanoC6 board config leaves out the captive portal (`captive_portal: !remove`), which brings a whole web server. The fallback hotspot still comes up when Wi-Fi fails, and the ESPHome API and OTA answer on it. First-time Wi-Fi setup is over USB (Improv).

If your own YAML for a 4 MB board stops with `All app partitions are too small`, delete its `captive_portal:` line. The generic ESP32 config is 4 MB too but still fits (its Xtensa code is smaller than the C6 RISC-V code), so it and the 8 MB boards keep the captive portal.

## Memory (RAM)

Running short of RAM is a different problem from fitting in flash: see [Memory](Memory) for the Wi-Fi buffer options and what else frees RAM.

## ESPHome's suggestions you may see

- `Set flash_chip: generic under esp32 > framework > advanced to save IRAM` and `Bootloader supports SRAM1 as IRAM (+40KB)`: optional ESPHome tips about memory. The firmware works without them. Only consider them if a future build runs short of IRAM.
- `tesla_ble_vehicle took a long time for an operation (~450 ms)`: the key exchange when a session starts. Expected; see [Reading the log](Reading-the-log).
