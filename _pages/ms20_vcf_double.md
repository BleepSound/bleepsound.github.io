---
permalink: /ms20_vcf_double/
layout: single
title: "MS20 VCF double"
category: "Filters"
toc: true
toc_label: "ToC"
toc_icon: "cog"
header:
  overlay_color: "#5e616c"
  overlay_image: /assets/images/MS20-VCF-top.png
---

![MS20-VCF-top](/assets/images/MS20-VCF-top.png)

MS20-VCF clone based on [BartonSynth](https://www.bartonmusicalcircuits.com/synthstuff.html#analog) version.

Size: 12HP

Two independant Sallen-key (MS-20 VCF style) filters.

Cutoff + Resonance, with a switch to chose low pass or high pass mode.

CV control on the filter cutoff, both CV inputs are normaled to one another, so you can control the cutoff of both filters with  just one CV signal.

The output of the first filter (top) is normaled to the input of the second one, effectivaly putting both filters in series. 
*If you plug a jack into the out of filter 1 (top), you will sever that link. Same if you put a jack in the input of filter 2 (bottom).*

Self oscilation if resonance pushed to maximum, can be adjusted with 2 trimmers :

- 1 trimmer for the sine wave amplitude (resVol)
- 1 trimmer for the level at which the knob for resonance starts the self oscillation (resLvl)

## Module Specs

Eurorack standard, 3U 12HP

|   rail   |      Power         |
|----------|:------------------:|
|   +12V   |        42mA        |
|----------|:------------------:|
|   -12V   |        40mA        |
|----------|:------------------:|
|    5V    |         0mA        |

## Schematics

You'll find only the first filter below, the second filter is exactly the same.

![double MS20-VCF schematic](/assets/images/MS20-VCF--Schematic.svg)

## BoM

[See bom](/assets/bom/MS20-VCF_V2.0--iBoM.html)

You can donwload the bom in excel format [here](https://github.com/BleepSound/ms20-vcf-double/releases/download/V2.0/MS20-VCF_V2.0--BoM.xlsx).

## Build Informations

Uses an SMD LM13700 because the DIP ones are not produced anymore, hence more expensive.

Regular build, I use ceramic capacitors but you can use film/polyester.

:warning: When building modules, work your way up from small to big (any SMD stuff first, then through hole stuff following that list):
- diodes
- resistors
- DIP chips
- capacitors (film/ceramic)
- Transistors
- Electrolytic capacitors

To solder the headers, place them and place both PCBs in their final position before fully soldering the pin headers/sockets.

For the next parts, always place them without soldering them on: 
- jacks, pots and switches that go throught the front panel

**For SynthShed kits:**
*Use the spline shaft pots as the cutoff pot (central one), and use the round shaft pots for res and CV attenuation*

Once placed, put the front panel in place, then fasten all components to it. Once this is done, you can solder everything.

## Images

![3D single MS20-VCF(front)](/assets/images/MS20-VCF-3D_top.png)

![3D single MS20-VCF(back)](/assets/images/MS20-VCF-3D_bottom.png)

![3D single MS20-VCF(iso)](/assets/images/MS20-VCF-3D_top30deg.png)

## Version

### V1.4
 - Functionnal, will work as is
 - previous layout which I think wasn't the best

### V2.0
 - Update front panel and pots positions
 - Change normalization btw inputs to put both filter in series
 - CV normalized to one another

## Download

Follow this link if you want to dowload the latest version of gerber files, schematic, kicad files...

:arrow_down: [**Download**](https://github.com/BleepSound/ms20-vcf-double/releases)

[![CC BY-SA 4.0][cc-by-sa-shield]][cc-by-sa]

This work is licensed under a
[Creative Commons Attribution-ShareAlike 4.0 International License][cc-by-sa].

[![CC BY-SA 4.0][cc-by-sa-image]][cc-by-sa]

[cc-by-sa]: http://creativecommons.org/licenses/by-sa/4.0/
[cc-by-sa-image]: https://licensebuttons.net/l/by-sa/4.0/88x31.png
[cc-by-sa-shield]: https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg