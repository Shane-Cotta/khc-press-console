# Safety

KHC Press Console controls a reloading press: a machine with a servo motor that can exert a lot of force, pinch points
around the ram, shell plate and dies, and live primers and powder.

> [!WARNING]
> KHC Press Console is **BETA software** and **unofficial**: it is not made, endorsed or supported by Mark 7
> Reloading. It is provided without any warranty ([Terms of use](TERMS.md)). You use it at your own risk.

## The one rule: the console's power switch

> [!CAUTION]
> **The Mark 7 press console has no separate emergency-stop button. Its power switch is the only hard stop.** Keep it
> within reach whenever the press is powered.

The STOP sign on the screen is a message sent over the USB cable. It is not a substitute for the power switch.

**Switch off the console power at once** when:

- the screen shows a **CRITICAL** alert (full screen, red, ending in "Switch off the console power now");
- the press does not stop at once when you tap STOP, press the Remote Stop or open the guard;
- the screen goes dark, freezes, or shows "the console app has stopped";
- the touch screen stops responding while the press can move;
- anything else is not as you expect while the press can move.

Pulling the Raspberry Pi's plug does **not** stop the press. Only the press console's switch does.

## Before every session

- Know where the console's power switch is. Keep your hand near it for the first cycles.
- Keep hands and tools out of the press whenever it is powered and connected.
- Check that **STOP**, the **Remote Stop** and the **Machine Guard** (the Safety Shield on a 1050/1100) stop the press
  before you load components.
- Use an **empty shell plate** for your first sessions with KHC Press Console, after every software or firmware update,
  and after any change of hardware.
- Follow your press manual for everything the press itself does: dies, shell plate, powder, primers, calibration.

## STOP

- **STOP is on every screen,** in the same place on the right, and it is checked before anything else you touch. It
  acts the moment a finger touches it (it does not wait for you to lift the finger), and it goes out ahead of anything
  else waiting to be sent.
- STOP also cancels moves that were waiting to be sent, and closes any open question (a bypass confirmation, a
  firmware override, a turn-off question).
- **A STOP that is not confirmed is reported.** If the press does not confirm a STOP within about a second, the
  console resets the press controller through the USB cable (which stops the motor) and shows **STOP NOT CONFIRMED**
  with "Switch off the console power now". Do it.
- **The press can stop answering while its motor moves.** When the motor reports a fault as RUN, SINGLE CYCLE or END
  CYCLE starts, the press can keep stepping the motor and answer nothing: not STOP, and not the
  Remote Stop. If the guard is opened during it, the run can even start with the guard open.
- The console watches for this. Any RUN, SINGLE, END CYCLE or STOP that the press does not answer within about a
  second gets the controller reset and the CRITICAL alert **PRESS NOT ANSWERING**. If the press moves after it
  reported a stop, you get **PRESS KEPT MOVING**. Both tell you to switch off the console power.
- **CRITICAL alerts** stay on the screen until you tap **CONSOLE IS OFF**, and they sound an alarm until then (if
  sounds are on). STOP stays tappable on them.
- **If the touch screen stops working,** the console shows **TOUCHSCREEN NOT WORKING**. STOP on the screen cannot work
  then. Use the Remote Stop, or the console's power switch.

## If the console software stops

- If the console app crashes or hangs, the Raspberry Pi resets the press controller (the motor stops) and starts the
  app again within a few seconds. Nothing moves until you tap ACCEPT and calibrate again.
- If it keeps failing, it stops trying and the screen says **"the console app has stopped"**. The press is then
  **not controlled from the screen**. Switch the press console off before you touch the press.
- If the Raspberry Pi loses power, or the USB cable is pulled, nothing can be sent to the press. A running press may
  keep cycling. **Switch off the console power.**

## RUN needs a calibration

- RUN and SINGLE unlock only after the press confirms a successful **CALIBRATE** in the current connection.
- They lock again after every new connection, every restart of the press controller, and NEUTRAL. A refused or
  failed calibration keeps them locked.
- **Every connection restarts the press controller,** and the press forgets its calibration (and, with Mark 7's
  firmware, the learned Primer Orientation sensor). Calibrate after every connection, with an **empty shell plate**.
- After **NEUTRAL** (motor off, the press can be moved by hand) RUN stays locked until you calibrate again, even where
  your press manual goes straight back to RUN: the press may no longer be where it was calibrated.

## Interlocks and bypass

- **Remote Stop, the Machine Guard and Index torque (TorqueSense™) are switched ON (ACTIVE) every time the console
  connects,** whatever they were before. A bypass lasts until the next connection.
- **Bypassing the Remote Stop or the Machine Guard asks for confirmation.** The switch then shows **BYPASSED**.
- **A bypassed sensor or interlock does not stop the press.** With the Remote Stop bypassed, the Remote Stop button
  does nothing. With the Machine Guard bypassed, the press runs with the guard open.
- Bypass an interlock only for a specific reason, never while anyone can reach into the press, and turn it back on as
  soon as you can.
- Other sensors start **BYPASSED** on a new console (as in Mark 7's app), except the primer sensor (PrimerSense™) on
  the Revo. Turn on the ones fitted to your press, and check that each one stops the press.

> [!WARNING]
> **An open guard stops only four commands.** With the Machine Guard (or a 1050/1100's Safety Shield) open, the press
> refuses only RUN, SINGLE CYCLE, END CYCLE and CALIBRATE. **Every other move still moves the press with the guard
> open:** JOG UP / JOG DOWN, CLEAR SHELL PLATE, CLEAR CASE (the swage sensor alert's button) and the die-setup moves.
> Keep your hands out of the press whenever it is powered, guard open or not.

Details: [Sensors and interlocks](docs/user-guide/sensors-and-interlocks.md).

## After a jam: check for a double charge

After a **Jam**, **Index torque (TorqueSense™)** or **Swage sensor (SwageSense™)** stop, a case can be left half-way
through a station. Running on can give a round **a double charge or no charge**.

- The alert says what to check on your press.
- When in doubt, switch the press off, clear it by hand, and discard the affected rounds.

## The foot pedal

A USB foot pedal can start **SINGLE CYCLE** only. With it armed, your hands are free while the press moves: keep them
clear.

- **The pedal is never a stop.**
- It cannot be armed while the Remote Stop or the Machine Guard is bypassed.
- It disarms itself on any stop.

See [Foot pedal](docs/user-guide/foot-pedal.md).

## Firmware

- You do not need to change your press firmware to use KHC Press Console.
- **No firmware image is released.** The console reads a backup of your press's own firmware before every flash of a
  press it has identified (a recovery flash of an unknown press reads none). It
  makes the KHC patch (firmware 200) on the console, from that backup. **RESTORE BACKUP** puts your press's own firmware
  back.
- **Each firmware image is for its own press model only.** All Mark 7 presses speak the same language to the console,
  so nothing on the press tells you when it runs another model's firmware: the sensor inputs and the motion and torque
  settings would be wrong. The console refuses another model's firmware, except Mark 7's own original for putting back
  a press that was flashed with the wrong one, and then only after a warning.
- If a firmware update is interrupted after it started writing, the console shows **DO NOT OPERATE THE PRESS** and
  will not connect until the press is flashed again. Do not run a press in that state.

> [!WARNING]
> **The KHC patch (firmware 200) is unofficial and has not run on a press.** The older KHC primer-learn builds (Evo
> FW 20, Revo FW 31) are unofficial too, but have been verified on a real Evo and a real Revo (October 2026): with
> seated primers no index alarm, and with a primer pulled the press stopped. (An earlier test of the Revo build had run
> an empty plate one index before it stopped; the later full test passed.)
> With any KHC build, and with firmware 200 until it has been verified the same way:
>
> - start with **dummy rounds only**, and pull a primer to check that the press stops before you load;
> - check that **Primer Orientation** is switched on (green, ACTIVE) on the Sensors tab; with no sensor fitted,
>   keep it bypassed;
> - calibrate after every connection, with an empty shell plate;
> - the Revo build must be validated on a Revo itself.

Details: [Firmware](docs/user-guide/firmware.md).

## Software updates

- Updates are installed **only when you tap INSTALL** and confirm. The console checks for new versions by itself, but
  it never installs anything by itself.
- An update is never installed while the press runs, and the console disconnects from the press first.
- **Pre-releases** are test versions. A console gets one only when KHC Precision has assigned it to that console or its
  license for testing. Treat a pre-release as untested: empty shell plate first, power switch within reach.

> [!WARNING]
> **Updates are checked, but not yet digitally signed.** Each package is checked against the checksums published on the
> releases page. But whoever controls the release account, or a USB stick you put in the console, could install
> software that drives your press. Install only from the official releases page, or from a stick you prepared yourself
> from it.

See [Software updates](docs/user-guide/software-updates.md).

## 650/750 and 1050/1100 presses

KHC Press Console supports Mark 7's drives for the Dillon 650 and 750 (the **650/750 PRO** and **650/750 X**; we
believe a 750 drive reports itself as a 650 model) and for the Dillon 1050 and 1100 (the **1050/1100 PRO**, **X** and
**LTE**). **None of these has been run with KHC Press Console yet.**

- On a 650/750, the Setup tab's **PRIMER DEPTH** sets how deep primers are seated (0 is the deepest). Change it one
  step at a time, and check seated primers with SINGLE CYCLE before you RUN.
- On a 1050/1100, **JOG needs the Dillon ratchet removed** (the 1050 manual). With it fitted, jogging from mid-stroke
  jams the press.
- **Never connect a DIY Primer Orientation sensor to a 1050/1100.** Its console port 2 is the swage sensor: the press
  would read the sensor as a swage switch.

## Not yet verified on real hardware

At the time of this BETA, KHC Press Console has been developed and tested against press simulators, and has been
used on a real **Apex 10 Evolution** and a real **Revolution**: connecting, calibrating and running, and backing up and flashing the press
firmware, with Mark 7's firmware and with the KHC builds. That is use, not validation, except for the older KHC
primer-learn builds (Evo FW 20, Revo FW 31), which have been verified on those two presses with seated and pulled
primers. These have **not yet been verified**:

- **The KHC patch (firmware 200)** for every press it exists for: it has not run on a press yet (the warning above).
- **The 650/750 and the 1050/1100** with KHC Press Console, at all.
- **Every Raspberry Pi 4 and 5 variant:** the screen, the touch panel, sound over HDMI, Wi-Fi and the boot time have
  been tried on the owner's units only.
- **The controller reset through the cable** on every press console revision.
- **Software updates and Wi-Fi** on a real console.
- **The foot pedal** with a real USB pedal.

Until these are verified, treat every session as a test: the console's power switch within reach, an empty shell
plate first, and one careful step at a time. Please report what you find as an
[issue](https://github.com/Shane-Cotta/khc-press-console/issues/new/choose).
