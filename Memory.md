# Memory

A classic ESP32 without PSRAM has little RAM for this much work: Wi-Fi, the Bluetooth stack, the ESPHome API, and every car's entities and sessions. With two cars it can run short. This page shows how to measure it, what we found on a real device, and what frees memory.

## The crash this came from

A Shelly Plus 1 (classic ESP32, no PSRAM) running two cars rebooted with `Reason: Abort`. Decoded, the backtrace was:

- `TeslaBLEVehicle::poll_vcsec_` asked the library for a VCSEC status request,
- the library allocated a **741-byte** buffer for it,
- `operator new` failed and, as ESP-IDF builds have C++ exceptions off, the firmware aborted.

So the poll wasn't the cause. Memory was nearly gone, and the poll was simply the next thing that asked for some.

## "Heap Free" overstates usable memory

ESPHome's `debug` sensors **Heap Free** and **Heap Largest Free Block** count all internal RAM. On the classic ESP32 that includes about 62 KB of IRAM that only takes 32-bit-aligned data. Ordinary allocations (`new`, `malloc`, `std::vector`), which the component, the library and ESPHome use, can't go there.

On the Shelly, at the same moment:

| Measure | Value |
|---|---|
| debug **Heap Free** | ~87 KB |
| Memory ordinary allocations can use | **~24 KB** |
| Its largest free piece | 15–18 KB |

The sensor looked comfortable, but a spike of about 20 KB was enough to crash it.

## Measuring it properly

Add a sensor for the **lowest** usable memory since boot. It also catches spikes shorter than its update interval:

```yaml
sensor:
  - platform: template
    name: "Heap Minimum Free"
    entity_category: diagnostic
    unit_of_measurement: B
    accuracy_decimals: 0
    update_interval: 60s
    lambda: return heap_caps_get_minimum_free_size(MALLOC_CAP_8BIT);
```

To see **what** uses the memory, add a watcher. It logs a warning, at most once a second, while usable memory is below a threshold. The lines just before each warning show what the device was doing:

```yaml
interval:
  - interval: 20ms
    then:
      - lambda: |-
          static uint32_t last = 0;
          size_t f = heap_caps_get_free_size(MALLOC_CAP_8BIT);
          if (f < 15000 && millis() - last > 1000) {
            last = millis();
            ESP_LOGW("heap", "Low heap: %u B free, largest block %u B", (unsigned) f,
                     (unsigned) heap_caps_get_largest_free_block(MALLOC_CAP_8BIT));
          }
```

What it showed on the Shelly with two cars:

- **The first minute after boot is the tightest.** The API sends the initial state of every entity, both cars get their first turn, and with `wake_on_boot` they're woken and sessions are set up. The lowest point was 10–18 KB.
- **Every car connection costs 2–7 KB** for a moment, right at `Connection established - polling VCSEC`.
- **No leak.** Over 10 days the numbers stayed flat apart from those spikes.

## What freed memory

Measured on the same Shelly Plus 1, two cars:

| Change | Effect |
|---|---|
| No `web_server`, no `captive_portal` | together with the line below: lowest point 10–18 KB → 25–33 KB; Heap Free ~87 KB → ~102 KB |
| Fewer Wi-Fi receive buffers: `CONFIG_ESP_WIFI_STATIC_RX_BUFFER_NUM: "6"` (default 10, ~1.6 KB each, always held), `CONFIG_ESP_WIFI_DYNAMIC_RX_BUFFER_NUM: "16"` (default 32) | (included above) |
| `exclude_entities` for entities you don't use | 22 entities (11 per car) freed **about 10 KB**: roughly 400 B per entity, counting its name, state, callbacks and API bookkeeping |
| No fallback Wi-Fi hotspot (`wifi: ap: !remove`) once the captive portal is gone | small; it also silences ESPHome's "AP is configured but neither captive_portal nor web_server" warning |

When `web_server` and `captive_portal` come from a shared package, remove them per device. The web server's OTA entry needs an `id` in the package so it can be removed too:

```yaml
# shared package
ota:
  - platform: esphome
  - platform: web_server
    id: ota_web_server

# the Tesla device
web_server: !remove
captive_portal: !remove
ota:
  - id: !remove ota_web_server
wifi:
  ap: !remove
```

What it costs: no web page on the device and no fallback hotspot. Normal OTA from ESPHome or Home Assistant still works. If Wi-Fi is lost, the device reboots after `reboot_timeout`, and USB is the last resort.

The Wi-Fi buffer options do take effect. ESPHome only sets them itself in high-performance networking mode, which isn't used here. That's unlike `CONFIG_COMPILER_OPTIMIZATION_*`, which ESPHome always overrides (see [Build options](Build-options)).

Things that were not worth it:
- **Syslog:** keep it. It costs a little per log line, but it's the only log that survives a crash.
- **Time, Wi-Fi signal, uptime, restart button:** almost nothing.

## How many cars per ESP32

- **Classic ESP32 without PSRAM:** two cars fit once trimmed as above. On the Shelly that left Heap Free at about 110 KB and, at the lowest point after boot, 25–33 KB of usable memory. The low point varies from boot to boot with timing: it's lowest when a car's session setup coincides with the API sending every entity's state.
- **A third car doesn't fit there.** At about 400 B per entity, a car's ~110 entities alone need around 40 KB, before its sessions and Bluetooth client. Use a second ESP32 (see [Placement and signal](Placement-and-signal)).
- **Boards with PSRAM** (e.g. ESP32-S3 with 8 MB PSRAM) don't have this problem. ESPHome can put the Bluetooth stack's memory in PSRAM (`esp32_ble: use_psram: true`).

## If it crashes anyway

- ESPHome 2026.10 reports a crash on the next boot: `CRASH DETECTED ON PREVIOUS BOOT`, with the reason and backtrace addresses.
- The addresses only mean something together with that exact build's `firmware.elf`. With ESPHome 2026.10 it's at `.esphome/build/<name>/build/firmware.elf`. Every compile overwrites it, so copy it before building again.
- If the line says `Captured by a different firmware build`, the crash happened on the firmware before your last update. A rebuild of the same YAML with the same ESPHome, component and library versions usually reproduces that ELF.
- Decode it with `xtensa-esp32-elf-addr2line -pfiaC -e firmware.elf <addresses>` (the toolchain ESPHome downloads includes it). For RISC-V chips (C3, C6, C5) use `riscv32-esp-elf-addr2line`.
- If the decoded backtrace shows `operator new` → `abort`, memory ran out. Measure as above.
