Welcome to the jiran-breakoff wiki!

Jiran - is a 6x4 matrix ergo keyboard with additional 3 thumb and 1 pinky keys.

Jiran was designed to increase typing speed and protect hands from tunnel syndrome.

Jiran also contain all cyrillic alphas.

## Features
* Powered by [QMK firmware](https://docs.qmk.fm/#/)
* Works on Pro Micro or [nRFMicro](https://github.com/joric/nrfmicro)
* Digital row and pinky key are breakaway
* Multilayout - you can build Jiran, [Jian](https://github.com/KGOH/Jian-Info), [Iris](https://keeb.io/products/iris-keyboard-split-ergonomic-keyboard) and [Corne layout](https://github.com/foostan/crkbd).
* Supports all kind of switches (MX, Apls, Choc)
* Supports 2 and 5 pin mount for switches
* Supports MillMax socket
* Supports 1 color in switch led backlight
* Halves work via serial or i2c

## Lineup
* [jiran-classic](https://github.com/Ladniy/jiran/tree/master/jiran-classic): Classic version, support MX, Alps and Choc switches, and one color THT LEDs.
* [jiran-hotswap](https://github.com/Ladniy/jiran/tree/master/jiran-hotswap): Hotswappable version for MX switches, have no any LEDs.
* [jiran-cherry](https://github.com/Ladniy/jiran/tree/master/jiran-cherry): Cherry verison, support only MX switches, have no any LEDs, easy to build.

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
## Build Guide
Bill of material:
| Name        | Value    | Package           | Qty  | Optional | Aliexpress                  |
| :---------- | -------: | :---------------- | ---: | :------- | :-------------------------- |
| PCB         |          |                   | 2    |          |                             |
| Basic Case  |          |                   | 1    |          |                             |
| Switch      |          | MX/Alps/Choc      | 56   |          |                             |
| Bumpons     |          |                   | 12   |          | [$1.46](http://ali.onl/1yU1)|
| Standoff    | 3mm      | M2                | 10   |          | [$0.85](http://ali.onl/1yTR)|
| Standoff    | 6mm      | M2                | 4    |          | [$1.42](http://ali.onl/1yTR)|
| Screw       | 4mm      | M2                | 18   |          | [$0.87](http://ali.onl/1yTS)|
| Screw       | 3mm      | M2                | 20   |          | [$0.87](http://ali.onl/1yTS)|
| Pro micro   | 5V 16MHz | 17.78x33.02mm     | 2    |          | [$3.19](http://ali.onl/1yTC)|
| Diode       | 1N4148   | THT/SMD (SOD-123) | 56   |          | [$0.85](http://ali.onl/1yTU)|
| Resistor    | 4.7k     | THT/SMD (1206)    | 2    |          | [$0.51](http://ali.onl/1yTV)|
| Resistor    | 10k      | THT/SMD (1206)    | 2    |  yes     | [$0.51](http://ali.onl/1yTV)|
| Resistor    | 330r     | THT/SMD (1206)    | 56   |  yes     | [$0.51](http://ali.onl/1yTV)|
| TRRS jack   |          | PJ-320A           | 2    |          | [$1.17](http://ali.onl/1yTX)|
| Tact switch |          | DIP 3X6X4,3mm     | 2    |  yes     | [$0.9](http://ali.onl/1yTY) |
| Mosfet      | 2N7002   | SOT-23            | 2    |  yes     | [$0.7](http://ali.onl/1yU0) |
| LED         |          | THT 1.8mm         | 56   |  yes     | [$1.05](http://ali.onl/1yTW)|

* Mosfet, LED, 10k and 330r resistors optional, they are used for backlighting

### Optional parts
* [3.5mm hotswap heders for pro micro](http://ali.onl/1zRX)
* [Black](http://ali.onl/1yU1) or [clear](http://ali.onl/1yUi) bumpones for legs
* [TRRS cable](http://ali.onl/1yUj)

### [iBom](https://github.com/folknology/iBom)

Please follow my [iBOM file](https://github.com/Ladniy/jiran-breakoff/tree/master/Pcb/bom) to properly position the components on the PCB.

<img src="https://i.imgur.com/J00n65D.png"/>

### TRRS - Serial or I2C

Jiran keyboard support two type of split connection - Serial and I2C.

If you need to use __serial__ connection (for [nRFMicro](https://github.com/joric/nrfmicro) or you can't find TRRS cable) you need to solder __only lower__ jumper (red square at a image) at a __both__ PCB's.

<img src="https://i.imgur.com/vwahKMl.png"/>

Or if you want to use __I2C__ connection you need to solder __both__ jumper's at __both__ PCB's.