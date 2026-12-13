---
layout: post
title: "Palm OS on the N900: PumpkinOS with a Graffiti area"
author: elPytel
tags: [n900, maemo, palmos, pumpkinos, emulator]
---
Once there was an official way to run Palm applications on Nokia's Linux tablets: **Garnet VM** from Access, the company that owned Palm OS. It came out
[for the N770, N800 and N810 in 2007](https://www.osnews.com/story/18925/access-palm-os-now-available-for-nokia/), and an
[N900 version followed in 2010](https://www.palminfocenter.com/news/6416/updated-garnet-vm-for-nokia-n900/). Access no longer offers it, and I did not find
a copy of the N900 package.

![Garnet VM on an N900 with the keyboard open]({{ '/assets/Garnet%20VM/nokia-n900-garnet.jpg' | relative_url }})

*Garnet VM on the N900. Photo: [Palm Infocenter](https://www.palminfocenter.com/news/6416/updated-garnet-vm-for-nokia-n900/).*

So I took [PumpkinOS](https://github.com/migueletto/PumpkinOS) instead. It is not an emulator of a Palm device but an open source (GPL v3) re-implementation
of Palm OS, so it **needs no ROM**. It is now in the repository, together with a downloader of Palm applications. Treat it as an **experiment**.

![PumpkinOS on the N900 in portrait: the Launcher with a few installed applications, the Graffiti area and the buttons]({{ '/assets/palmos/launcher.png' | relative_url }})

## Install

On a phone with the [repository]({{ '/packages/' | relative_url }}) set up (see the [software setup guide]({{ '/guide/software-setup/' | relative_url }})),
as root:

```bash
apt-get update
apt-get install pumpkinos palmdb
```

## What it took

PumpkinOS was built for the N900 against its old glibc 2.5 and SDL2. Our changes are in
[the `n900` branch of a fork](https://github.com/n900-resurrection/PumpkinOS/tree/n900):

- **It quit without a word.** It asked SDL for an accelerated renderer, which it did not get. Software rendering fixed that.
- **One function was missing** in the old glibc; it only names threads, so it can go.
- **Opening a window took seconds.** Clearing a window was done pixel by pixel, with the screen locked for every single one. Filling whole lines at once
  brought it from 5.5 to 0.4 seconds (measured in the debug build).
- **No Home key** on the N900 keyboard: I added Ctrl + H.
- **Portrait with Graffiti:** a 320x320 application area with the input pad below it, scaled up to the 480x800 screen.
- **Typing and Graffiti did nothing** in this mode. The key presses and strokes did not reach the application. Now both the keyboard of the N900 and
  Graffiti work.
- **A crash that was not a crash:** Home, pressed in the Launcher, quit the whole of PumpkinOS. It does not any more.

## What works, what does not

- It starts in under ten seconds.
- The Launcher, Preferences and eReader run.
- Applications downloaded from PalmDB install and appear in the Launcher.
- **It is slow and it stutters.** Scrolling text in eReader answers after about a second and a half. Making it faster on this hardware is
  [the next thing to do](https://github.com/n900-resurrection/nokia-n900-apps/issues/21).
- Not every application runs. Acid Freecell stopped right away with "Can't Find ADB" when I tried it, and Opera Mini needs a Java virtual machine that is not
  there.
- At the start it may warn that an external ARM emulator was not found. Some applications with ARM code then run slower.

## Using it

- Start **PumpkinOS** from the menu. It opens in portrait with the Graffiti area; `pumpkinos --landscape` in a terminal gives the wide layout.
- Put `.prc` and `.pdb` files into `MyDocs/palm/`. They are installed at the next start.
- Ctrl + H or the house icon returns to the Launcher.

## PalmDB on the phone

[PalmDB](https://palmdb.net/) collects old Palm software. The new [palmdb](https://github.com/n900-resurrection/palmdb) package browses it from the phone:
`palmdb-hildon` with fingers, `palmget` in a terminal. You can search, pick a category, look at the preview of an application and download it. Its Palm
databases go straight to `MyDocs/palm/`, and what you already have is marked with a tick.

| | |
|---|---|
| ![The list of applications in palmdb-hildon, one marked as installed]({{ '/assets/palmos/palmdb-list.png' | relative_url }}) | ![The page of one application with its preview and files]({{ '/assets/palmos/palmdb-app.png' | relative_url }}) |
| The list, with a tick at what is installed | One application: preview, description, files |

The pictures show a **made-up site** that I use for testing, not the real PalmDB.

The names of all 1672 applications arrive in one request, in about nine seconds over Wi-Fi, and are kept in SQLite. After that a search takes less than a tenth
of a second.

PalmDB calls its files abandonware, which is not a licence: check what you download, and prefer freeware from its authors.
