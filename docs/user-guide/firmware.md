# Press firmware

The press controller inside the press console runs Mark 7's firmware. **You do not need to change it to use KHC Press
Console**: the console works with the firmware your press shipped with. The **FIRMWARE** screen is for when you want
to: to keep a backup of your press's firmware, to apply the KHC patch, or to flash a file of your own.

> [!WARNING]
> Flashing rewrites the program that drives the press motor. Flash only with the press stopped and your hands clear,
> never unplug or power off anything while it writes, and after any flash calibrate with an empty shell plate and test
> with dummy rounds before you load.

## What the console carries

**No firmware image ships with KHC Press Console**, ours or Mark 7's. What the console carries is the **KHC patch**,
one for each press below: a description of a few bytes to change. The console applies it to **a backup of your own
press's firmware** (below), and the press then reports **firmware 200** (KHC firmware 200). The release page carries
the same patch descriptions (`khc-*.json`), for reference only.

| On the FIRMWARE screen | For | Made from | What it changes |
|---|---|---|---|
| **KHC patch for Evo** | the Evo (Mark 7 Apex 10 Evolution) **only** | Mark 7 FW 19 | Primer Orientation learned at every calibration; the decap sensor fix |
| **KHC patch for Revo** | the Revo (Mark 7 Revolution) **only** | Mark 7 FW 30 | Primer Orientation learned at every calibration; the decap sensor fix |
| **KHC patch for 650/750 PRO** | the 650/750 PRO **only** | Mark 7 FW 43 | the decap sensor fix (its missed-primer check stays where Mark 7 put it) |
| **KHC patch for 1050/1100 PRO** | the 1050/1100 PRO **only** | Mark 7 FW 48 | the decap sensor fix |
| **KHC patch for 1050/1100 X** | the 1050/1100 X **only** | Mark 7 FW 53 | the decap sensor fix |

There is no KHC firmware for the 650/750 X, the 1050/1100 LTE, the Evo PRO, the Duals or the GAP PRO: on those presses
the FIRMWARE screen says "This console carries no firmware file for this press." You can still back up the press's
firmware, restore a backup, and flash a file of your own from a USB stick.

> [!CAUTION]
> **KHC firmware 200 is UNTESTED: it has not yet run on a press.** It comes as a pre-release. The FIRMWARE screen marks
> it **UNTESTED** and warns "Not yet run on a press: test with dummy rounds before loading." Test it as described
> below before you load, and keep your backup: **RESTORE BACKUP** puts your press's own firmware back.

**The older KHC primer-learn patch** (Evo FW 20, Revo FW 31) is replaced by the KHC patch above. Cards written with
version 0.3.0b3 or earlier still carry those two builds and offer them in the list (**KHC primer-learn for Evo** and
**for Revo**). **Both have now been verified on a press** (October 2026): FW 20 on an Evo and FW 31 on a Revo, each
with an empty-plate calibration, Primer Orientation switched on, dummy rounds with seated primers (no index alarm)
and a pulled primer (the press stopped). From the next version after 0.4.0b3 the screen no longer marks them
**UNTESTED**; 0.4.0b3 and earlier still do. **A press that runs FW 20 or FW 31** is offered the KHC patch only when
the console keeps a backup of Mark 7's original firmware for that model (taken before FW 20 or FW 31 was flashed, on this or another
press of the same model). If it has none, restore Mark 7's original first (a backup, or Mark 7's update file from a USB
stick), back it up, then apply the KHC patch.

## Which one to choose

- **Mark 7's own Primer Orientation sensor and decap sensor, or none:** you do not need to change anything.
- **A replacement Primer Orientation sensor** (Evo or Revo) that does not change state during every calibration, or
  **a replacement decap sensor** (any of the five presses): the KHC patch for your press, after reading the notes below.

## What the KHC patch changes

Everything else is Mark 7's firmware, unchanged: the stop, the guard, the jam and TorqueSense checks are not touched. The
patch is **unofficial**, and each one is for **its own model only**. It reports **firmware 200**, so you can see which
firmware is loaded.

### The KHC primer-learn patch: the Primer Orientation fix

On the Evo and the Revo the KHC patch includes the primer-learn patch (the same change as the older FW 20 and FW 31).
Mark 7's firmware learns the Primer Orientation sensor during a calibration **only if the calibration sees the sensor
change state**, and forgets it at every restart of the press controller, which happens at every connection. A sensor
that does not change state during calibration is then never checked. With the KHC patch **the press learns the sensor
at every CALIBRATE**, so a replacement sensor works after every restart.

- **Calibrate after every connect, with an empty shell plate.** The press forgets what it learned at every restart.
- **The sensor goes in console port 2**, the Primer Orientation port of the Evo and the Revo
  ([Console ports](console-ports.md)). **On a 1050/1100, port 2 is the swage sensor:** never fit a Primer Orientation
  sensor there.
- **With no sensor fitted, keep Primer Orientation bypassed** on the Sensors tab. With the patch, a sensor that is
  missing or dead at calibration is no longer silently skipped: the press stops with an index alarm on every cycle.
- **Revo:** it checks the shell-plate index at other points of its stroke than the Evo, so a sensor that works on an
  Evo must be tested again on the Revo: dummy rounds with seated primers (no index alarm), then pull a primer (the
  press must stop).

### The decap sensor fix (all five)

Mark 7's firmware counts a decap sensor (DecapSense™) as fitted only if it passes a test when the press controller
starts, which happens at every connection: the press switches the sensor's light on and off and watches it follow. A
replacement sensor that has no light for the press to switch fails that test every time, and the press then runs with
the decap check silently off. With the KHC patch:

- **the decap sensor is checked without that start-up test.** The **Decap sensor** button on the Sensors tab is the
  only switch: ACTIVE checks it, BYPASSED does not.
- **With nothing plugged into console port 5 and the button ACTIVE, the press stops** ("Decap sensor dirty" at home,
  or the decap sensor alert). **Bypass the decap sensor when none is fitted.** On firmware 200 both alerts also name
  this cause: **the decap sensor is unplugged or not powered**.
- **the missed-primer check runs just before the top of the stroke** (Evo, Revo, 1050/1100), so the spent primer has
  the whole upstroke to fall through the sensor. The 650/750 keeps the check where Mark 7 put it.
- **After a "no ejected primer" stop, the case has moved on.** On the Evo and the Revo the shell plate has already
  indexed when this check stops the press, so the case that kept its spent primer is **one station past the decap
  station**, not at it as with Mark 7's firmware. **Remove that case before you press RUN**: left in place, the next
  cycle seats a new primer on top of the old one. On the 1050/1100 check the decap station and the next one. The
  alert on the console says so.
- **Mark 7's own decap sensor** may read "Decap sensor dirty" with the KHC patch if it only ever passed Mark 7's
  low-power start-up test: the press then stops at home, possibly every cycle. Bypass the decap sensor or go back to
  your stock firmware (RESTORE BACKUP) if that happens.
- Mark 7's signal levels are kept, so a replacement must behave like Mark 7's sensor on port 5: **use a static NPN
  normally-closed ring sensor on KHC's rev2 sensor interface board**. Other sensors may read the wrong way round.
- The press controller must have started at least once before (every one in use has): on a brand-new controller the
  fix takes effect from its second start.

**Test it before you load** (STOP within reach, no powder, one SINGLE at a time): connect, calibrate with an empty shell
plate, set the **Decap sensor** ACTIVE, run a few dummy rounds with spent primers (no alert), then run a case that is
already decapped or an empty decap station: **the press must stop** with the decap sensor alert (then remove that case
as above). Unplug the sensor with the button ACTIVE: the press must stop with **Decap sensor dirty** and not run; plug
it back in. Check that the guard and the remote stop still stop the press, and the other sensors you use (on the Evo
and Revo, pull a primer: the press must stop).

## Backing up your press firmware

**Before every flash, the console reads the firmware your press is running and keeps a copy on the console.** It
reads everything twice and compares the two reads. **If the firmware cannot be read back, nothing is flashed**: the
screen says NOT FLASHED, and the press keeps its firmware.

To make a backup without flashing anything (do it once when you first connect a press; it is also a safe test that
the console can talk to the press controller's bootloader):

1. Stop the press. Connect to it (**PRESS**, **ACCEPT**), so the console knows the model.
2. Tap **MENU**, then **FIRMWARE**.
3. Tap **BACK UP FIRMWARE**. The press controller restarts into its bootloader (the motor is off) and the screen
   shows **READING THE PRESS FIRMWARE** with its progress.
4. When it is done, the screen says "Backed up:" and what it kept. The console reconnects to the press: calibrate
   again before you run.

Reading takes from a few seconds to about two minutes for firmware the console does not recognise.

- **The backups** of your press model are listed on the FIRMWARE screen under **BACKUPS ON THIS CONSOLE**, with the
  date. The console names the ones it recognises ("Mark 7 FW 19 (original)", "KHC patch for Evo", "KHC primer-learn
  for Evo"); others say "Not identified".
- It keeps the newest five per press model, and **never drops a copy of Mark 7's original**.
- **The backups stay on the console.** The one exception is yours to choose: when a backup is "Not identified", a
  diagnostic report can include a copy of it for KHC, but only if you tick **Include the press firmware backup** on
  that report ([Send a diagnostic report](troubleshooting.md#send-a-diagnostic-report)). It is kept private and
  never published.
- For firmware it does not recognise, the console reads the whole memory, including an upper part (above 64 KiB) it
  has not yet read on a real press. If only that upper part fails, the screen offers **FLASH WITHOUT BACKUP…**: it
  warns you that your current firmware will not be kept, then flashes and verifies as usual.
- If the press firmware reads as empty, the bootloader may not allow reading. The console then refuses to flash (it
  could not check the result either) and nothing is written.

## Applying the KHC patch

1. Make a backup first (above). The patch needs a kept backup of Mark 7's original firmware for your press model
   (Evo FW 19, Revo FW 30, 650/750 PRO FW 43, 1050/1100 PRO FW 48 or 1050/1100 X FW 53). If the press runs Mark 7's
   original but has no backup yet, the screen tells you to tap BACK UP FIRMWARE first. A press on the older FW 20 or
   FW 31 needs that backup too (see [What the console carries](#what-the-console-carries)).
2. On the FIRMWARE screen, tap **KHC patch for …** (your press) in the list. The **?** under the list explains it in
   full.
3. Tap **APPLY KHC PATCH**. The console changes those few bytes in **your own backup**, checks that the result is
   exactly the KHC build, byte for byte, then flashes and verifies it ([Flashing step by step](#flashing-step-by-step)).
4. When the console has reconnected (the press reports firmware 200): calibrate with an empty shell plate, set the
   sensors you have fitted ACTIVE and bypass the others (the **Decap sensor** too, if none is fitted), and run the
   tests in [The decap sensor fix](#the-decap-sensor-fix-all-five) (and on the Evo and Revo: dummy rounds with seated
   primers, no index alarm, then pull a primer: the press must stop). If anything is wrong, restore your backup.

If KHC withdraws a patch, the console stops offering it after its next update check and says "This KHC patch was
withdrawn by KHC Precision".

## Restoring a backup

1. On the FIRMWARE screen, choose a backup under **BACKUPS ON THIS CONSOLE**.
2. Tap **RESTORE BACKUP**. It is checked against the press like any other file, and every page is verified.

A backup the console did not recognise has no model tag, so restoring it needs a warned confirmation.

## Flashing step by step

![The FIRMWARE screen: the KHC builds for the Evo on the left (the older primer-learn build marked NEWER, the KHC patch UNTESTED), the check and FLASH AND VERIFY on the right](../images/screen-firmware.png)

1. Stop the press and connect to it (**PRESS**, **ACCEPT**), so the console knows the model. Then **MENU** and
   **FIRMWARE**.
2. **1. CHOOSE THE FIRMWARE:** tap the patch, a build or a backup in the list, or **USB STICK…** to pick a `.hex` file
   from a USB stick (FAT or exFAT; the file can be in a folder; sticks are mounted read-only).
3. **2. Check:** the console shows the model tag and the version the image reports, and whether it fits: OK,
   **Needs confirmation** (a warning you must accept first with the orange **I UNDERSTAND: …** button, for example
   "I UNDERSTAND: THIS PRESS IS REALLY A REVO"), or **Blocked**.
4. **3. Flash:** tap **FLASH AND VERIFY** (**APPLY KHC PATCH** for the patch, **RESTORE BACKUP** for a backup).
   - The press controller restarts into its bootloader (the motor is off).
   - Its firmware is read and kept first (**BACKUP FIRST**); if it cannot be read, nothing is flashed.
   - Before the first page is written, the console checks that the press controller answers reliably. If it does
     not, nothing is written (see [A press controller that does not answer reliably](#a-press-controller-that-does-not-answer-reliably)).
   - The image is written, and **every page is read back and verified**, with up to 3 attempts.
   - **CANCEL** works only until writing starts. **Do not unplug or power off anything** while it writes.
5. When it is done ("Flashed and verified"), the console reconnects by itself and shows the version the press now
   reports. Calibrate with an empty shell plate before you run.

A new flash needs a running trial or a license, like a new connection ([The trial and your license](license.md)).

## Never cross-flash

All Mark 7 presses speak the same language to the console, so **nothing on the press warns you when it runs another
model's firmware**. The sensor inputs then mean different things (on a 1050/1100, Evo firmware would read the swage
switch as Primer Orientation), and the motion and torque settings are the other model's. Never flash the Evo build on
a Revo or the other way round, never between the Evo/Revo and the 650/750 or 1050/1100, and never between the
1050/1100 PRO and the 1050/1100 X.

The console enforces this:

- It offers only the firmware whose **model tag** (written inside the image) matches the press it detected.
- A file from a USB stick is checked the same way, including the version it reports. A custom or unknown file
  for another model is refused.
- **Mark 7's own original for another model**, from a USB stick, is accepted for one case only: a press that was
  flashed with the wrong model's firmware and must be put back. It needs a warned confirmation ("I UNDERSTAND: THIS
  PRESS IS REALLY A …"). Never do this on a press that is working.

![The override confirmation: Mark 7's original for another model from a USB stick, with the orange I UNDERSTAND button](../images/screen-firmware-override.png)

## Recovery

If the press cannot identify itself (for example after an interrupted flash), the FIRMWARE screen says "Recovery:" and
works from **the last press model the console saw**: it shows that model's firmware and backups, and checks any file
against that model. If the console has never seen a press, choose a `.hex` file from a USB stick (Mark 7's update file
for your model): every file then needs a warned confirmation. A recovery flash reads no backup first.

Before a recovery flash, **switch the press off for 10 seconds and on again**; the screen reminds you above the flash
button ("First switch the press off for 10 seconds and on again, then tap FLASH AND VERIFY"). A press controller that
stopped answering can stay stuck until it is powered off, and a flash would then fail.

## DO NOT OPERATE

![FIRMWARE INCOMPLETE: DO NOT OPERATE THE PRESS, with FLASH AGAIN and I CONFIRMED IT IS SAFE…](../images/screen-marker.png)

If a flash wrote pages but could not verify them (a cable pulled, a power cut, repeated errors), the press controller
may be running a **partial image**. The console then shows **FIRMWARE INCOMPLETE: DO NOT OPERATE THE PRESS** instead
of the home screen, keeps showing it after restarts, and **will not connect to the press**.

To recover:

- **FLASH AGAIN** (recommended): opens FIRMWARE. A flash never touches the bootloader, so the press can always be
  flashed again. Flash the right image for your press (a backup, the patch, or Mark 7's file from a USB stick) and let
  it verify. This works even without a trial or license.
- **I CONFIRMED IT IS SAFE…**: only if you have re-flashed the press another way and know it is good. It needs two
  taps (the second within a few seconds: **TAP AGAIN: CONNECT TO THIS PRESS**), then the accept step as before every
  connection.

A flash that failed **before** it wrote anything says so ("Nothing was written; the press firmware is unchanged") and
does not set DO NOT OPERATE.

## A press controller that does not answer reliably

Before it writes the first page, the console checks that the press controller's bootloader answers every request at
once. If it has to repeat a request, a request gets no answer at all, or an answer is slow, it stops that attempt
before writing and tries again from a fresh restart. If no attempt is clean, the flash ends with:

> NOT FLASHED. Nothing was written; the press firmware is unchanged. The press controller is not answering reliably.
> Switch the press off, wait 10 seconds, switch it on, then try again.

Nothing was written, so this flash does not set DO NOT OPERATE (one left by an earlier flash stays). A press
controller can get stuck like this after the press lost its connection to the console; only switching the press off
(for at least 10 seconds) clears it. The check makes a half-written flash much less likely, but not impossible: if a
stuck press controller still fails while writing, the flash ends in DO NOT OPERATE as described above.

## Firmware available

When a KHC build has been verified on a press, the console tells you when a press connects with the Mark 7 version
it is based on, or an older KHC build: the **Firmware available** alert, once per connection, while the press is
stopped (for example "KHC primer-learn patch for Evo (from Mark 7 FW 19) is available for this press"), and the
FIRMWARE screen marks it **NEWER**. It only names a build your console actually offers, so from the next version after 0.4.0b3 it names FW 20
or FW 31 only on a console that still carries them (cards written with 0.3.0b3 or earlier). **KHC firmware 200 is not
announced:** it has not run on a press yet, so it is only listed, with its warning. The console never changes the
press firmware by itself.

## Firmware and software updates

Software updates can bring new KHC patches (descriptions of a few bytes to change), never a firmware image. The
backups on the console are kept across software updates ([Software updates and Wi-Fi](software-updates.md)).
