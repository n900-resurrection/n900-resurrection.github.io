---
layout: post
title: "The sensors of the N900: a level, a shake counter and a light meter"
author: elPytel
tags: [n900, maemo, python, gothi, sensors, accelerometer]
---
A phone from 2009 has fewer sensors than today's, but the N900 has a few, and all of them can be read from a normal shell without root. I put them into a module of [gothi](https://github.com/n900-resurrection/n900-gothi) (the Flipper-style interface from the [last post]({% post_url 2026-11-26-gothi-a-flipper-zero-style-interface-for-the-n900 %})): **Sensors**, in the menu Modules since gothi 0.15.0. It only reads, nothing is written to the sensors, and it reads only while one of its screens is open.

## What is there

| sensor | where it is read | what it gives |
|---|---|---|
| accelerometer (`lis302dl`) | `/sys/bus/i2c/drivers/lis302dl/3-001d/coord` | `x y z` in mg, 1000 = 1 g |
| ambient light (`tsl2563`) | `/sys/class/i2c-adapter/i2c-2/2-0029/lux` | lux |
| proximity | `/sys/devices/platform/gpio-switch/proximity/state` | one bit, not a distance |
| keyboard slide, lock, lens cover, headphone jack, camera buttons | `/sys/devices/platform/gpio-switch/*/state` | open / closed, connected, active |

What is **not** there: a gyroscope, a compass and a barometer. So there is no heading and no height, and the accelerometer gives the tilt and the shakes, not the speed of a rotation. The file called `coord` is the accelerometer, not a gyroscope.

## The screens

| overview | level | accelerometer |
|---|---|---|
| ![Overview]({{ '/assets/sensors/overview.png' | relative_url }}) | ![Level]({{ '/assets/sensors/level.png' | relative_url }}) | ![Accelerometer]({{ '/assets/sensors/acc.png' | relative_url }}) |

| light | switches |
|---|---|
| ![Light]({{ '/assets/sensors/light.png' | relative_url }}) | ![Switches]({{ '/assets/sensors/switches.png' | relative_url }}) |

- **Overview:** everything on one page: the acceleration in mg and g, how the phone lies, the light and the switches.
- **Level:** a bubble level with the tilt of the two axes in degrees. OK (or a tap) says "this is level" and remembers it. The back of the phone is not perfectly flat, so the zero is only as good as the surface it was set on; the bubble itself is convincing.
- **Accelerometer:** the strength of the acceleration over the last seconds as a small graph (the dotted line is 1 g), the three axes and a **shake counter** (a reading above 1.8 g, at most two a second). It counts shakes well.
- **Light:** lux, a logarithmic bar (the eye is logarithmic too), a word (dark, dim, indoor, bright, sun) and the last minute as a graph zoomed to what happened in it.
- **Switches:** the state of each switch and a **log of changes**: slide the keyboard, cover the lens, plug the headphones, and a line with the time appears. That is also a quick way to see which hardware switches the phone has.

The screenshots above were rendered on the PC with the same code and made-up readings (the phone shows the same pixels).

## What I found out

- The accelerometer file says `enable: off`, and the readings still come and are fresh. The readings jump by about ±18 mg: that is one step of the sensor, not noise.
- The axes are those of the screen: **x to the right, y down, z into the display**. Lying face up the phone reads about z = -920. The sensor gives the *reaction* to gravity, so a positive value means that side is higher, and the bubble goes to the high side as in a real level.
- The light sensor refreshes about twice a second; the module reads five times a second, which is enough.
- The proximity sensor reads `closed` when something covers it. A phone in its case is "closed" all the time, so a case makes it useless.
- I did not find out whether the keyboard slide is really a Hall sensor or a plain contact; the system only says `open` or `closed`.

## How it is made

The data code is `gothi/sensors.py`: small functions over the text of the files (parsing, the tilt angles, the position of the bubble, the light words, a shake detector, a ring buffer for the graphs) and a sampler that reads the few files from the `tick()` of the screen on top. A read takes well under a millisecond, so no thread is needed. The sysfs root is a parameter, so the tests build a fake tree of files and run without a phone: 29 tests for this module, 191 for all of gothi on the PC and 29 on the phone (they only read).

Next to it, gothi 0.14.0 got two more bundled modules: a **flashlight** (the flash LED as a torch, with an auto-off after 15 minutes) and a **Bluetooth scan** (the discoverable devices around, like the Wi-Fi scan). The flashlight uses only the torch mode of the flash chip and never the flash; the README has a warning with the estimated currents.

The code is in [n900-resurrection/n900-gothi](https://github.com/n900-resurrection/n900-gothi); the issue with the plan is [#20](https://github.com/n900-resurrection/n900-gothi/issues/20). Later maybe: tilt to scroll a list, shake as a gesture and an automatic brightness from the light sensor.
