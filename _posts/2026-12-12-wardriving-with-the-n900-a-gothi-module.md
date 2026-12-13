---
layout: post
title: "Wardriving with the N900: a gothi module that maps the Wi-Fi around you"
author: elPytel
tags: [n900, maemo, gothi, wifi, gps]
---
The N900 has a Wi-Fi radio, a GPS receiver and a pocket-sized body. That is everything you need for wardriving: walk around, note which wireless networks you
hear and where. [gothi](https://github.com/n900-resurrection/n900-gothi), the Flipper Zero style interface for the phone, now has a module for it:
[gothi-wardrive](https://github.com/n900-resurrection/gothi-wardrive).

It is **passive only**. It writes down what access points announce to everyone anyway: name, security type, channel and signal strength. It never connects,
never sends anything of its own to a network and never uploads.

## The screens

| | | |
|---|---|---|
| ![The menu of the module]({{ '/assets/wardrive/menu.png' | relative_url }}) | ![A running session with its counters]({{ '/assets/wardrive/session.png' | relative_url }}) | ![Statistics with the share of open networks]({{ '/assets/wardrive/statistics.png' | relative_url }}) |
| The menu | A session: new and total networks, the position, the distance walked | Statistics: hidden and open networks, then security types and channels |

| | | |
|---|---|---|
| ![A graph of new networks over time]({{ '/assets/wardrive/growth.png' | relative_url }}) | ![The list of networks]({{ '/assets/wardrive/networks.png' | relative_url }}) | ![The detail of one network]({{ '/assets/wardrive/detail.png' | relative_url }}) |
| How the number of new networks grew | The networks, the last heard first | One network in detail |

The pictures are drawn by the code of the module from **made-up networks**. A screenshot of a real walk would show the names of my neighbours' networks.

## How to use it

On a phone with the [repository]({{ '/packages/' | relative_url }}) set up (see the [software setup guide]({{ '/guide/software-setup/' | relative_url }})),
as root:

```bash
apt-get update
apt-get install gothi-wardrive
```

It pulls in `gothi`, `gothi-gps` and Python 3.11. Then open **Modules / Wardriving / Session** in gothi and press OK.

- The session runs **in the background**. You can close gothi and lock the screen; stop it when you come home.
- It also records your route with the GPS track recorder of `gothi-gps`, so you get a GPX of the walk too.
- While stopped, **Up** and **Down** set the time between two scans, 5 to 10 seconds.
- It stops by itself after eight hours, or when the battery drops below 15 % and the phone is not charging.

A network is placed where its signal was the **strongest**, because that is where you were closest to it. **Export** writes a WiGLE CSV or a KML file for a
map into `MyDocs/gothi/wardrive/`. I wrote the WiGLE format from memory and have not checked it against their documentation, so do that before you upload
anything.

## What to expect

- **It has not had a proper walk yet.** The session and the screens are tested on the phone indoors, where there is no GPS position.
- **Give the GPS time.** On my walks with the track recorder the first position took seven to ten minutes, even with assisted GPS. Wait for "position ok"
  before you set off: networks heard without a position are counted, but they are not on the map.
- **Accuracy is modest.** The same street walked there and back gave two tracks that were mostly within a few tens of metres of each other. The altitude
  disagreed by up to 40 metres, so do not trust it.
- A scan may **disturb a Wi-Fi connection** the phone is using at the same moment.

## A date from 2007

The first walks gave tracks dated April 2007. GPS counts weeks in ten bits, so the counter starts again every 1024 weeks, and the old receiver software in the
N900 picks the wrong round. `gothi-gps` 0.3.2 adds the 1024 weeks back. If you have tracks with such dates, the positions are fine; only the time is off by
exactly 7168 days.

## Your data, and other people's

A list of network names with places is **personal data**: a name like a family name on a map says where somebody lives. Keep the database to yourself, think
twice before publishing an export, and check what your local law says about collecting it. The database is in
`MyDocs/gothi/wardrive/wardrive.db`; delete the file and it is gone.
