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
| Name                               | Value         | Package           | Count        | Optional  |
| :--------------------------------- | ------------: | :---------------- | -----------: | :-------- |
| [PCB](http://tiny.cc/8paalz)       |               |                   | 2            |           |
| [Basic Case](http://tiny.cc/8paalz)|               |                   | 1            |           |
| [Bumpons](http://ali.onl/1yU1)     |               |                   | 12           |           |
| [Standoff](http://ali.onl/1yTR)    | 3mm           | M2                | 10           |           |
| [Standoff](http://ali.onl/1yTR)    | 6mm           | M2                | 4            |           |
| [Screw](http://ali.onl/1yTS)       | 3mm           | M2                | 28           |           |
| [Pro micro](http://ali.onl/1yTC)   | 5V 16MHz      | 17.78x33.02mm     | 2            |           |
| Switch                             |               | MX/Alps/Choc      | 56           |           |
| [Diode](http://ali.onl/1yTU)       | 1N4148        | THT/SMD (SOD-123) | 56           |           |
| [Resistor](http://ali.onl/1yTV)    | 4.7k          | THT/SMD (1206)    | 2            |  yes      |
| [Resistor](http://ali.onl/1yTV)    | 10k           | THT/SMD (1206)    | 2            |  yes      |
| [Resistor](http://ali.onl/1yTV)    | 330           | THT/SMD (1206)    | 56           |  yes      |
| [TRRS jack](http://ali.onl/1yTX)   |               | PJ-320A           | 2            |           |
| [Tact switch](http://ali.onl/1yTY) |               | DIP 3X6X4,3mm     | 2            |  yes      |
| [Mosfet](http://ali.onl/1yU0)      | 2N7002        | SOT-23            | 2            |  yes      |
| [LED](http://ali.onl/1yTW)         |               | THT 1.8mm         | 56           |  yes      |