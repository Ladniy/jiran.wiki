## Build Guide

Here you can see almost all details of build Jiran.

### BOMs:

<details>
	<summary>Jiran Classic</summary>

| Name        | Value    | Package           | Qty  | Optional | Aliexpress                   |
| :---------- | -------: | :---------------- | ---: | :------- | :--------------------------- |
| PCB         |          |                   | 2    |          |                              |
| Basic Case  |          |                   | 1    |          |                              |
| Switch      |          | MX/Alps/Choc      | 56   |          |                              |
| Bumpons     |          |                   | 12   |          | [$1.30](https://ali.onl/1yU1)|
| Standoff    | 6mm      | M2                | 14   |          | [$1.74](https://ali.onl/1JxH)|
| Screw       | 4mm      | M2                | 28   |          | [$1.57](https://ali.onl/1yTS)|
| Pro micro   | 5V 16MHz | 18x33.5mm         | 2    |          | [$3.46](https://ali.onl/1yTC)|
| Diode       | 1N4148   | THT/SMD (SOD-123) | 56   |          | [$0.85](https://ali.onl/1yTU)|
| Resistor    | 4.7k     | THT/SMD (1206)    | 2    |          | [$0.51](https://ali.onl/1yTV)|
| Resistor    | 10k      | THT/SMD (1206)    | 2    |  yes     | [$0.51](https://ali.onl/1yTV)|
| Resistor    | 330r     | THT/SMD (1206)    | 56   |  yes     | [$0.51](https://ali.onl/1yTV)|
| TRRS jack   |          | PJ-320A           | 2    |          | [$1.09](https://ali.onl/1yTX)|
| Tact switch |          | DIP 3.5X6X4.3mm   | 2    |  yes     | [$0.90](https://ali.onl/1yTY)|
| Mosfet      | 2N7002   | SOT-23            | 2    |  yes     | [$0.74](https://ali.onl/1yU0)|
| LED         |          | THT 1.8mm         | 56   |  yes     | [$0.82](https://ali.onl/1yTW)|

</details>

<details>
	<summary>Jiran Cherry</summary>

| Name        | Value    | Package           | Qty  | Optional | Aliexpress                   |
| :---------- | -------: | :---------------- | ---: | :------- | :--------------------------- |
| PCB         |          |                   | 2    |          |                              |
| Basic Case  |          |                   | 1    |          |                              |
| Switch      |          | MX/Alps/Choc      | 56   |          |                              |
| Bumpons     |          |                   | 12   |          | [$1.30](https://ali.onl/1yU1)|
| Standoff    | 6mm      | M2                | 14   |          | [$1.74](https://ali.onl/1JxH)|
| Screw       | 4mm      | M2                | 28   |          | [$1.57](https://ali.onl/1yTS)|
| Pro micro   | 5V 16MHz | 18x33.5mm         | 2    |          | [$3.46](https://ali.onl/1yTC)|
| Diode       | 1N4148   | THT/SMD (SOD-123) | 56   |          | [$0.85](https://ali.onl/1yTU)|
| Resistor    | 4.7k     | THT/SMD (1206)    | 2    |          | [$0.51](https://ali.onl/1yTV)|
| TRRS jack   |          | PJ-320A           | 2    |          | [$1.09](https://ali.onl/1yTX)|
| Tact switch |          | DIP 3.5X6X4.3mm   | 2    |  yes     | [$0.90](https://ali.onl/1yTY)|

</details>

<details>
	<summary>Jiran Hotswap</summary>

| Name        | Value    | Package           | Qty  | Optional | Aliexpress                    |
| :---------- | -------: | :---------------- | ---: | :------- | :---------------------------- |
| PCB         |          |                   | 2    |          |                               |
| Basic Case  |          |                   | 1    |          |                               |
| Switch      |          | MX/Alps/Choc      | 56   |          |                               |
| Socket      |          | MX Switch         | 56   |          | [$12.50](https://ali.onl/1yU1)|
| Bumpons     |          |                   | 12   |          | [$1.30](https://ali.onl/1yU1) |
| Standoff    | 6mm      | M2                | 14   |          | [$1.74](https://ali.onl/1JxH) |
| Screw       | 4mm      | M2                | 28   |          | [$1.57](https://ali.onl/1yTS) |
| Pro micro   | 5V 16MHz | 18x33.5mm         | 2    |          | [$3.46](https://ali.onl/1yTC) |
| Diode       | 1N4148   | THT/SMD (SOD-123) | 56   |          | [$0.85](https://ali.onl/1yTU) |
| Resistor    | 4.7k     | THT/SMD (1206)    | 2    |          | [$0.51](https://ali.onl/1yTV) |
| TRRS jack   |          | PJ-320A           | 2    |          | [$1.09](https://ali.onl/1yTX) |
| Tact switch |          | DIP 3.5X6X4.3mm   | 2    |  yes     | [$0.90](https://ali.onl/1yTY) |

</details>

* Mosfet, LED, 10k and 330r resistors optional, they are used for backlighting
* Be careful when choosing the length of the screws, if your [plate](https://github.com/Ladniy/jiran/tree/master/case/fr-4/plate), [underplate](https://github.com/Ladniy/jiran/tree/master/case/fr-4/underplate) and [cover](https://github.com/Ladniy/jiran/tree/master/case/fr-4/cover) is more than 1.5mm thick, you should choose 6mm screws
* Also you need TRS or TRRS cable for connection between halves, choose any you like

### Optional parts
* [3.5mm hotswap heders for pro micro](http://ali.onl/1zRX)
* [Black](http://ali.onl/1yU1) or [clear](http://ali.onl/1yUi) bumpones for legs

### [iBom](https://github.com/folknology/iBom)

Please follow my iBOM file to properly position the components on the PCB:

<img src="https://i.imgur.com/aDO6goT.png"/>