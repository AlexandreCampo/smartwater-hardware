# SmartWater: electronics of a water monitoring buoy

SmartWater was a participatory project on the quality of ponds, streams and canals in Brussels (2021–2023, funded by Innoviris). Its buoys measure temperature, pH, dissolved oxygen, conductivity and turbidity, and send the values over LoRaWAN. This repository contains the two circuit boards of the buoy, version 4.5c, the last one that was built. The software is in [smartwater-firmware](https://github.com/AlexandreCampo/smartwater-firmware).

<p align="center"><img src="docs/img/buoy.jpg" width="480" alt="SmartWater buoy with its solar panels"></p>

## The boards

| Main board | Sensor board |
|:---:|:---:|
| <img src="docs/img/mainboard-top.png" width="380" alt="Main board, top"> | <img src="docs/img/sensorboard-top.png" width="380" alt="Sensor board, top"> |
| <img src="docs/img/mainboard-bottom.png" width="380" alt="Main board, bottom"> | <img src="docs/img/sensorboard-bottom.png" width="380" alt="Sensor board, bottom"> |

**[Main board](mainboard/)** ([schematic](mainboard/MOTHERBOARD-v4.5c-schematic.pdf)). An ESP32 (WROOM-32E, 16 MB) controls everything. The board has sockets for a LoRa radio (RFM95W), a GPS and an inertial unit, a charger for a lithium battery, a 3.3 V regulator (LTC3624), a humidity and temperature sensor for the inside of the shell (SHT40), and connectors for motors, a LED strip and a modem. Every device has its own power switch, and analog switches isolate its signals, so that nothing draws current while the buoy sleeps. A magnet turns the buoy on or off through the closed lid.

**[Sensor board](sensorboard/)** ([schematic](sensorboard/sensorboard-v4.5c-schematic.pdf)). It carries four OEM circuits of Atlas Scientific, for pH, dissolved oxygen, conductivity and temperature, and the amplifier and converter of a turbidity probe. The first three have an isolated supply and an isolated I²C bus, because probes in the same water disturb each other.

The main board is a disc of 95 mm and the sensor board is 95 mm long. Both have four layers. One I²C cable connects them. A GPIO expander on each board drives the power switches.

## Files

| Folder | Content |
|---|---|
| `mainboard/`, `sensorboard/` | KiCad projects (made with KiCad 7 and 8, open in later versions), schematics in PDF |
| `docs/img/` | Pictures |

## Article

The buoy, its sensors and its network are described in this article:

> Q. Quevy, M. Lamrini, M. Chkouri, G. Cornetta, A. Touhafi, A. Campo. [Open Sensing System for Long Term, Low Cost Water Quality Monitoring](https://doi.org/10.1109/OJIES.2022.3233919). *IEEE Open Journal of the Industrial Electronics Society* 4, 27–41, 2023.

The boards published here are a newer version.

## Credits and license

Alexandre Campo & Quentin Quévy, 2023.

The hardware is under the [CERN Open Hardware Licence, version 2, strongly reciprocal](LICENSE) (CERN-OHL-S-2.0). The picture of the buoy comes from the article, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
