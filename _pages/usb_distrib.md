---
permalink: /usb_distrib/
layout: single
title: "5V USB distrib"
category: "Power supply"
toc: true
toc_label: "ToC"
toc_icon: "cog"
header:
  overlay_color: "#5e616c"
  overlay_image: /assets/images/USB_distri-top.png
---

![USB distrib top](/assets/images/USB_distri-top.png)

# USB distribution board

Double USB receptacle to power 5V usb devices out of your eurorack case.

Usefull for lamps, external sequencer or anything you need really.

Rated up to 3A, but make sure your PSU can handle your needs. 

Watch out when connecting the 5V and GND, as an inversion might damage/fry the equipment connected to the USB plugs.

## Schematics

![USB distrib schematic](/assets/images/USB_distri--Schematic.svg)

## BoM

[See bom](/assets/bom/USB_distri_V1.0--iBoM.html)

You can donwload the bom in excel format [here](https://github.com/BleepSound/usb-distrib/releases/download/v1.0/USB_distri_V1.0--BoM.xlsx)

## Build Informations

Solder first J3 (the terminal block), then put in place on J2 and J1 (the USB receptacles). Fasten the standoffs (use 12mm ones) between the front panel and the board, then solder J1 and J2 once everything is properly aligned.

## Images

![3D USB distrib(front)](/assets/images/USB_distri-3D_top.png)

![3D USB distrib(back)](/assets/images/USB_distri-3D_bottom.png)

![3D USB distrib(iso)](/assets/images/USB_distri-3D_top30deg.png)

## Download

Follow this link if you want to dowload the latest version of gerber files, schematic, kicad files...

:arrow_down: [**Download**](https://github.com/BleepSound/usb-distrib/releases)

[![CC BY-SA 4.0][cc-by-sa-shield]][cc-by-sa]

This work is licensed under a
[Creative Commons Attribution-ShareAlike 4.0 International License][cc-by-sa].

[![CC BY-SA 4.0][cc-by-sa-image]][cc-by-sa]

[cc-by-sa]: http://creativecommons.org/licenses/by-sa/4.0/
[cc-by-sa-image]: https://licensebuttons.net/l/by-sa/4.0/88x31.png
[cc-by-sa-shield]: https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg