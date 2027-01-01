# Installation and way back

*[Deutsch](EINBAU.md)*

**No CarPlay, only Android Auto?** Then only [section 6](#6-android-auto-only-without-carplay-v14) is for you.

**For everything else CarPlay must already be installed and working.** You need the stick you installed CarPlay with, the one from
[bmw-cic-mmi](https://github.com/wdijahah/bmw-cic-mmi/releases), with your own identity in the `MFI` folder.

**Which file?** Each one is made for exactly one CarPlay version:

| Your CarPlay version | File | Status |
|---|---|---|
| **2026.12.19-pr2** | `carplay-hud-v1.3.zip` | proven, Android Auto with Google Maps tested in an E60 |
| **2026.12.19** | `carplay-hud-v1.6.zip` | pre-release, this build has not been tested in a car yet |
| **2026.12.19-pr2** | `carplay-hud-v1.5.1.zip` | this build has not been tested in a car yet |
| **2026.12.16** | `carplay-hud-v1.1.zip` | Apple Maps tested on the road in an E60 |

If they do not match, CarPlay says [Unsupported Install](#carplay-says-unsupported-install). None of these files is made for
other versions such as 2026.12.19-pr1.

## 1. Does your car fit?

| HmiMain version | HUD display |
|---|---|
| `B1107-501-1121A` | tested in an E60 with the factory HUD, and in an E70 with v1.2 according to a report |
| `B1107-501-1123B` | the check should pass, **not** tested with a head-up display |
| `B1107-501-1123S` | from v1.2 on, for example F10, F13, F30 with CIC. According to reports v1.4 works in an F13, and v1.3 with CarPlay in an [F02](https://github.com/Pedro98XX/bmw-cic-hud-carplay/issues/4) whose version is not known |
| `B1107-501-1123Q` | from v1.6 on, F10. Arrow, street, distance, bar and sign. Not checked in any car |
| `B1009-500-1019C` | from v1.6 on, E60, E61 and E9x from 2010. Arrow, street, distance and bar, no sign. Not checked in any car |
| any other | stays off. The version would have to be added first |

A CIC of the "Asn" variant (for example from the Middle East) has a different navigation program. The head-up display stays off there even
if the HmiMain version fits.

The check in the plugin decides, not this table. It has to be an original BMW head-up display, from the factory or
retrofitted and coded.

**How to find your version:** With CarPlay's logging on, it is in `plugin.log`, in the line `meta: on for B1107-501-....`.
The installer copies that file to the `CPLOGS` folder on the stick when you plug it in. Without logging, use **Extract FS0** in
the install menu; the version is then in `CICVER/L6Version.txt`. Never pass on `fs0.img`, it contains private vehicle data.

## 2. Installation

1. **Backup:** copy everything on your CarPlay stick to a folder on your PC. You need it for the way back.
2. Download the file that fits and unpack it: [`carplay-hud-v1.3.zip`](https://github.com/Pedro98XX/bmw-cic-hud-carplay/raw/main/download/carplay-hud-v1.3.zip),
   [`carplay-hud-v1.5.1.zip`](https://github.com/Pedro98XX/bmw-cic-hud-carplay/raw/main/download/carplay-hud-v1.5.1.zip),
   [`carplay-hud-v1.6.zip`](https://github.com/Pedro98XX/bmw-cic-hud-carplay/raw/main/download/carplay-hud-v1.6.zip) or
   [`carplay-hud-v1.1.zip`](https://github.com/Pedro98XX/bmw-cic-hud-carplay/releases/download/V1.1/carplay-hud-v1.1.zip).
3. Copy the contents to the stick and let them **overwrite** existing files. This replaces `CPL/libcicplay.so`, from
   v1.3 on also `CPL/CPPlugin.so` and `CPL/CPPlugin.xml`, from v1.5 on also `CPL/cicaalive`, and `CPLSET/switches.list`, and adds `CPLSET/arrows.on`. Everything else stays, including your `MFI` folder.
4. Park the car, disconnect the phone and let the head unit start up completely. Then plug the stick into the USB port.
5. If the install menu comes up, choose **Update CarPlay**. Without the menu it runs by itself.
6. Wait until the head unit has restarted. Leave the ignition and the stick alone until then.

**From v1.2 to v1.3:** the same way, just copy it over the stick you have. The file for Android Auto is the same in v1.3 as in v1.2, so the
Android Auto stick does not have to go into the car again.

**From v1.3 to v1.5:** the same way. The Android Auto stick does not have to go into the car again here either. Keep the backup of your stick in case you want
to go back.

**Bar off (up to v1.5.1, from v1.6 on the CIC):** put a file `arrows-bar.off` containing `1` into `CPLSET` on the stick.

**F model:** from v1.5.1 on the street name shows up by itself, cut to fit the short line of the F models. With CarPlay this is not confirmed in any car
yet. If it is in the way in your car, put a file `street.off` containing `1` into `CPLSET` on the stick; from v1.6 on you switch it off on the CIC. In v1.2 to v1.5 it is off, there the file
`street.on` containing `1` switches it on. The E60 needs neither.

### Options from v1.5 on

Each option is a file in the folder `CPLSET` on the CarPlay stick. Create the file, plug the stick in and choose **Update CarPlay**. If the file is missing
at the next update, the option is off again.

| File | Content | What it does |
|---|---|---|
| `boost.on` | `1` | (from v1.6 on the CIC) boost gauge while no route is active. Only for the **M57 with DDE 6**, for example the E60 535d. With any other engine it stays off. After the start it can take one or two minutes to show up |
| `arrows-own.on` | `1` | makes the areas in the head-up display itself if BMW's navigation never does. An experiment, not confirmed in any car. Check the [coding](#coding-the-head-up-display-correctly-e60-e61-e63-e64) first |
| `sound.txt` | `300 16` | the old, larger sound buffer. Only if CarPlay's sound breaks up |
| `pace.txt` | `0` | shows every picture at once as in v1.3. Only if the picture stutters |

The gauge asks the engine's control unit through the CIC's own diagnostic service, about four times a second and only while the engine runs. It only
reads. In a parked car it stops after 10 minutes, so that it does not drain the battery.

### Options from v1.6 on

From v1.6 on you set up the head-up display on the CIC: **Settings > HUD Settings**. It takes effect within a second or two and stays that way at the next update.

| Row | At first | What it does |
|---|---|---|
| **Speed Limit Info** | Off | Speed limit sign. **Always**: when the map knows a limit. **Only with a route**: only beside the arrow of a route from the phone. Only with `B1107` and a map in BMW's navigation. **The sign on the road counts**, the map knows neither road works nor variable signs |
| **Song in the HUD** | off | Title and artist from CarPlay or Android Auto while no route is active. With Android Auto, plug the phone in again afterwards; it also needs the file from [section 3](#3-android-auto-in-the-head-up-display-from-v12-on). A new song is there for 8 seconds, then the boost gauge comes back. Without the gauge the title stays |
| **Bar beside the arrow** | on | counts down the last kilometre |
| **Boost gauge** | off | while no route is active. Only for the **M57 with DDE 6**, otherwise it stays off |
| **Street name** | on | F models only |
| **Larger** | off | F models: arrow and sign larger. It changes nothing in an E60 |

The last line shows the state, for example "Waiting for the phone" or "BMW's route goes first". It is read when the page opens.

What you had set with `boost.on`, `arrows-bar.off` or `street.off` still counts and shows on the page. These three files are no longer read from the stick.
`arrows-own.on`, `sound.txt` and `pace.txt` are still files only, see above.

In F models the sign and the street name together have not been checked in any car. If they get in each other's way, switch the street name off.

## 3. Android Auto in the head-up display (from v1.2 on)

Only needed if you also have Android Auto on the CIC. You need:

- section 2 done with **v1.3, v1.5 or v1.6**. The CarPlay part does the drawing, you do not need an iPhone for this
- [AAPlugin](https://github.com/josemalm32/bmw-cic-androidauto/releases) in exactly version **1.1.3**, installed and working; with v1.6 **1.1.4-rc2** works, too

How to do it:

1. Back up the contents of your Android Auto stick to your PC.
2. Download the file that fits and unpack it:

   | Your CarPlay part | AAPlugin | File |
   |---|---|---|
   | v1.6 | 1.1.3 | [`androidauto-hud-v1.6.zip`](https://github.com/Pedro98XX/bmw-cic-hud-carplay/raw/main/download/androidauto-hud-v1.6.zip), with title and artist |
   | v1.6 | 1.1.4-rc2 | [`androidauto-hud-v1.6-aa1.1.4-rc2.zip`](https://github.com/Pedro98XX/bmw-cic-hud-carplay/raw/main/download/androidauto-hud-v1.6-aa1.1.4-rc2.zip), with title and artist |
   | v1.3 or v1.5 | 1.1.3 | [`androidauto-hud-v1.3.zip`](https://github.com/Pedro98XX/bmw-cic-hud-carplay/raw/main/download/androidauto-hud-v1.3.zip) |

   The files of v1.6 have not been checked in any car.
3. Copy the contents to the **Android Auto stick** and let them overwrite. Only `AAP/libcicaa.so` is replaced.
4. Park the car, disconnect the phone, let the head unit start up completely, plug the stick in and wait until the head unit has
   restarted.
5. Connect the Android phone and start a route in Google Maps or Waze.

To switch off Android Auto's arrows: put a file `aaarrows.off` containing `1` into `CPLSET` on the CarPlay stick and update CarPlay. To
go back completely: copy the old `AAP/libcicaa.so` from your backup to the Android Auto stick and plug it in.

## 4. Does it work?

- Connect CarPlay and start a route in Apple Maps. Arrow, street and distance show up in the head-up display.
- BMW's own navigation must not have an active route, because it has priority.
- On success, `plugin.log` says `cluster arrows ready=1`. After `cluster arrows: off` it gives the reason.

To test without a route, see `arrowtest.on` in the [README](../README.md#switch-it-on).

### Coding the head-up display correctly (E60, E61, E63, E64)

In a car with a retrofitted CIC the HUD module had the wrong value. After that the test arrow came up, by the coding alone, without
another file from here. How to check and change it with NCS Expert:

1. Read the **HUD** module with the job `coapiReadSgGetFswPsw`
2. Back up `FSW_PSW.TRC` from the WORK folder and name a copy of it `FSW_PSW.MAN`
3. Keep all lines in the MAN file and check only these values:

   | Value | Right for Europe | Note |
   |---|---|---|
   | `NAVI_AUSSTATTUNG` | `low_guiding` | BMW uses `high_guiding` only for Japan, Korea, China and Taiwan. With it the display stays dark |
   | `M_SPORT_HUD` | `nicht_aktiv` | Except in the M5 and M6, only they have an M view from the factory. For a test it is enough to use the normal view |

4. Code it with `SG_CODIEREN`, then switch the ignition off and on again
5. The CIC needs `HEADUP_DISPLAY = aktiv` and `GUIDING_KOMBI_HUD = rueko_mit_hud`. In the iDrive settings of the head-up display,
   navigation has to be ticked

Coding is at your own risk. Keep the backup of the TRC file, it is your way back.

### CarPlay works, but the head-up display stays dark

1. Check the coding of the **HUD module** (E60/E61/E63/E64, NCS Expert): `NAVI_AUSSTATTUNG` must be `low_guiding`, see
   [coding the head-up display correctly](#coding-the-head-up-display-correctly-e60-e61-e63-e64). BMW uses
   `high_guiding` only for Japan, Korea, China and Taiwan; the display then answers none of the navigation's commands. This
   was the reason in one tester's car, not the missing activation code (FSC) as this page said before. Also use the normal view, not
   the M view, and tick navigation in the iDrive settings of the head-up display. Then start a route in **BMW's navigation**, if yours is
   activated: its arrows have to show up, too.
2. `plugin.log` then says `BMW's areas kind=1 connected=0` with nothing but zeros, and `areas were not found`. In a car that
   fits it says `connected=1`, followed by the numbers of the areas.
3. If BMW's arrows show up but ours do not: with v1.1 and v1.2, wait 3 minutes after the start before you plug in the phone. v1.3 goes on
   looking by itself.

### CarPlay says "Unsupported Install"

**If CarPlay is gone from the menu after the restart, check the same thing first:** v1.3 or v1.5 on top of CarPlay 2026.12.16 does not match. The CarPlay version on your CIC and `CPL/libcicplay.so` from this project do not match. Take the file that belongs to
your CarPlay version, see the table at the top. Or go back to the tested version:

1. Copy the complete CarPlay **2026.12.16** from the [bmw-cic-mmi releases](https://github.com/wdijahah/bmw-cic-mmi/releases) to the
   stick, together with your own `MFI` folder.
2. Install it and check that CarPlay connects normally.
3. Then copy the contents of `carplay-hud-v1.1.zip` to the same stick and install again.

If you want to keep your CarPlay version, go back to its own `CPL/libcicplay.so` as described under
[Way back](#5-way-back). CarPlay then works as before, without the head-up display.

## 5. Way back

**Switch off the HUD only:** delete `CPLSET/arrows.on` from the stick and keep `switches.list`. Plug the stick in, choose
**Update CarPlay**, then restart the head unit by hand. CarPlay goes on working as usual.

**Back to the original CarPlay:** delete `CPLSET/arrows.on` and copy the old `CPL/libcicplay.so` from your backup to the stick,
from v1.3 on also the old `CPL/CPPlugin.so` and `CPL/CPPlugin.xml`, from v1.5 on also `CPL/cicaalive`.
Then choose **Update CarPlay** as for the installation.

**Remove CarPlay completely:** choose **Uninstall CarPlay** in the install menu, or use the `cic_cpl-recovery` stick from the
[bmw-cic-mmi releases](https://github.com/wdijahah/bmw-cic-mmi/releases). This also deletes settings and pairing.

**Restart the head unit by hand:** hold the volume knob for about 25 seconds.

## 6. Android Auto only, without CarPlay (v1.4)

This applies to v1.5 and v1.6, too. For a CIC that only has Android Auto. You do not need CarPlay, an iPhone or MFi files. If you have CarPlay, use
[section 2](#2-installation) and [section 3](#3-android-auto-in-the-head-up-display-from-v12-on) instead.

**What you need**

- CIC HIGH with HmiMain `B1107-501-1121A`, `-1123B` or `-1123S`, from v1.6 on also `-1123Q` and `B1009-500-1019C` (no sign). `-1123B`, `-1123Q` and `-1019C` are not confirmed in a car yet
- an original BMW head-up display, from the factory or retrofitted, coded with `NAVI_AUSSTATTUNG = low_guiding` (E60/E61/E63/E64). Not checked yet with this version: a BMW navigation that is not activated (FSC)
- [AAPlugin](https://github.com/josemalm32/bmw-cic-androidauto/releases) in exactly version **1.1.3**, installed and working; with v1.6 **1.1.4-rc2** works, too

**Installation**

1. Download [`androidauto-hud-only-v1.4.zip`](https://github.com/Pedro98XX/bmw-cic-hud-carplay/raw/main/download/androidauto-hud-only-v1.4.zip) (tested in an E61 and an F13) or
   [`androidauto-hud-only-v1.6.zip`](https://github.com/Pedro98XX/bmw-cic-hud-carplay/raw/main/download/androidauto-hud-only-v1.6.zip) (pre-release, not tested in a car yet) and unpack it. v1.6 simply goes over v1.4 or v1.5.
2. Copy the contents to an empty FAT32 stick. Do not use your Android Auto stick, files on it would be overwritten. `copie_scr.sh` must be in the
   main folder.
3. Park the car, disconnect the phone, ignition or engine on, and wait about 2 minutes until the CIC has started completely.
4. Plug the stick in. "ANDROID AUTO - INSTALLING..." shows up on the screen, then the CIC restarts by itself. Leave the stick and the ignition alone
   until then. If it says "INSTALL FAILED", the reason is on the screen and the car stays as it was.
5. Take the stick out, connect Android Auto and start a route in Google Maps. After a cold start it can take up to 3 minutes.

**v1.6:** the CIC's **Settings** now have **HUD Settings**, with everything from the [table above](#options-from-v16-on), and logs and the version.

**v1.4 and v1.5:** the Multimedia menu now has **HUD Android Auto**. There you set the bar, the street name for F models and the logs. The last lines say what the
current status is, for example "BMW's navigation is active and goes first".

**Boost gauge (only the M57 with DDE 6):** with v1.6 on the page HUD Settings. With v1.5, before you plug the stick in, put an empty file `boost.on` into its folder `HUD`. `boost.off` takes it away
again. `arrows-own.on` works the same way, see [options](#options-from-v15-on).

**Logs:** tick "Write logs" or "Logs", drive, plug the stick in again. They are then in `HUDLOGS`. Look through them before you pass them on, they can contain
street names.

**Way back:** put an empty file `REMOVE.txt` into the main folder of the stick and plug it in. Do this before you install CarPlay or another
version of AAPlugin, too.
