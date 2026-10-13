# How it works

Every behaviour below exists because a log showed a problem without it. Knowing the reason helps when you change something.

## One Bluetooth link at a time: cars take turns

**Problem.** On the classic ESP32, two Tesla connections at once starve each other. The first-opened link stops being served and times out, whichever car holds it. Each car alone is reliable.

**Design.**
- Only one car is connected at a time. The car whose turn it is may connect.
- When another car has work waiting, the current one hands over once it has gone quiet:
  - it keeps the turn for at least 2 s after its link is ready;
  - it yields after 1 s without traffic;
  - it is never held for more than 60 s while another car waits.
- A car that can't connect within 30 s loses its turn.
- With one car configured, nobody else ever waits, so it keeps its link.

**"Quiet" means really done.**
- The car isn't quiet while it still has commands in flight, a poll batch running, data to send, or a command **waiting for the car's reply**.
- The last one was added after a log showed a weak-signal car losing a VCSEC poll at hand-over.
- The 60 s limit still applies, so a struggling car can't hold the other one up for long.

The logic is in `link_scheduler.h`, with unit tests in `tests/test_link_scheduler.cpp`.

## Sessions are kept across a hand-over

**Problem.** Setting up the Tesla sessions (security and infotainment) takes seconds. Doing it on every turn wasted most of each turn.

**Design.**
- When a car hands over on purpose, its library stays logically "connected", so its sessions survive until its next turn.
- Reconnecting then takes about 0.3 s instead of about 3 s.
- Only a *real* link loss (the car went away, status 133) resets the sessions.

## Finding a car from its VIN

**Problem.** Copying a car's Bluetooth MAC into YAML needs a scanner app, and iOS apps can't show it.

**Design.**
- A Tesla's advert name is derived from its VIN:
  - `S` + 16 hex characters + `C`;
  - on cars from 2023 on, `Tesla <last 6 of VIN>`.
- **Find Car**, and a search at boot when there is no MAC, listens for that name and saves the MAC on the ESP32.
- Only the **centre** beacon (`…C`) is taken. The car also has rear and side beacons with their own MACs, and Tesla's own tools connect to the centre one.
- The name is only sent in the **scan response**, so the scanner runs **actively** during a search (2 minutes) and passively the rest of the time.
- Active scanning adds radio traffic on the same ESP32 that holds a car's link, which hurts a weak link.

## Recovering a stuck link

**Problem.** Rarely, a connection that is opening or closing never finishes. The other car then waits forever, or the scanner stays stopped.

**Design.**
- A link that hasn't closed 30 s after its turn ended is logged, and the Bluetooth stack is switched off and on.
- A scanner stopped for over a minute while a client is connecting or disconnecting gets the same treatment.
- ESPHome then settles every client itself, and nothing from the old stack can arrive late.
- After 3 restarts in 10 minutes, restarts pause for 30 minutes, so a radio that stays wedged isn't torn down every couple of minutes.
- In practice the Bluetooth stack usually ends a stuck connection by itself after about 20 s (`status=133`), so this is a safety net.

## Bounded sending

**Problem.** While a link stalls, the library keeps resending. Those resends used to queue in RAM until the link dropped.

**Design.**
- A resend that would wait behind an unsent copy of itself is skipped; the car gets the first copy anyway.
- The queue holds at most 256 fragments.
- A message that doesn't fit is refused whole, never sent in part.

## Wake and sleep

- VCSEC, the car's security controller, is always safe to poll. It never wakes the car, and it reports whether the car is asleep.
- Until the first VCSEC reply after a boot or reconnect, the sleep state is **unknown**, and it counts as **asleep**:
  - **Wake** sends the real wake action;
  - polling never wakes the car by accident.
- An infotainment command for a sleeping car wakes it, waits 8 s for infotainment to come up, then sends the command.

## Controls that show your request at once

- The climate entity, and the **Charging Amps** and **Charging Limit** numbers, show what you asked for straight away.
- If the command fails, they go back to what the car last reported.
- After a successful command the state is read back promptly.
- The charging-amps slider's *range* only grows, to the highest limit the car has reported. Changing a number's range in Home Assistant means dropping the API connection, and a PWM charger moves the limit all the time. The live limit is the **Car Max Acceptable** sensor.
