CoreELEC runs from an SD card or a USB stick. Android on the box's internal
storage is not touched: take the SD card or USB stick out and the
box starts Android again.

Each [release](https://github.com/allolive/yacer/releases) holds an image to
write to the SD card or USB stick (`.img.gz`), already set up for the AM9 Pro,
and the update file (`.tar`) the box installs updates from.

## 1. Prepare Android

A new box only ever starts Android. To start CoreELEC the first time, Android
has to restart the box in its *update* mode with the SD card or USB stick
plugged in: the box then runs CoreELEC's boot script from it, which tells the
box to look at the SD card and USB stick first from then on. Android only
allows that restart through its debugging connection, so it takes a small app
and USB debugging turned on.

1. **Set up Android** as usual, with a network connection.
2. **Update the Ugoos firmware to 2.2.0 or newer.** CoreELEC 22 needs it: on
   older firmware it shows a black screen or Kodi does not start. The update
   comes over the air (Ugoos' *Update Service* app), or install the full image
   from [Ugoos' 2.2.0 announcement](https://ugoos.com/firmware-update-android-14-v-2-2-0-for-am8-sk1-am9-am9-pro-sk4-and-x5m-pro).
3. **Turn on USB debugging.**
   1. *Settings > Device Preferences > About*: select *Android TV OS build*
      and press OK seven times, until Android says you are now a developer.
   2. *Settings > Device Preferences > Developer options*: turn on *USB
      debugging*.
4. **Install the Reboot to CoreELEC app.** It is open source:
   [jamal2362/Reboot-to-CoreELEC](https://github.com/jamal2362/Reboot-to-CoreELEC).
   1. On a computer, open the app's
      [releases](https://github.com/jamal2362/Reboot-to-CoreELEC/releases)
      and download `Reboot_to_CoreELEC_<version>.apk` from the newest one.
   2. Copy the `.apk` to a USB thumb drive (any FAT32 or exFAT stick; not the
      SD card or USB stick you will write CoreELEC to, which is erased in
      step 2).
   3. Plug the thumb drive into one of the box's USB ports.
   4. On the box, open the *File Manager* app that comes with it, select the
      USB drive, and select the `.apk`.
   5. The first time, Android says that for your security the TV isn't
      allowed to install unknown apps from this source. Choose *Settings*,
      turn on *Allow from this source* for the File Manager, go back, and
      select the `.apk` again.
   6. Choose *Install*, then *Done*. The app is now in Android's app list.

   The app has two buttons: **First reboot** restarts the box in its update
   mode (what CoreELEC needs the first time), **Normal reboot** is a plain
   restart. Without USB debugging it opens the developer options and closes.

## 2. Write the image to an SD card or USB stick

1. From the newest [release](https://github.com/allolive/yacer/releases) here
   (not the *Packages mirror* one), download the file ending in
   **`-Ugoos_AM9_Pro.img.gz`**.
2. Write it to the SD card or USB stick with
   [balenaEtcher](https://etcher.balena.io), [Rufus](https://rufus.ie) or
   [Raspberry Pi Imager](https://www.raspberrypi.com/software/) (*Use custom*).
   All three take the `.img.gz` as it is. Everything on it is erased.
3. Unplug and plug it back in. Your computer shows one small drive,
   `COREELEC`. The second partition is not visible on Windows or macOS; that
   is normal, it grows to fill the rest on the first boot. **If Windows offers
   to format a drive, click Cancel.**

The image already holds the AM9 Pro's device tree (`dtb.img`) and the Ugoos
UR-02 remote's `remote.conf`.

## 3. Add dovi.ko for Dolby Vision

The Dolby Vision kernel module is not part of the image, and on the AM9 Pro
Dolby Vision plays as HDR10 without it.

1. Download `5.15_2.6_dovi_patched_fix_fel.ko`, the module named in the first
   post of CoreELEC's
   [FEL - Amlogic NO support](https://discourse.coreelec.org/t/fel-amlogic-no-support/58631)
   thread.
2. Copy it to the top level of the `COREELEC` drive (not into a folder) and
   rename it to exactly `dovi.ko`. Turn on file-name extensions first
   (Windows: *View > Show > File name extensions*; macOS: *Finder > Settings >
   Advanced*), so the rename cannot leave `dovi.ko.ko` behind.

## 4. First boot

1. With Android running, plug the SD card or USB stick into the box.
2. Open *Reboot to CoreELEC* and select **First reboot**. Android asks
   *Allow USB debugging?*: tick *Always allow* and choose *Allow*.
3. The box restarts into CoreELEC. The first boot grows the storage partition
   and restarts once more.

If the screen stays black, check the firmware version (step 1).

From then on the SD card or USB stick decides: turn the box off, take it out,
and it starts Android; turn it off, put it back, and it starts CoreELEC. The
app's author says to run **First reboot** again after an Android update.

## 5. Pair the remote

Go through Kodi's setup, then pair the Ugoos UR-02 remote: *Settings >
CoreELEC > Bluetooth*, put the remote in pairing mode (hold *Menu* (☰) and
*Volume +* together until the light flashes blue, about 3 seconds) and select
it in the list. Once paired, the light turns off.

## 6. Updates

The box follows the `YACER-22` update channel. In *Settings > CoreELEC >
Updates*, set *Automatic Updates* to `auto` and each new build installs itself
like CoreELEC's own, or choose any build, an older one included, under
*Available Versions*. If a new build breaks something, go back to the previous
one there.

A `.tar` can also be installed by hand: copy it to the box's `Update` share
(`\\coreelec\Update` on Windows, `smb://coreelec/Update` on macOS and Linux;
the box's IP address works if the name does not) and reboot.

To go back to stock CoreELEC, install the official CoreELEC 22 `.tar` from
[CoreELEC's releases](https://github.com/CoreELEC/CoreELEC/releases) the same
way. Use one at least as new as the build you are on.

