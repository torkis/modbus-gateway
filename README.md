# Modbus gateway for Home Assistant

An ESP32-S3 based Modbus RTU gateway with two RS485 ports, running ESPHome. It connects Modbus relay modules (and any other Modbus RTU devices) to Home Assistant over Wi-Fi.

📖 Project page: **https://torkis.me/projects/modbus-gateway/** ([magyarul](https://torkis.me/hu/projects/modbus-gateway/))

![PCB layout](docs/images/pcb-layout.png)

## Overview

- **2 independent RS485 ports** with DS485M transceivers, each on an RJ45 connector, so standard network cable can be used for the bus.
- **Bias and termination** per port, selectable with solder jumpers: 560 Ω bias resistors (BIAS-A, BIAS-B) and 120 Ω termination (TERM).
- The RJ45 connectors also carry **power** (VIN) for the devices on the bus.
- It replaced my earlier Raspberry Pi 4 setup (a Raspberry Pi 4 with [libmodbus-rs485pi](https://torkis.me/projects/libmodbus-rs485pi/)).
- In my house it drives four 8-channel [Modbus switch](https://torkis.me/projects/modbus-switch/) relay modules for the lighting. The [ESP switch](https://torkis.me/projects/espswitch/) was designed to replace them.

## Repository layout

| Path | Content |
|---|---|
| `docs/modbus-gateway-schematic.pdf` | Schematic + PCB print |
| `docs/bom.csv` | Bill of materials with notes |
| `docs/images/` | Schematic and PCB layout previews |
| `production/modbus-gateway-gerber.zip` | Gerber and drill files |
| `esphome/` | ESPHome configuration |

The smallest ESP32-S3-WROOM-1-N4 (4 MB flash) is enough; a module with more flash also fits (set `flash_size` in the YAML).

Ready-to-order files are attached to every [release](https://github.com/torkis/modbus-gateway/releases/latest).

## Power supply

- Input: P1 (VIN), 24 V in my installation. VIN also goes out on the bus cable to power the relay modules, so a lower voltage works as well, with relays of a matching coil voltage in the modules.
- U1 MP1584 module set to 5 V (47 k ∥ 1 M feedback) for the RS485 transceivers. **Set and check the output voltage before fitting the module!**
- IC1 LD1117 LDO makes VCC (3.3 V) for the ESP32-S3 from the 5 V.

## RS485 ports

| | RS485-1 (P2) | RS485-2 (P3) |
|---|---|---|
| Transceiver | IC2 DS485M | IC3 DS485M |
| TX / RX / DE+RE | IO16 / IO18 / IO17 | IO8 / IO20 / IO19 |
| Bias (560 Ω) | SB1, SB2 | SB5, SB6 |
| Termination (120 Ω) | SB3 | SB7 |
| +5 V on the cable (via SS16) | SB4, D1 | SB8, D2 |

Close the bias and termination jumpers only on the device at the end of the bus.

The +5 V jumper (SB4/SB8) puts the gateway's 5 V on the cable through an SS16 diode, so a module mounted next to the gateway can be powered from it. Over a longer cable this does not work; a module far away makes its own supply from VIN.

## Other connectors, GPIO map

| Connector | Function |
|---|---|
| J2 EXT | 1 GND, 2 BOOT (IO0), 3 IO35, 4 IO39, 5 IO40, 6 IO41, 7 IO42, 8 RXD, 9 TXD, 10 VCC |
| J1 RST | EN |
| LD1 | IO15 |

## Firmware

ESPHome (esp-idf): [`esphome/modbus-gateway.yaml`](esphome/modbus-gateway.yaml). Copy `esphome/secrets.example.yaml` to `secrets.yaml` and fill it in.

- Both ports are set up as Modbus RTU masters (`hub1`, `hub2`, 9600 8N1) with the DE/RE pin as flow control.
- Each relay module is a `modbus_controller` with its own address; its relays are `coil` registers 0-7, each a `switch` entity in Home Assistant.
- The example has one module (address 100) on port 1. Add a controller and its switches for every further module; in my installation four modules (100-103) share port 1.

### Flashing

The first upload goes over a serial cable, after that ESPHome updates over Wi-Fi (OTA). I use a CP2102 USB-UART module (3.3 V logic):

- Power the board from its own supply and leave the adapter's 3.3 V / 5 V pin unconnected: the CP2102's 3.3 V output gives only about 100 mA, too little for the ESP32-S3, and it would work against the board's own 3.3 V.
- Connect only three wires to J2 EXT: adapter TX → RXD, adapter RX → TXD, GND → GND (J2 EXT: 1 GND, 8 RXD, 9 TXD).
- Download mode: short J2 EXT pins 1 (GND) and 2 (BOOT), then short J1 RST briefly (or switch the power on with BOOT shorted).
- Upload with `esphome run modbus-gateway.yaml --device /dev/ttyUSB0`, then remove the BOOT short and reset the board (J1 RST).

## Bill of materials

[`docs/bom.csv`](docs/bom.csv): designator, quantity, value, package and a note on the role of every part (GitHub shows it as a table).

The two RS485 ports are independent. If you need only one, leave out the parts marked "Not needed with one port" (IC3, C7, R6-R8, SB5-SB8, D2, P3, 11 parts) and remove `uart_hub2` and its `modbus` entry from the YAML.

## Manufacturing

Gerber and drill files are in [`production/modbus-gateway-gerber.zip`](production/modbus-gateway-gerber.zip).

## License

- Hardware (`docs/`, `production/`): [CERN-OHL-P-2.0](LICENSES/CERN-OHL-P-2.0.txt)
- Firmware (`esphome/`): [MIT](LICENSES/MIT.txt)
