# Changelog

All PillBox firmware versions, newest first. "Protocol" is the version of the
local API the PillTime app uses to talk to the box; the app adapts to older
protocols automatically.

Versions marked **OTA** were published here and can be installed from the app.

## 2.5.1 (2026-12-07): OTA

Protocol 5 (unchanged). Built from the 2.4.1 code, numbered above 2.5.0 so that
every box takes it as an update.

### Fixed
- **Connecting the box to Wi-Fi failed on some phones**, such as a Poco F7
  after updating to HyperOS 4.0. The box received the right Wi-Fi details over
  Bluetooth but never joined the router. Bluetooth and Wi-Fi share the
  ESP32-C3's single radio, and these phones kept the Bluetooth link so busy that
  Wi-Fi had no time left to connect. The box now asks the phone for a slower
  Bluetooth link once it has the Wi-Fi details.
- **Wi-Fi passwords with a space at the start or end** were trimmed and then
  refused. Spaces are now kept.

### Changed
- The router gets **35 seconds** to accept the box during setup, up from 20.
- When setup fails, the box reports **why**: the password was refused, the
  network was not found, or another refusal with the router's reason code. The
  PillTime app shows this instead of always suggesting the password.
- Setup is logged to the serial port (115200 baud): Bluetooth link, Wi-Fi
  details received, each router refusal with its reason, and the address.
- **Buzzer:** back to tones for a passive buzzer or speaker, as in 2.4.x. The
  active-buzzer sounds of 2.5.0 are not included.

### Works best with
- PillTime app 1.4.0 built on or after 2026-12-07, which also slows the
  Bluetooth link and waits up to 45 seconds for the box's answer. Older apps
  still work, but may give up before the box replies.

## 2.5.0 (2026-11-05): USB only, not published

- New startup animation (as in 2.4.1).
- Sounds rewritten for an **active** buzzer: five on/off rhythms (classic,
  double beep, soft flutter, speeding-up beeps, short chirp) instead of tones.
  A box with a passive buzzer or speaker only clicks on this version.
- Replaced by 2.5.1.

## 2.4.1 (2026-11-05): OTA

- **New startup animation:** a capsule drops onto the screen and bounces, splits
  open to reveal PillTime, then the four compartments light up one by one with a
  rising chime, each in its slot's colour (a rainbow for empty slots), before
  the lights fade out.

## 2.4.0 (2026-11-05): OTA

Longer battery life; protocol 5 (unchanged).
- Wi-Fi modem sleep: the radio wakes for each router beacon instead of
  listening all the time. Requests from the app can take up to ~0.3 s longer.
- The processor runs at 80 MHz.
- The home screen turns off after 30 seconds without a touch; a touch, an alarm
  or any other screen turns it back on.
- Idle draw falls from about 95 mA to about 35 mA: roughly 1.5 days on one
  1500 mAh 18650 cell, or 3 days on two in parallel.

## 2.3.0 (2026-11-05)

Protocol 5.
- **Reminders for medicines kept outside the box**, such as syrups, on ids 5–8.
  They ring with their own sound and show "Syrup" on the screen, but light no
  compartment.

## 2.2.1 (2026-11-04)

- **Each slot lights the right compartment.** The LED strip runs in a different
  order from the slot numbers, so slot 1 lit the wrong corner. Slots now map to
  the LED under them, and the box's screens draw the slots as a 2×2 grid
  (1 2 over 3 4), as the app does.

## 2.2.0 (2026-11-04)

Protocol 4.
- **Repeat rules:** every day, chosen weekdays, every few days, or once, with an
  optional last day for a course. The box rings only on the rule's days, and the
  next-dose line names the day when it is not today ("Next Fri 08:00 · Slot 2").
  Slots saved by 2.1 become "every day".
- **Russian** on the box's screen. The language switch on the schedule screen
  cycles English → Georgian → Russian, and the app follows.

## 2.1.0 (2026-11-04)

Protocol 3. The first version that can be updated from the app.
- **Updates over Wi-Fi** from the PillTime app, checked by MD5; a bad or
  interrupted image is rejected and the running firmware stays.
- **Georgian screens** and a redesigned display, with the Wi-Fi address always
  on the home screen and hold bars instead of the "release buttons" screen.
- **Two-way sync:** doses answered in the app stop the box ringing; doses added
  and the language switched on the box are taken in by the app.
- The clock runs on the chip's system time, so it no longer falls behind or
  skips a minute when other screens are open.
- A slot no longer stays lit after its alarm is answered.

## 2.0.0 (2026-11-04)

Protocol 2.
- The box reports its schedule, clock, ringing state and answered doses in one
  status request; the app corrects the clock and pushes only the slots that
  changed.
- Doses answered on the box become history in the app.
- Advertises over Bluetooth as `PillBox-XXXX`.
- No over-the-air updates: flash 2.1.0 or later by USB cable once.
