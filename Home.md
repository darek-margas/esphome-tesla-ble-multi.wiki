# esphome-tesla-ble-multi

Control and monitor one or more Teslas over Bluetooth from a single ESP32 running ESPHome: no Tesla account, no cloud, no app on a phone.

The [README](https://github.com/darek-margas/esphome-tesla-ble-multi#readme) is the reference for setup and configuration. This wiki explains **why it works the way it does** and **how to read what it does**: knowledge that came from real logs, and that is easy to lose from code alone.

## Pages

- **[How it works](How-it-works)**: turn-taking between cars, sessions kept across a hand-over, finding a car from its VIN, scanning, recovery from stuck links. Each with the problem that made it necessary.
- **[Reading the log](Reading-the-log)**: what the common messages mean, which ones are normal and which ones need attention.
- **[Placement and signal](Placement-and-signal)**: where to put the ESP32, what signal levels to expect, and when to use more than one.
- **[Build options](Build-options)**: what the component and our packages set in the ESP-IDF configuration (PEM for stored keys, fitting a 4 MB board), and what to copy into your own YAML.
- **[Memory](Memory)**: measuring the RAM that's really free, what freed it on a two-car classic ESP32, how many cars fit, and decoding a crash.

## In one paragraph

Each car's commands, sensors and session keys live on the ESP32 next to the cars. Home Assistant only sees finished entities over the ESPHome API, so the cars keep being polled while Home Assistant restarts. Several cars share one ESP32 by taking turns on the Bluetooth link. You set a car up with its VIN, then press **Find Car** and approve the key on the car's key card.

## Related

- Library: [darek-margas/tesla-ble](https://github.com/darek-margas/tesla-ble) ([wiki](https://github.com/darek-margas/tesla-ble/wiki)), the Tesla protocol, derived from yoziru/tesla-ble.
- Releases and changes: [CHANGELOG](https://github.com/darek-margas/esphome-tesla-ble-multi/blob/multicar-v2/CHANGELOG.md).
- Problems: open an issue using the **Problem report** form, with a log (see [Reading the log](Reading-the-log)).
