---
layout: post
title: "Roland synthesizer emulation notice"
description: "ROMs have been taken down."
authors: ["richardg867"]
---

Due to a DMCA takedown request from Roland, we've had to remove the ROMs required by **MT-32**, **CM-32L** and **CM-32LN** MIDI synthesizer emulation from the 86Box ROM set.

Without those ROMs, the aforementioned synthesizers will not show up on the MIDI output device list, and existing setups configured to use them will display a warning on startup. Should you wish to obtain the ROMs yourself, they must be placed at the following locations:

* `roms/sound/mt32/MT32_CONTROL.ROM`
* `roms/sound/mt32/MT32_PCM.ROM`
* `roms/sound/mt32_new/MT32_CONTROL.ROM`
* `roms/sound/mt32_new/MT32_PCM.ROM`
* `roms/sound/cm32l/CM32L_CONTROL.ROM`
* `roms/sound/cm32l/CM32L_PCM.ROM`
* `roms/sound/cm32ln/CM32LN_CONTROL.ROM`
* `roms/sound/cm32ln/CM32LN_PCM.ROM`

We apologize for the inconvenience.
