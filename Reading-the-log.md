# Reading the log

Each line about a car starts with its name, for example `[Bluey]`. A log of a few minutes, or better an hour, shows far more than a single error line. Attach one to problem reports.

## Normal: nothing to do

| Message | Meaning |
|---|---|
| `[A] Yielding BLE link to the next car` / `[B] BLE turn starts` | A hand-over. Dozens per hour with two cars. |
| `Connecting` … `Connection open` … `Connection established - polling VCSEC` | A car's turn begins. |
| `[Car] Car woke up - reading its state once` | The car was asleep and is now awake; one full read-out follows. |
| `Command completed successfully in 500 ms` | Normal timing. 1–2 s on a weak link. |
| `tesla_ble_vehicle took a long time for an operation (380 ms)` | ESPHome's note when the session crypto runs. Harmless. |
| `Session updated for DOMAIN_INFOTAINMENT` | A session was set up, after a boot or a real disconnect. |
| `TX msg #N sent in 1600 ms … expect a duplicate request` | A weak link sent slowly. The duplicate is skipped. |
| `ESP_GATTC_OPEN_EVT in DISCONNECTING state (status=133)` | The Bluetooth stack gave up a connection after 20 s by itself. The next try usually works. |

## Weak signal: improve placement

| Message | Meaning |
|---|---|
| `BLE RSSI >> -88 dBm` (or lower) | That car's link is at the edge of range. See [Placement and signal](Placement-and-signal). |
| `Max retries exceeded for command: … Poll` | Replies didn't arrive. Common below about −88 dBm. |
| `Invalid message length …, attempting buffer recovery` | Damaged frames on a weak link. Recovered automatically. |
| `cfg_mtu failed, mtu 23, status 133` then `BLE disconnected` | The link dropped right after opening. Signal. |
| `[Car] Not reachable during its BLE turn - next try in N s` | No connection within the turn. The car backs off, then tries again. |

## Needs attention

| Message | Meaning |
|---|---|
| `BLE link did not close within 30 s` / `Restarting the BLE stack` | The stuck-link safety net acted. Rare is fine; frequent means send a log. |
| `pausing restarts for 30 min` | The radio stays wedged. Send a log. |
| `TX queue full … refused` | Sending stalled for a long time. Send a log. |
| `Session info status not OK … KEY_NOT_ON_WHITELIST` | The car doesn't know this ESP32's key: pair it (**Pair** button, then key card). |
| `CRASH DETECTED ON PREVIOUS BOOT` / `Reason: Abort` | The previous run crashed. Keep that build's `firmware.elf` and decode the backtrace; see [Memory](Memory). |
| `Not found within 120 s - check the VIN, or press Find Car with the car nearby` | The search didn't see the car. Check the VIN, or bring the car closer. |

## Turning up detail

- The ESPHome logger level controls both the component and the library. The library's level is set at build time, so messages above the configured level take no flash.
- For a problem report, `DEBUG` shows hand-overs, session renewals (`Renewed … Session Info Request`) and skipped resends.
