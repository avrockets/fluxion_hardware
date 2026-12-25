# Fluxion Flight Computer: Hardware

[![KiCad checks](https://github.com/avrockets/fluxion_hardware/actions/workflows/kicad.yml/badge.svg)](https://github.com/avrockets/fluxion_hardware/actions/workflows/kicad.yml)

Fluxion is a 45 × 75 mm flight computer for model rockets, built for the AV Rocketry Team's 2026–2027 TARC season. It measures motion and air pressure, records the flight, drives four servos and carries a 900 MHz LoRa radio.

This repository holds the board design. The code that runs on it is in [fluxion_firmware](https://github.com/avrockets/fluxion_firmware).

![Fluxion board, 3D render](docs/images/board-angle.png)

## Specifications

| | |
|---|---|
| Microcontroller | STM32F411CEU6, Arm Cortex-M4F, run at 96 MHz |
| Motion sensor | LSM6DSV32X, 6-axis, ±32 g and ±4000 °/s |
| Barometer | BMP581 |
| Flight log | W25Q128JV, 16 MB flash |
| Radio | Ebyte E22-900M22S LoRa module (SX1262), U.FL antenna socket |
| Servo outputs | 4, on a switched 5 V rail designed for 3.5 A total |
| Battery | 2S LiHV, 8.7 V full, XT30 connector |
| USB | USB-C, for data, firmware loading and bench power |
| Indicators | Power, servo-armed and status LEDs, plus a buzzer |
| Board | 45 × 75 mm, 4 layers, 0.8 mm thick, four M3 holes |
| Weight | About 11.4 g assembled (calculated, not weighed) |

## Features

What the board is designed to do. See [Status](#status) for what has been tested.

- **Motion and altitude sensing:** a 6-axis motion sensor and a barometer on one fast bus.
- **Onboard flight recording:** 16 MB of flash that keeps its data when power is lost.
- **Four servo outputs:** for moving fins, airbrakes or other controls.
- **Servo arming:** the servo rail stays off until firmware turns it on, and a green LED shows when it is live.
- **Long-range radio:** a 900 MHz LoRa module for sending data to the ground.
- **One USB-C port:** loads firmware, transfers data and powers the board on a desk. No separate programmer needed.
- **Automatic power selection:** runs from battery or USB, and both can be connected at once.
- **Battery monitoring:** firmware can read the battery voltage and warn when it is low.
- **Built-in protection:** against a reversed battery, voltage spikes and static on USB.
- **Lights and sound:** power, servo and status LEDs, plus a buzzer.
- **Room to expand:** unfitted pads for a debugger and one spare signal pin.

## Status

Rev 1.0 has been built, and two boards are running. Last updated 2026-12-15.

| Function | State |
|---|---|
| USB, motion sensor, barometer, flash logging, buzzer | Working on the bench |
| Battery input, 5 V servo rail, servo outputs | Not tested yet |
| Radio transmit and receive | Not tested yet |
| Flight | Not flown |

## The board

| Top | Bottom |
|---|---|
| ![Top side](docs/images/board-top.png) | ![Bottom side](docs/images/board-bottom.png) |

These are 3D renders from the KiCad layout, not photos. The buzzer (BZ1, bottom side) has no 3D model, so only its pads show.

**Placement.** The radio sits at the nose end, with the battery and servo connectors at the tail. The motion sensor is near the centre and square to the board. Its +Y axis points to the nose.

**Layers**

| Layer | Use |
|---|---|
| Top | Parts and signals |
| Inner 1 | Ground plane |
| Inner 2 | Power: 3.3 V, 5 V servo and battery. KiCad names it "Ground Layer 2", but it is a power layer |
| Bottom | Parts and signals, plus battery and servo regulator copper |

## How it works

```mermaid
flowchart LR
  BAT[Battery, 2S LiHV] --> Q1[Reverse-polarity protection] --> VBAT
  VBAT --> U6[5 V servo regulator] --> SV[4 servos]
  VBAT --> OR[Diode OR]
  USB[USB-C] --> OR --> U7[3.8 V buck] --> U8[3.3 V LDO]
  U8 --> MCU[STM32F411]
  MCU <-->|SPI1| SENS[Motion sensor and barometer]
  MCU <-->|SPI2| FL[16 MB flash]
  MCU <-->|SPI3| RF[LoRa radio]
  MCU -->|arm| U6
  MCU -->|PWM| SV
  MCU <-->|data| USB
```

**Two separate power paths.** Servos draw large, noisy bursts of current. They get their own 5 V regulator, so a stalled servo should not reset the computer or disturb the sensors.

**Clean 3.3 V.** A small switching regulator drops the battery to 3.8 V efficiently. A low-noise linear regulator then makes 3.3 V for the chips. Going straight from the battery with a linear regulator would waste about 0.9 W as heat at radio transmit peaks.

**Servos start off.** The servo rail stays off until firmware turns it on. USB never powers the servos, so the board is safe to program on a desk.

**Three separate SPI buses.** Sensors, flash and radio each have their own. A slow flash write or radio transfer cannot delay a sensor reading.

**Protection.** The board guards against a reversed battery, voltage spikes on the battery and servo rails, and static on USB.

## Schematics

All sheets: [schematic.pdf](docs/schematic.pdf)

### Power
![Power schematic](docs/images/schematic-power.png)

### Microcontroller
![Microcontroller schematic](docs/images/schematic-mcu.png)

### Sensors, flash and radio
![Sensors, flash and radio schematic](docs/images/schematic-sensors.png)

### USB and servo connectors
![Connector schematic](docs/images/schematic-connectors.png)

## Connectors

| Ref | Purpose | Pins |
|---|---|---|
| J1 | Battery, XT30 | Marked + and − on the board |
| J2 | USB-C | |
| J3–J6 | Servos 1–4 | 1 signal, 2 +5 V, 3 ground (marked S / + / −) |
| J7 | SWD debug, not fitted | 1 3V3, 2 SWDIO, 3 SWCLK, 4 ground |
| J8 | Expansion, not fitted | 1 3V3, 2 not connected, 3 PB7, 4 ground |

SW1 is BOOT and SW2 is RESET. The full MCU pin table is in the [design notes](docs/design.md#4-microcontroller-pinout-and-bus-table-stm32f411ceu6-ufqfpn-48).

## Safety

- **Never transmit without an antenna connected.** It can damage the radio.
- **There is no fuse or power switch on the board.** Cut power with an arming switch in the battery's positive lead, or by unplugging the battery. Which one is still to be decided.
- **Check battery polarity with a meter** before the first connection.
- **Check one servo's wire order** against the S / + / − marks before plugging in all four.

## Repository layout

```text
kicad/          KiCad 10 project: schematic, layout, symbols, footprints, 3D models
fabrication/    Gerbers, BOM and placement files, by board revision
docs/           Schematic PDF, design notes, images
CHANGELOG.md    Board revisions and known issues
```

## Working on the design

Open `kicad/fluxion.kicad_pro` in KiCad 10. Symbols and footprints are included.

GitHub runs KiCad's electrical and design rule checks on every change to `kicad/`. To run them yourself:

```bash
kicad-cli sch erc kicad/fluxion.kicad_sch --severity-error --exit-code-violations
```

```bash
kicad-cli pcb drc kicad/fluxion.kicad_pcb --schematic-parity --severity-error --exit-code-violations
```

Rev 1.0 passes both with no errors. The remaining warnings cover silkscreen overlaps and footprint library names. One schematic error is excluded on purpose: KiCad expects a supply on the MCU's VCAP pin, but the chip drives that pin itself.

To order boards, follow the [fabrication notes](fabrication/README.md). **Set the thickness to 0.8 mm by hand.**


