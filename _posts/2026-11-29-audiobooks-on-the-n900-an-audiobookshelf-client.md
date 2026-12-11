---
layout: post
title: "Audiobooks on the N900: a client for Audiobookshelf, with chapters and a sleep timer"
author: elPytel
tags: [n900, maemo, audiobooks, audiobookshelf, python, cmus]
---
[Audiobookshelf](https://www.audiobookshelf.org/) is a self-hosted server for audiobooks and podcasts, and it keeps your place in every book, whatever device you listen on. The N900 is a good audiobook player (a keyboard-less
pocket device with a headphone jack and weeks of standby), so I wanted it to talk to the server I run at home. This is **Audiobooks**, a touch window for it, plus a terminal client, both in Python.

| | | |
|---|---|---|
| ![The list of books with covers]({{ '/assets/audiobooks/list.png' | relative_url }}) | ![The details of a book]({{ '/assets/audiobooks/book.png' | relative_url }}) | ![The player]({{ '/assets/audiobooks/player.png' | relative_url }}) |
| The library: covers, authors, lengths, how far you got | A book: Listen, or Download for later | The player: big buttons, chapters, sleep timer |

| | |
|---|---|
| ![The list of chapters]({{ '/assets/audiobooks/chapters.png' | relative_url }}) | ![The sleep timer]({{ '/assets/audiobooks/sleep.png' | relative_url }}) |
| The chapters: tap one to jump to it | The sleep timer: 10 minutes to an hour and a half, or the end of the chapter |

(The books on the screenshots are made up for a demo server; nothing on them is real.)

## Why a new client

The clients that exist for a terminal are [Toutui](https://github.com/AlbanDAVID/Toutui) (Rust) and [pine](https://github.com/Thelost77/pine) (Go, plays through mpv). Both need a newer kernel and C library than the 2.6.28 and glibc 2.5 of Maemo 5, and mpv is not
on the phone. A Python client was not to be found. The phone has Python 3.11 with a current OpenSSL, so a client that uses only the **standard library** (no pip, no dependencies) is the natural fit, and the same files run on a PC.

## What it does

- **Browse and search** the libraries of your server (the library picker lists those with books), with the **covers**, the author, the length and your progress, in a list that scrolls with a finger and loads more books as you go.
- **Listen:** tap a book, tap Listen. Your position comes from the server, so you go on exactly where you stopped on another device, and **the position goes back every minute and when you stop**. The time you really listened (pauses do not count) is reported too, so the statistics of the server are right.
- **Download** a whole book for later, without the network. The files go to the **memory card, into a folder you can see**: `MyDocs/Audiobooks/<author>/<title>/`, with the cover and the files named `01 - ...mp3`, so any other player can open them too. An interrupted download carries on where it stopped.
- **Chapters:** the previous and next chapter on big buttons, and a list of all of them to jump to. The player has **big touch buttons**, one plate each and a thumb tall. A book that has no chapter marks (a lot of them are just a folder of mp3 files) uses its files as chapters.
- **A sleep timer**, because I read before sleep: 10 minutes to an hour and a half, or *the end of the chapter*. It pauses the book and reports the position to the server at once, and the time that is left shows in the player.
- The **terminal client** `abs-cli` does the same from a shell (`abs-cli ls`, `search`, `continue`, `info`, `download`, `play`), and it was how everything was tried first, on the PC, against a fake server.

## The windows

Everything is a view on the **native window stack** of Maemo 5 (Hildon stackable windows), so the Back arrow in the title bar does what you expect: the list, a book, the player, the list of chapters and the sleep timer are layers one above another, and the book goes on playing when you go back to the list.
Two things I learned about Hildon on the way: a button that gets a fixed height from the program is drawn by the theme **twice** (a plate and a piece of another one), so the big buttons use the size that Hildon itself calls *thumb height* instead; and the font of the phone has no triangles for play and next (▶ ▸), but it has **« » ► ♪ √**, which is what the labels use.

## How it plays, and what did not work

The plan was to stream the book with `mplayer`, which is on the phone. **It crashes with a segmentation fault right after it starts**, with any options, as root or as the user, with or without a terminal. It may have been broken
since the last update of the system, I did not find out. A look at what else is there: **GStreamer** plays local files, `ffmpeg` is the build of this project (the one that plays YouTube in
[nplay]({{ '/packages/nplay/' | relative_url }})), and [cmus]({{ '/packages/cmus/' | relative_url }}) is a music player that uses that ffmpeg and PulseAudio and can be **driven from the outside with `cmus-remote`**.
I let it play a book through the remote: the position runs, a jump to the middle of the file works, pause works. cmus is the player.

There was one more surprise: **neither cmus nor that ffmpeg can open an `http://` address**, because the ffmpeg of the project is built without network protocols on purpose (the programs download with `curl` or Python, which is smaller and has TLS that works). So
the client downloads the file of a book first and plays it from the card. This turned out to be a better design than streaming would have been: seeking has no delay, a network drop does not stop the book, and what you download once stays. The client fetches **the next file in the
background while you listen to the current one**, so you wait only for the first file. A file of 20 MB (33 minutes of a book) took 42 seconds over my Wi-Fi, about 47 times faster than it plays.

cmus insists on a terminal, so the client starts it in a detached `screen` session, and closes it again when you stop, unless it was already running for you.

**The volume** was the last problem: the volume item of the status menu did not change it. PulseAudio on the phone keeps a volume for the *role* of a stream, and the status menu sets the one for the role `x-maemo`; cmus gives its stream the role `music`, which sits at 100 % on its own. The cure is to start
cmus with the restore id of the role `x-maemo` (`module-stream-restore.id=sink-input-by-media-role:x-maemo`, the same trick that [nplay]({{ '/packages/nplay/' | relative_url }}) uses). Then the status menu rules the volume of the book.

## Where things are kept

| What | Where |
|---|---|
| Your login (the server and a **token**; the password is never stored) | `~/.config/abs-client/config.json`, mode 600 |
| Downloaded books | `MyDocs/Audiobooks/<author>/<title>/` (the audio, `cover.jpg`) |
| The data of a downloaded book: title, author, narrator, series, description, **chapters**, the list of files | `book.json` in the same folder |
| Covers for the lists | `~/.cache/abs-client/covers/` |

Keeping `book.json` next to the files means that a book is **a folder that describes itself**: you can copy it to another phone, and the list of books on the card is built from these files without the server.

## It is tested, as far as I could

The logic is covered by 56 tests that run against a **fake Audiobookshelf server** with made-up books (login, libraries, search, resume of an interrupted download, a server that ignores `Range`, files and chapters, the progress that is sent, the sleep timer on a fake clock), a fake `cmus-remote` and a fake `mplayer`.
`make test` on the phone then also starts the **real cmus**, plays a quiet tone, seeks, pauses and closes it. The windows were looked at in my emulator and tried on the phone with real books: the chapter is downloaded first, then it plays, and the books on the card play. The player with the chapters and the sleep timer was added after that and tried on the phone as well.

## Install it

After [adding the repository]({{ '/guide/software-setup/' | relative_url }}), on the phone as root:

```bash
apt-get install abs-client      # brings cmus, screen and the hildonlite library
```

Start **Audiobooks** from the menu. On the first start it asks for the address of your server (the one of the web page, for example `http://192.168.1.10:13378/audiobookshelf`), the user and the password. The terminal client is `abs-cli login <address> <user>`, and both use the same login.

## What is missing

- **Podcasts** work since version 0.7.0, and since 0.8.0 a podcast is listened to like a book whose **chapters are the episodes**: the list of a podcast opens at the episode you are on, and when one ends the next one goes on by itself (the player has the buttons, a list and a slider for the episodes, one for the whole podcast, and the next episode is downloaded while you listen). The order (oldest first or newest first) is in the menu.
- A book on the card cannot be played **without the server** yet, because the position is kept with a session on the server. It is the next thing to do (and then the position would be sent when the phone is back on the network).
- Bookmarks, the speed of reading and a fade-out at the end of the sleep timer.

The sources are in [n900-resurrection/abs-client](https://github.com/n900-resurrection/abs-client) (MIT). If you use Audiobookshelf and an N900, I would like to hear how it goes with a library bigger than mine.
