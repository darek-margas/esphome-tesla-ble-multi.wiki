# Placement and signal

Bluetooth to a car in a garage or driveway is at the edge of what an ESP32 does comfortably. Placement matters more than any setting.

## What the numbers mean

Look at each car's **BLE RSSI**: the signal while it is connected. **BLE Advert RSSI** is the signal of its adverts.

| BLE RSSI | What to expect |
|---|---|
| −50 to −75 dBm | Everything first time, about 0.5 s per command. |
| −75 to −85 dBm | Works. Some commands take 1–2 s. |
| −85 to −90 dBm | Works, slowly. Occasional retries and slow sends, rare dropped links. |
| below −90 dBm | Unreliable: failed polls, damaged frames, sessions expiring. Move something. |

These come from a real two-car setup: one car at about −55 dBm, the other moved between −94 and −81 dBm.

## Practical tips

- **Line of sight to the car's centre (the B-pillar area) helps most.** Walls, the car body and metal doors cost a lot.
- **Height.** Mounting the ESP32 high in the garage usually beats a low shelf.
- **Turn the board.** On boards with a PCB antenna, the antenna end should point at the cars, not at the wall behind.
- **Avoid USB 3** cables and ports near the ESP32. They disturb 2.4 GHz.
- **Wi-Fi shares the radio.** A strong Wi-Fi signal to the ESP32 (−60 dBm or better) leaves more airtime for Bluetooth.

## Which ESP32

- Any supported board works. Turn-taking was built for the **classic ESP32**, which can't hold two Tesla links at once.
- Newer chips (S3, C3, C6, C5) are fine, and turn-taking costs them nothing.
- A board with an **external antenna** connector is the strongest option for a far car.
- **RAM sets the number of cars.** A classic ESP32 without PSRAM fits two cars once trimmed; for a third, use a second ESP32 or a board with PSRAM. See [Memory](Memory).

## More than one ESP32

- If your cars park in different places (garage and street, say), use one ESP32 per place, each set up with the cars that park there.
- Each ESP32 has its own key per car: pair each once.
- One car can be configured on two ESP32s. Each then has its own key and session, so they don't disturb each other's counters, but nothing coordinates when each connects. Prefer one ESP32 per car where possible.

## Compared with Bluetooth proxies

The Home Assistant integration `ha-tesla-ble` uses Home Assistant's Bluetooth, through a local adapter or ESPHome proxies.
- **It suits** a single car, or cars near the Home Assistant machine with a good USB adapter.
- **This project suits:**
  - several cars near one spot, where turn-taking matters;
  - cars far from the Home Assistant machine;
  - setups that should keep working while Home Assistant restarts.
