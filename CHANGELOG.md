# Changelog

All PillBox firmware versions, newest first. "Protocol" is the version of the
local API the PillTime app uses to talk to the box; the app adapts to older
protocols automatically.

Versions marked **OTA** were published here and can be installed from the app.

## 2.7.0 (2026-12-08): OTA

Protocol 5 (unchanged). Same behaviour as 2.6.0, with a new start-up animation.

### Changed
- **New boot animation, "Pour"** (about 3 seconds, preview: `boot-2.7.0.gif`):
  the box outline draws itself, four pills drop into the compartments one by
  one, the lid shuts, then the box sinks away as the **PillTime logo** and name
  rise in under a shine. Replaces the capsule animation of 2.4.1–2.6.0.
- **Slot lights at start-up** run from PillTime blue to icy white, one shade
  per slot, lighting as each pill lands, then fade out. They no longer use the
  pills' own colours or the cyan/purple/pink/amber set.
- **Start-up sounds:** a C-E-G-C chime as each pill lands, a low thud as the lid
  shuts, and a two-note sparkle with the shine.

## 2.6.0 (2026-12-08): OTA

Protocol 5 (unchanged). `/status` adds `o` per slot (one-time doses set on the
box); older apps ignore it.

### Fixed
- **A dose already taken rang again after the box was switched off and on**, or
  showed again as the next dose. Answered doses are now saved and survive a
  power cut.
- **After a power cut the clock started at 12:00**, so doses could ring at the
  wrong time. The box now saves its clock every 10 minutes, resumes from there,
  and rings nothing until the time is confirmed by Wi-Fi, the app or the patient.
  Without Wi-Fi it opens the set-time screen with the saved time filled in.
- **Doses were skipped** when they came due while the box showed another screen
  (schedule, add a dose, modes) or another alarm. Every dose now waits in line
  and rings as soon as the box is free, up to 30 minutes late.
- **Doses due at the same time:** only the first rang. They now ring **one after
  another**; the screen shows how many are still waiting (`+1`).
- **Finding a slot or previewing a sound during an alarm** ended the alarm and
  logged the dose as missed. It now pauses the alarm, which rings again after.
- **A box whose router was down at start-up** stayed offline until restarted.
  It now tries the network again every minute.
- **"Without Wi-Fi" was forgotten after a power cut**, so the mode menu came
  back every time. The choice is now kept.

### Changed
- **To confirm a dose, hold both pads for about 1.5 seconds.** A bar fills while
  you hold. A single touch, a brush or a hand resting on the box no longer marks
  a dose as taken.
- An unanswered dose rings until it is 30 minutes late, but always for at least
  10 minutes, then counts as missed.
- **Doses added on the box are one-time:** each rings the next time the clock
  reaches it and disappears once taken or missed. Up to 8 per slot.
- **Remove a slot on the box:** on the schedule screen (hold left 3 s), tap the
  right pad to choose a slot (it lights up), then hold both pads 1.5 s. The slot
  is cleared and the PillTime app removes that pill too.
- On the schedule screen, a tap on the left pad goes back; switching the screen
  language is now a 3-second hold on the right pad.
- The schedule and add-a-dose screens return to the clock after 60 seconds
  untouched.

### Works best with
- PillTime app 1.4.1, which removes a pill cleared on the box and keeps checking
  an offline box every minute so it reconnects on its own. Older apps work, but
  keep a pill cleared on the box and put its schedule back.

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
