Welcome to the jiran-breakoff wiki!

Jiran - is a 6x4 matrix ergo keyboard with additional 3 thumb and 1 pinky keys.

Jiran was designed to increase typing speed and protect hands from tunnel syndrome.
Jiran contain all cyrillic alphas.

## Features
* Powered by [QMK firmware](https://docs.qmk.fm/#/)
* Works on Pro Micro or [nRFMicro](https://github.com/joric/nrfmicro)
* Digital row and pinky key are breakaway
* Supports all kind of switches (MX, Apls, Choc)
* Supports 2 and 5 pin mount for switches
* Supports MillMax socket
* Supports 1 color in switch led backlight
* Halves work via serial or i2c

## Layout
You can see default layout here: [keyboard-layout-editor.com](http://www.keyboard-layout-editor.com/#/gists/0547cd126f61f8c3f76b0a9952901da4)

You can modify layout and make pull request in my [QMK repository](https://github.com/Ladniy/qmk_firmware/tree/master/keyboards/jiran), please follow the [rules.](https://docs.qmk.fm/#/newbs_building_firmware)
<img src="https://i.imgur.com/6in9lCE.png"/>

## Firmware
Setup firmware build environment following the instructions [here.](https://docs.qmk.fm/#/newbs_getting_started)

You need to clone my [QMK repository](https://github.com/Ladniy/qmk_firmware).

Then you need to build firmware:
```
make jiran:default
```
If everything fine flash firmware to **both** pro micros:
```
make jiran:default:avrdude
```
When you see this log in console push the reset switch.
```
* The firmware size is fine - 18754/28672 (65%, 9918 bytes free)
Detecting USB port, reset your controller now...
```
## Building
BOM: