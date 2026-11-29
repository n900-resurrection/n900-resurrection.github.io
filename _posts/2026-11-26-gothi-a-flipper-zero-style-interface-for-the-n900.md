---
layout: post
title: "gothi: a Flipper Zero style interface for the N900"
author: elPytel
tags: [n900, maemo, python, sdl2, flipper, gothi, gps, wifi, infrared, fm]
---
*Work in progress: written while the app keeps growing.*

The **Flipper Zero** has a charming interface: a 128×64 one-bit screen, six buttons and a dolphin who lives in the menu. The N900 has no Sub-GHz radio, no NFC and no RFID, so it cannot be a Flipper. But it has a battery gauge, Wi-Fi, GPS, an FM transmitter and a keyboard, and the interface would suit all of them. **gothi** is that interface, written in Python for the Nokia N900. The name comes from an earlier project of mine, [RPi_Zero_Gothi](https://github.com/elPytel/RPi_Zero_Gothi), the same idea on a Raspberry Pi Zero with a tiny OLED.

![The main menu of gothi]({{ '/assets/gothi/menu.png' | relative_url }})

## What it is today

A menu with the original icons, a clock, the battery (percent, voltage, capacity, charging state from `hal-device`), a key test, **the dolphin**, the settings (colour, screen, touch, volume, brightness, Wi-Fi, Bluetooth) and a menu of **modules**: a file server switch, an SSH switch, a time sync, the GPS, a **Wi-Fi scan**, a question-answering dolphin, an FM transmitter and an infrared remote. The code is [n900-resurrection/n900-gothi](https://github.com/n900-resurrection/n900-gothi) (version 0.13.0 as I write this); it installs as the package `gothi` and needs `python3-pysdl2`, which is new too. The packages are built so that the same source gives the same bytes, and the repository is signed in none of them yet (that is an [issue](https://github.com/n900-resurrection/n900-repository/issues/1)).

## Two ways to control it

With the **keyboard slid out**, the screen fills the display (128×64 scaled six times) and the arrows, Enter and Backspace work as the buttons of the Flipper. With the **keyboard closed**, the screen takes the left side and the right side shows a cross and a Back button for the touch screen. The mode follows the slider of the phone by itself.

Since 0.11 the **screen itself** can be touched too, also with the keyboard slid out (a switch in Settings, *Tap the screen*, off by default): a tap on a row selects it, a second tap opens it, a tap on the title bar is Back, and a finger that moves scrolls the list. Lists that are remote controls open at the first tap. It works better than I expected; the thresholds (what is still a tap) may need tuning, and the OK in the middle of the touch cross is still small.

![Touch layout: the screen on the left, the cross and the Back button on the right]({{ '/assets/gothi/menu-touch.png' | relative_url }})

## The graphics are the real ones

I did not redraw anything. The graphics and the animations come from the [Flipper Zero firmware](https://github.com/flipperdevices/flipperzero-firmware) and gothi reads them **in the format of the firmware**: the one-bit PNGs, the `meta.txt` of an animation (frame order, frame rate, which frames are passive and which active, the speech bubbles) and the `manifest.txt` (weight, level and mood in which an animation may appear). When the Flipper team adds new animations, they work after fetching the new files.

Pillow and NumPy do not exist for Maemo 5, so the PNG decoder is my own (under 90 lines; I checked it against Pillow on all 1276 PNGs of the firmware, the result is identical). The screen is a plain array of pixels, SDL 2 only shows it.

The dolphin plays an animation of the firmware and **OK** makes it do the active part, with its speech bubbles:

![The boxing dolphin]({{ '/assets/gothi/bubble-boxing.png' | relative_url }})

![My dude]({{ '/assets/gothi/bubble-my-dude.png' | relative_url }})

The bubbles are an approximation of how the firmware draws them (the position of a few is still off, one is cut at the top edge).

## A dolphin that levels up

I read how the firmware does it, and implemented the same rules. Using the apps gives the dolphin **XP**; there are three levels (300 and 1800 XP); every group of apps gives at most 20 XP a day, and the day starts at 5:00. If you leave it alone, its **butthurt** (mood) grows by one every 48 hours, up to 14, and every day of use lowers it again by at most four. A sad dolphin plays sad animations. In **Settings** there is a *Happy mode* switch for those who do not want to see that.

![Dolphin stats: level, XP and mood]({{ '/assets/gothi/stats.png' | relative_url }})

The numbers are not in the code. A file `rules.json` holds the thresholds, the limits, the butthurt rules and the list of *deeds* with their XP, and you can override any value in `~/.config/gothi/rules.json`: make the levels come faster, or give XP for something new. Every module brings its own deeds, so a new module gets its XP without a change in the code.

## The screen can be taller

The Flipper screen is 2:1, the N900 display is 5:3. A setting lets gothi use the whole height (128×80) and draw the animations with a black border, so nothing is stretched. The menus then show more rows.

![The taller screen with the stats]({{ '/assets/gothi/stats-tall.png' | relative_url }})

The colour is set in **Settings** too, as the display of the N900 tints everything a little green: pure orange is as saturated as it gets there, so it is the default.

![Settings]({{ '/assets/gothi/settings.png' | relative_url }})

## Settings: volume, brightness, Wi-Fi, Bluetooth

The basics of the phone are in the **Settings** of the default app, after the colour and the screen: volume (the master of PulseAudio, `amixer`), brightness (the GConf key of the display, which the system applies), Bluetooth (`hciconfig`) and Wi-Fi (the script of the `wifi-switcher` package, which the gothi package only recommends: without it that entry is simply not shown). Left and Right change a number, OK switches a switch. The list scrolls when it does not fit: the number of rows is worked out from the height of the screen.

| Settings | Volume | Wi-Fi |
|---|---|---|
| ![Settings with the modules]({{ '/assets/gothi/settings-modules.png' | relative_url }}) | ![Volume]({{ '/assets/gothi/volume.png' | relative_url }}) | ![Wi-Fi]({{ '/assets/gothi/wifi.png' | relative_url }}) |

The brightness works on my phone. Still missing: the list of known Wi-Fi networks and connecting to one (the connection manager of Maemo is `icd2` over D-Bus, and there is no python-dbus on the phone).

## Modules

Not everything should be built into the app. A **module** is a folder with a small file `module.json`, installed by its own `.deb` into `/opt/gothi/modules/` (or by hand into `~/.config/gothi/modules/`), and it appears in gothi after the next start. Most modules need **no Python at all**, only shell commands, in five kinds (and a sixth, `python`, for the rest):

- **switch**: on and off of a service (shows ON or OFF, OK toggles, extra lines such as the address),
- **action**: runs one command and shows what it printed,
- **level**: a number that Left and Right change (the volume and the brightness above are modules too, bundled in the gothi package),
- **monitor**: a command that runs while the page is open and keeps the page up to date,
- **ask**: a question typed on the keyboard, an answer in a speech bubble of the dolphin.

A switch may also carry a number on the same screen, a question asked before it starts, a timer that switches it off again even when gothi is closed, and its own words for on and off.

A module that fails to load is shown as a line in the menu and the rest works; a module can say which tools it needs, and without them it is left out. Several modules exist so far, each in its own repository:

- [gothi-copyparty](https://github.com/n900-resurrection/gothi-copyparty): a switch for the file server. It shows *starting* until the server really answers (it takes about 17 seconds), then the address and the users with their passwords.
- [gothi-ssh](https://github.com/n900-resurrection/gothi-ssh): a switch for the SSH server, handy for switching it off on a public network.
- [gothi-timesync](https://github.com/n900-resurrection/gothi-timesync): sets the clock over NTP with our `ntp-sync` and shows what it did.
- [gothi-gps](https://github.com/n900-resurrection/gothi-gps): the GPS, below.
- [gothi-tiny](https://github.com/n900-resurrection/gothi-tiny), [gothi-fmtx](https://github.com/n900-resurrection/gothi-fmtx) and [gothi-ir](https://github.com/n900-resurrection/gothi-ir): further down.

**Wi-Fi scan** is bundled in the gothi package, because it needs nothing but the stock system.

| file server | SSH | time sync |
|---|---|---|
| ![File server]({{ '/assets/gothi/fileserver-on.png' | relative_url }}) | ![SSH]({{ '/assets/gothi/ssh-on.png' | relative_url }}) | ![Time sync]({{ '/assets/gothi/timesync-done.png' | relative_url }}) |

The screenshots of the modules use made-up addresses and passwords.

## Ask the dolphin

The module [gothi-tiny](https://github.com/n900-resurrection/gothi-tiny) puts [TINY](https://github.com/n900-resurrection/nokia-n900-apps/tree/master/apps/tiny) into the menu: a neural network with 367,000 weights that reads and writes letter by letter and knows about 3,500 facts (countries and capitals, chemical elements, animals, space, simple sums, a few words in other languages). You type a question on the keyboard, press Enter, and the answer comes letter by letter in a speech bubble over a dolphin animation. On questions it does not know it answers confidently and is wrong, which is half of the fun.

![Ask the dolphin: an answer of TINY]({{ '/assets/gothi/tiny-answer.png' | relative_url }})

## Wi-Fi scan

The module in the gothi package lists the networks the phone hears: the strongest first, with the security and the level, a detail page, a chart of the 2.4 GHz channels with the quietest one marked (the N900 has no 5 GHz), a summary and the list of the networks saved in the phone. It is passive: it only reads what the access points announce.

| networks | a network | channels |
|---|---|---|
| ![Networks]({{ '/assets/gothi/wifi-scan-networks.png' | relative_url }}) | ![A network]({{ '/assets/gothi/wifi-scan-detail.png' | relative_url }}) | ![Channels]({{ '/assets/gothi/wifi-scan-channels.png' | relative_url }}) |

One thing I learned: `iwlist wlan0 scan` as a normal user does **not** scan, it only prints the results of the last scan, often one network. A fresh scan needs root, so the package installs a single narrow `sudo` rule for exactly that command (and the module falls back to the old results without it). The code that reads the scan (`gothi/wifi.py`) is a library that other modules can use; a wardriving module that logs the networks with the GPS position is the plan. The networks in the screenshots are made up.

## The FM transmitter and the infrared remote

The N900 can transmit on FM and send infrared, both through drivers that are already in the kernel.

- [gothi-fmtx](https://github.com/n900-resurrection/gothi-fmtx): a switch for the FM transmitter with a frequency on the same screen, a question before it starts (it radiates) and a timer that switches it off after a while, also when gothi is closed. Honest state: the tests only read, **the transmitter has not been switched on yet**; that needs a receiver at hand and the frequency range allowed where I am.
- [gothi-ir](https://github.com/n900-resurrection/gothi-ir): infrared remotes from **Flipper `.ir` files**. The N900 only sends (the `lirc_rx51` driver), so the files come from a Flipper or from the public collections of them; drop them into a folder on the phone and they are listed by brand and model. It controls my Samsung monitor. A remote opens as a **page like a real remote control** (since gothi-ir 0.2.0): Power and Source on top, a cross with OK, rockers for the volume and the channels (the word between the two halves is Mute, or the last channel), Back, Home and Menu below, and pages for the digits and for the buttons that did not fit. The buttons are put on the page by their names, so a Flipper file made by someone else mostly lands in the right places; a small file next to it can move them.

On the touch screen a button sends the moment the finger lands, and a finger held on an arrow or a rocker repeats it; Power needs a long press so that a pocket cannot switch the monitor off. With the keyboard slid out the phone is the remote: arrows and Enter, digits, `+` `-`, `m` and a few letters for the rest. Touch and the arrows with Enter work on the phone; the other keys and the repeat on a real monitor are still being checked ([issue](https://github.com/n900-resurrection/n900-gothi/issues/19)).

| remotes | the remote | digits | more |
|---|---|---|---|
| ![Remotes]({{ '/assets/gothi/ir-remotes.png' | relative_url }}) | ![The remote page]({{ '/assets/gothi/remote-main.png' | relative_url }}) | ![Digits]({{ '/assets/gothi/remote-numbers.png' | relative_url }}) | ![More buttons]({{ '/assets/gothi/remote-more.png' | relative_url }}) |

## The GPS

The N900 has a GPS, but the Maemo way to read it is `liblocation`, and the only language that has a binding for it is the Python 2.5 of Maemo. So the module is a small Python 2.5 helper that prints blocks of lines, and gothi (Python 3) shows the last block while the page is open. When you leave the page the helper is stopped and the GPS goes off again, so it does not drain the battery.

What I found out: the GPS was **switched off in the system settings** (`gps-disabled` in GConf), which makes every start fail with a "system" error, a likely reason why it so often "never works". The helper turns the switch on for the run and puts it back afterwards; it uses the satellite method only, so nothing is sent to a server. It shows a position only with a real fix, never the last position that the system remembers.

| searching | fix |
|---|---|
| ![No fix]({{ '/assets/gothi/gps-nofix.png' | relative_url }}) | ![A fix]({{ '/assets/gothi/gps-fix.png' | relative_url }}) |

Honest state: indoors there is nothing to see, so I took it outside. Between blocks of flats it saw 3 satellites, in a car park 9-10, but the fix stayed at "none". The likely reason is a **cold start**: the GPS chip knows neither the time nor where the satellites are, and the system normally gets that from an assistance server over the network. Nokia's server (`supl.nokia.com`) is gone, so the phone has to find everything from the satellites alone, which takes 5-15 minutes in the open. The page now shows the search time and a hint about it. The screenshot with a fix has made-up data.

### A-GPS (not tested yet)

gothi-gps 0.2.0 has a second entry, **GPS (A-GPS)**. It lets the system's location daemon ask a SUPL assistance server (the setting is in GConf, the default is a public one, and `--assisted host:port` picks another). That server then learns that this phone asks and roughly where it is (the network cell), so this is the one place where the module talks to the network; the plain "GPS" entry still sends nothing. The settings that the entry changes are put back when the page closes.

I also looked at the idea of using the satellite data that Garmin watches download: those files (EPO) are in a format for the chips of another maker, so the N900's chip cannot use them. Only the standard SUPL way is left. It is not yet tried outdoors (it started to snow); it is an [issue](https://github.com/n900-resurrection/n900-gothi/issues/18) and the result will go here.

## Not done yet

The screenshots here were rendered on the PC with the same code (the phone shows the same pixels). Still to test on the phone: the long runs, the memory use and the automatic switching of the layout with the slider. Next: a **GPS fix outdoors** (with and without A-GPS), connecting to a saved **Wi-Fi network** from the list, **wardriving** (networks with the GPS position and statistics), signal bars in the list of networks, the **FM** receiver, opening the last remote directly and the **USB host** modules; they are in the [issues](https://github.com/n900-resurrection/n900-gothi/issues).

*Graphics and animations: Flipper Devices Inc., GPL-3.0, fetched from the firmware repository. gothi is not affiliated with Flipper Devices. The code is MIT.*
