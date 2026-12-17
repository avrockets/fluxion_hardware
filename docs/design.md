# Fluxion design notes

Detailed design record for board rev 1.0: requirements, parts, power, pinout, firmware rules and audit results. Start with the [README](../README.md) for an overview.

Pinouts and design values come from the manufacturer datasheets. Part numbers and stock were checked against LCSC / JLCPCB in November 2026.

## 1. Requirements

- **Airframe / max PCB size:** electronics bay is the transition section, 60 mm minimum inner diameter, 131 mm long. Hard limit 55 × 125 mm mounted lengthwise. Target 40 × 60 mm, 4 layers, 0.8 mm thick, to stay inside the weight budget (battery + board ≤ 30 g, board ≤ 10 g). **As built and accepted on 2026-11-26:** 45 × 75 mm, about 11.4 g assembled at 0.8 mm; the 10 g target is waived for this board.
- **Battery:** 2S LiHV, 300 mAh, 80C, XT30 (GNB). 8.7 V full, 7.6 V nominal, firmware low-battery limit 6.6 V.
- **Servos:** 4 × Bluebird BMS-101DMG (digital, 4.4 g, 4.8–6.0 V). Stall current is unpublished; design figure 0.8 A each, 3.2 A for all four.
- **Sensors:** 6-axis IMU (LSM6DSV32X, ±32 g, ±4000 °/s) and barometer (BMP581). No magnetometer, no GPS.
- **Logging and telemetry:** 16 MB SPI NOR flash, USB-C (sensor readout, tests, firmware), 900 MHz LoRa downlink module on its own SPI bus, spare UART/I²C pads.
- **Recovery / pyro channels:** none (TARC rules forbid pyrotechnic charges; recovery is by motor ejection).
- **Assembly:** JLCPCB SMT + through-hole assembly, every part from the LCSC/JLCPCB library, 0603 passives, basic parts where one exists.

### Mechanical

- Outline 45 × 75 mm as built (larger than the 40 × 60 mm target, inside the 55 × 125 mm hard limit), long side along the rocket axis, mounted lengthwise on a sled in the 60 mm bay.
- Four M3 mounting holes (3.2 mm, non-plated), centres 3.5 mm in from each corner: (3.5, 3.5), (41.5, 3.5), (3.5, 71.5), (41.5, 71.5) mm.
- Battery and servo connectors on the aft short edge, USB-C on a long edge, radio at the forward short edge, IMU near the centre and square to the board.

## 2. Bill of materials

"Basic" = JLCPCB basic part (no extended-part fee). All LCSC numbers resolve to a library symbol and footprint.

### ICs, modules, semiconductors

| Ref | Qty | Part (MPN) | LCSC | Package | Basic | Function |
|---|---|---|---|---|---|---|
| U1 | 1 | STM32F411CEU6 | C60420 | UFQFPN-48 | no | Microcontroller |
| U2 | 1 | LSM6DSV32XTR | C22461202 | LGA-14 2.5×3 | no | IMU |
| U3 | 1 | BMP581 | C5362283 | LGA-10 2×2 | no | Barometer |
| U4 | 1 | W25Q128JVSIQ | C97521 | SOIC-8 208 mil | yes | 16 MB flash |
| U5 | 1 | E22-900M22S (Ebyte) | C411293 | SMD module 14×20 | no | LoRa radio (SX1262) |
| U6 | 1 | TPS565201DDCR | C327676 | SOT-23-6 | no | 5 V / 5 A servo buck |
| U7 | 1 | TPS629210DRLR | C5219301 | SOT-583 (DRL-8) | no | 3.8 V pre-regulator buck |
| U8 | 1 | AP2112K-3.3TRG1 | C51118 | SOT-23-5 | no | 3.3 V low-noise LDO |
| U9 | 1 | USBLC6-2SC6 | C7519 | SOT-23-6 | no | USB ESD protection |
| Q1 | 1 | AO3407A (UMW) | C347478 | SOT-23 | no | Reverse-polarity P-MOSFET |
| D1 | 1 | SMAJ10CA/TR13 | C78398 | SMA | no | Battery input TVS |
| D6 | 1 | SMAJ6.0A | C2925489 | SMA | no | Servo rail TVS |
| D2, D3 | 2 | B5819W | C8598 | SOD-123 | yes | Battery / USB power OR-ing |
| D8 | 1 | B5819W | C8598 | SOD-123 | yes | Buzzer flyback diode |
| D4 | 1 | KT-0603R (red) | C2286 | 0603 | yes | Status LED (firmware) |
| D5 | 1 | KT-0603G (green) | C12624 | 0603 | no | Servo-power (armed) LED |
| D7 | 1 | KT-0603Y (yellow) | C2287 | 0603 | no | Power LED, lit whenever 3V3 is up |
| BZ1 | 1 | MLT-8530 passive magnetic buzzer, 2.7 kHz | C94599 | SMD 8.5 × 8.5 × 3 mm | no | Buzzer |
| Q2 | 1 | AO3400A N-FET | C20917 | SOT-23 | yes | Buzzer switch |
| Y1 | 1 | Y32258MCBCX, 8 MHz, 8 pF | C49158084 | 3225-4P | no | MCU crystal |

### Inductors, connectors, switches

| Ref | Qty | Part (MPN) | LCSC | Package | Basic | Function |
|---|---|---|---|---|---|---|
| L1 | 1 | IHLP2020CZER3R3M5A, 3.3 µH, 5.5 A sat | C3008994 | 5.2×5.5 mm | no | Servo buck inductor |
| L2 | 1 | WIP201610P-2R2ML, 2.2 µH, 1.7 A | C315717 | 0806 (2016) | no | Logic buck inductor |
| FB1 | 1 | GZ1608D601TF, 600 Ω | C1002 | 0603 | yes | VDDA filter bead |
| J1 | 1 | XT30PW-M30.G.Y | C431092 | Through-hole, right angle | no | Battery connector |
| J2 | 1 | TYPE-C-31-M-12 | C165948 | SMD 16-pin | no | USB-C |
| J3–J6 | 4 | 2.54-1*3P pin header | C49257 | Through-hole 1×3 | no | Servo connectors |
| J7 | 1 | B-2100S04P-A110 (footprint only, not fitted) | C124378 | Through-hole 1×4 | no | SWD debug pads |
| J8 | 1 | B-2100S04P-A110 (footprint only, not fitted) | C124378 | Through-hole 1×4 | no | Expansion pads: 3V3, not connected, PB7, GND |
| SW1, SW2 | 2 | TS-1187A-B-A-B | C318884 | SMD 5.1×5.1 | yes | BOOT and RESET buttons |

### Capacitors

| Ref | Qty | Value | MPN | LCSC | Basic |
|---|---|---|---|---|---|
| C3, C4, C9, C15–C18, C20, C21, C24–C28, C30, C32, C33 | 17 | 100 nF 50 V X7R 0603 | CC0603KRX7R9BB104 | C14663 | yes |
| C11, C12, C19 | 3 | 1 µF 50 V X5R 0603 | CL10A105KB8NNNC | C15849 | yes |
| C13, C14 | 2 | 4.7 µF 16 V X5R 0603 | CL10A475KO8NNNC | C19666 | yes |
| C29, C31 | 2 | 10 µF 10 V X5R 0603 | CL10A106KP8NNNC | C19702 | yes |
| C1, C2, C8 | 3 | 10 µF 25 V X5R 0805 | CL21A106KAYNNNE | C15850 | yes |
| C5, C6, C10 | 3 | 22 µF 25 V X5R 0805 | CL21A226MAQNNNE | C45783 | yes |
| C22, C23 | 2 | 10 pF 50 V C0G 0603 | CL10C100JB8NNNC | C1634 | yes |
| C7 | 1 | 220 µF 10 V aluminium electrolytic (not polymer), 6.3×4.5 mm | JVS10V220M6X4 | C51953393 | no |

### Resistors (all 0603, 1 %)

| Ref | Qty | Value | MPN | LCSC | Basic |
|---|---|---|---|---|---|
| R2, R5, R9, R13–R21, R31 | 13 | 10 kΩ | 0603WAF1002T5E | C25804 | yes |
| R6, R7, R22, R23, R24 | 5 | 100 kΩ | 0603WAF1003T5E | C25803 | yes |
| R1 | 1 | 56 kΩ | 0603WAF5602T5E | C23206 | yes |
| R3 | 1 | 160 kΩ | 0603WAF1603T5E | C22813 | no |
| R4 | 1 | 30 kΩ | 0603WAF3002T5E | C22984 | yes |
| R8 | 1 | 33 kΩ | 0603WAF3302T5E | C4216 | yes |
| R10 | 1 | 20 kΩ | 0603WAF2002T5E | C4184 | yes |
| R11, R12 | 2 | 5.1 kΩ | 0603WAF5101T5E | C23186 | yes |
| R25–R28 | 4 | 330 Ω | 0603WAF3300T5E | C23138 | yes |
| R29, R30, R33 | 3 | 1 kΩ | 0603WAF1001T5E | C21190 | yes |
| R32 | 1 | 4.7 kΩ | 0603WAF4701T5E | C23162 | yes |

### Bought separately (not on the board)

- 4 × Bluebird BMS-101DMG servo.
- 1 × GNB 2S 300 mAh 80C LiHV battery with XT30.
- 1 × 915 MHz antenna with U.FL (IPEX-1) plug for the radio module, plus a second E22 or other SX1262 radio for the ground station.

## 3. Power architecture

```
J1 battery ─ Q1 (reverse-polarity FET) ─ VBAT ─┬─ U6 buck ── 5V_SERVO (servos only, switched by SERVO_EN)
             D1 TVS on VBAT                    └─ D2 ─┐
J2 USB VBUS ───────────────────────────────── D3 ─────┴─ VSYS ─ U7 buck ─ 3V8 ─ U8 LDO ─ 3V3 (MCU, sensors, flash, radio)
```

- **5V_SERVO:** TPS565201, 5.02 V (R1 56 kΩ / R2 10 kΩ, Vref 0.76 V). The regulator is rated 5 A; the design limit is 3.5 A (set by inductor L1) against a 3.2 A worst case. 500 kHz, L1 3.3 µH, 2 × 22 µF ceramic at the IC, 220 µF standard electrolytic (high ESR on purpose, see section 6) and a 6 V TVS (D6) at the servo headers to absorb servo back-EMF spikes. EN is driven by the MCU (PA8) with a 10 kΩ pull-down, so the servos are unpowered until firmware arms them. The rail is not powered from USB.
- **3V3:** the low-noise LDO the brief asks for, fed by a small buck. An LDO straight from an 8.7 V battery would burn about 0.9 W at radio transmit peaks, and the AP2112K is limited to 6 V input. U7 drops the battery (or USB) to 3.8 V efficiently, then U8 regulates to 3.3 V with 0.5 V headroom (50 µVrms noise, 65 dB ripple rejection). VDDA gets an extra ferrite bead filter.
- **Isolation:** the servo rail and the logic rail have separate regulators that share only the battery. A stalled or shorted servo rail puts U6 into hiccup but does not take down the logic rail.
- **Power sources:** battery and USB are diode-ORed into VSYS. The battery (≥ 6 V) always wins over USB (5 V), and neither back-feeds the other. On USB alone the logic runs and the servos stay off.
- **Protection:** Q1 blocks a reversed battery. D1 clamps hot-plug ringing below the 18 V / 19 V absolute limits of U7 / U6.
- **Battery monitor:** VBAT through 100 kΩ / 33 kΩ to PB0 (8.7 V reads 2.16 V).

| Rail | Typical | Peak | Notes |
|---|---|---|---|
| 5V_SERVO | 0.1–0.5 A | 3.2 A | Four servos stalled (estimate) |
| 3V3 | 45 mA | 190 mA | MCU 22 mA, radio 7 mA receive / 140 mA transmit, flash write 25 mA, sensors 2 mA |

## 4. Microcontroller pinout and bus table (STM32F411CEU6, UFQFPN-48)

| Pin | Name | Net | Mode | Connects to |
|---|---|---|---|---|
| 1 | VBAT | 3V3 | Power | C18 |
| 2 | PC13 | LED_STATUS | GPIO out, active low | D4 cathode |
| 3 | PC14 | not connected | | |
| 4 | PC15 | INT_BARO | GPIO in, EXTI15 | U3 INT |
| 5 | PH0 | OSC_IN | HSE | Y1, C22 |
| 6 | PH1 | OSC_OUT | HSE | Y1, C23 |
| 7 | NRST | NRST | Reset | SW2, C21 |
| 8 | VSSA | GND | Power | |
| 9 | VDDA | VDDA | Power | FB1, C19, C20 |
| 10 | PA0 | SERVO1_PWM | TIM2_CH1 (AF1) | R25 → J3 |
| 11 | PA1 | SERVO2_PWM | TIM2_CH2 (AF1) | R26 → J4 |
| 12 | PA2 | SERVO3_PWM | TIM2_CH3 (AF1) | R27 → J5 |
| 13 | PA3 | SERVO4_PWM | TIM2_CH4 (AF1) | R28 → J6 |
| 14 | PA4 | CS_IMU | GPIO out | U2 CS |
| 15 | PA5 | SPI1_SCK | SPI1 (AF5) | U2, U3 |
| 16 | PA6 | SPI1_MISO | SPI1 (AF5) | U2, U3 |
| 17 | PA7 | SPI1_MOSI | SPI1 (AF5) | U2, U3 |
| 18 | PB0 | VBAT_SENSE | ADC1_IN8 | R7 / R8 divider |
| 19 | PB1 | CS_BARO | GPIO out | U3 CSB |
| 20 | PB2 | RADIO_RXEN | GPIO out (BOOT1, pulled low) | U5 RXEN |
| 21 | PB10 | INT_IMU | GPIO in, EXTI10 | U2 INT1 |
| 22 | VCAP_1 | VCAP | Power | C13 |
| 23 | VSS | GND | Power | |
| 24 | VDD | 3V3 | Power | C15 |
| 25 | PB12 | CS_FLASH | GPIO out | U4 /CS |
| 26 | PB13 | SPI2_SCK | SPI2 (AF5) | U4 |
| 27 | PB14 | SPI2_MISO | SPI2 (AF5) | U4 |
| 28 | PB15 | SPI2_MOSI | SPI2 (AF5) | U4 |
| 29 | PA8 | SERVO_EN | GPIO out | U6 EN |
| 30 | PA9 | VBUS_SENSE | GPIO in | R9 / R10 divider |
| 31 | PA10 | RADIO_NRST | GPIO out | U5 NRST |
| 32 | PA11 | USB_DM | USB FS (AF10) | U9, J2 |
| 33 | PA12 | USB_DP | USB FS (AF10) | U9, J2 |
| 34 | PA13 | SWDIO | SWD | J7 |
| 35 | VSS | GND | Power | |
| 36 | VDD | 3V3 | Power | C16 |
| 37 | PA14 | SWCLK | SWD | J7 |
| 38 | PA15 | CS_RADIO | GPIO out | U5 NSS |
| 39 | PB3 | SPI3_SCK | SPI3 (AF6) | U5 |
| 40 | PB4 | SPI3_MISO | SPI3 (AF6) | U5 |
| 41 | PB5 | SPI3_MOSI | SPI3 (AF6) | U5 |
| 42 | PB6 | BUZZER_PWM | TIM4_CH1 (AF2), 2.7 kHz square wave | Q2 gate, R31 10 kΩ pull-down |
| 43 | PB7 | EXP_RX_SDA | USART1_RX (AF7) or GPIO | J8 pin 3, R32 pull-up |
| 44 | BOOT0 | BOOT0 | Boot select | SW1, R13 |
| 45 | PB8 | RADIO_DIO1 | GPIO in, EXTI8 | U5 DIO1 |
| 46 | PB9 | RADIO_BUSY | GPIO in | U5 BUSY |
| 47 | VSS | GND | Power | |
| 48 | VDD | 3V3 | Power | C17 |
| EP | VSS | GND | Power | Exposed pad |

### Buses

| Bus | Pins | Devices | Chip selects |
|---|---|---|---|
| SPI1 (≤ 10 MHz) | PA5 SCK, PA6 MISO, PA7 MOSI | IMU U2, barometer U3 | PA4 (IMU), PB1 (barometer) |
| SPI2 | PB13 SCK, PB14 MISO, PB15 MOSI | Flash U4 | PB12 |
| SPI3 | PB3 SCK, PB4 MISO, PB5 MOSI | Radio U5 | PA15 |
| TIM2 CH1–CH4 | PA0–PA3 | Servos 1–4 | |
| USB FS | PA11 D−, PA12 D+ | USB-C J2 | |
| USART1 RX only | PB7 | Expansion pad J8 pin 3 | No TX pin: PB6 drives the buzzer |
| ADC1 | PB0 (IN8) | Battery voltage | |
| SWD | PA13, PA14 | Debug pads J7 | |

### Conflict check

- Every pin carries exactly one net. 33 of the 34 usable I/O pins are assigned; PC14 is spare.
- TIM2 drives all four servos, so their pulses share a time base. TIM4 drives the buzzer. No other pin uses a timer.
- Three separate SPI peripherals: sensors, flash and radio never share a bus, so a slow flash write or radio transaction cannot delay a sensor read.
- Interrupt lines are unique: EXTI8 (radio DIO1), EXTI10 (IMU), EXTI15 (barometer). PA9 and PB9 share EXTI line 9, so both are polled, not interrupt-driven.
- PA0 and PB5 are the only two pins that are not 5 V tolerant. Both only ever see 3.3 V signals (PA0 is behind a 330 Ω resistor to the servo signal pin).
- PC13 only sinks current (1.3 mA, limit 3 mA). PC15 is an input.
- Boot mode: BOOT0 is pulled low with a button to 3V3; PB2 (BOOT1) is pulled low. The ROM bootloader's other interface pins are held at fixed levels (PA10 high, PA7 / PB15 low, PB6 low, PB7 high, all chip selects high) so USB DFU is detected reliably.

## 5. What firmware must do because of this hardware

- Clock: 8 MHz crystal. PLL M = 8, N = 192, P = 2, Q = 4 gives 96 MHz core and 48 MHz USB.
- USB: disable the OTG VBUS-sensing function and leave PA9 as a plain input. The firmware does not read it.
- Servos: hold PA0–PA3 low, set PA8 high to power the rail, then start PWM. Pulse 900–2100 µs, 1500 µs centre, 50–333 Hz.
- Battery: warn below 6.6 V. The servo regulator needs about 6.3 V at the battery to hold 5 V at full servo load.
- Battery and USB detect: compare PB0 and PA9 against thresholds. The firmware uses PB0 only: above 3 V shows a battery, above 5.5 V allows the servos. Diode leakage can put a small voltage on either divider when its source is absent.
- Radio: enable DIO2 as RF-switch control (it drives TXEN), drive RXEN high to receive and low to transmit or sleep, set DIO3 as the TCXO supply at 2.2 V.
- Shared sensor bus: before any other SPI1 traffic, send the barometer one dummy SPI read (switches it from I²C to SPI mode) and write I2C_I3C_disable = 1 in the IMU's IF_CFG register (03h). Until then each chip can mistake the other's traffic for I²C.
- Barometer interrupt: its INT pin is open-drain and disabled after reset. Enable the PC15 pull-up, or set INT to push-pull, before using it.
- Flash: this variant has quad mode permanently enabled, so pins 3 and 7 are data pins and are only pulled up.
- Buzzer: BZ1 is a passive buzzer and makes no sound from a steady level. Drive PB6 with a 2.7 kHz, 50 % square wave (TIM4_CH1) to sound it and hold PB6 low to silence it; a steady high leaves about 240 mA flowing in the coil. The power-on beep is a short burst at start-up. BZ1 runs from the 3V8 rail through Q2, with D8 across it.
- LEDs: D7 (yellow) is hardware-only and lit whenever 3V3 is up. D5 (green) is hardware-only and lit when the servo rail is on. D4 (red, PC13 active low) is the only firmware LED and shows whether the board is recording, or has a sensor or memory fault. The USB weather-file upload it was also meant to show has not been built.

## 6. Audit status (2026-11-26)

### Verified in the final audit

- **XT30 polarity:** the footprint matches KiCad's own `AMASS_XT30PW-M` footprint, which marks + and −. Pad 2 is + (VBAT_RAW), pad 1 is − (GND). Silkscreen now shows + and − at J1.
- **Servo headers:** 5 V is the centre pin on all four, so a reversed plug only swaps signal and ground and cannot damage a servo. Silkscreen shows S / + / −. The wire order of the BMS-101DMG itself is still unpublished; check one servo.
- **Q1 gate rating:** the UMW AO3407A datasheet gives Vgs ±20 V, Vds −30 V. The battery is 8.7 V at most.
- **BMP581 decoupling:** the Bosch datasheet specifies 100 nF on VDD and 100 nF on VDDIO, as fitted.
- **C7 on the servo rail:** TI report SLVAE93 shows a large low-ESR capacitor lowers the phase margin of this regulator family, and a high-ESR electrolytic keeps it stable. C7 was changed from a 17 mΩ polymer part to a standard electrolytic, which leaves the loop set by the 2 × 22 µF ceramics in the datasheet range.
- **MCU grounding and decoupling:** three ground vias added under the MCU pad; C17 moved to pins 48 / 1.
- **Board weight:** bare board 5.4 g at 0.8 mm (6.6 g at 1.0 mm, 10.3 g at 1.6 mm), calculated from the copper on each layer. Parts are about 6 g (radio 1.35 g and inductor 0.45 g from datasheets, the rest estimated), so the assembled board is about 11.4 g, give or take 0.8 g. That is about 1.4 g over the 10 g target. This was accepted on 2026-11-26. With the 19–20 g XT30 battery the electronics come to about 31 g against the 30 g budget; the 15 g JST battery would fit. The overage comes from the 45 × 75 mm outline (40 × 60 mm would not route) and the buzzer (0.5–1 g). Weigh the real board.
- **0.8 mm assembly:** JLCPCB lists 0.8–1.6 mm for Economic and no thickness limit for Standard assembly. Two-sided assembly needs Standard, which lists a 70 × 70 mm minimum with edge rails, so order with JLCPCB-added rails or JLCPCB panelisation (see the [fabrication notes](../fabrication/README.md)).
- **Stock:** all 45 BOM lines were in stock at JLCPCB on 2026-11-26 (lowest: L1 1,204, radio 1,310, MCU 2,698).
- **TARC 2027 rule 4.11:** no externally generated signal may be used after liftoff; autonomous onboard control is allowed. Firmware must ignore any radio uplink after liftoff. Downlink telemetry is allowed (confirmed by the team, 2026-12-16), because nothing is sent up to the rocket. Rule 4.2 says custom circuit boards must be designed by students.

### Still to check on the bench

- **Servo stall current** is unpublished. Measure one servo; the 5 V rail has margin up to about 1.2 A each.
- **Servo rail start-up:** confirm the rail starts cleanly with all four servos connected.
- **Radio antenna:** the Ebyte manual says only that IPEX and the stamp hole are "optional". This design uses the IPEX socket; confirm on the module that it is live.
- **Battery lead:** XT30 is keyed, but check a meter reads + on the pin marked + before first power-up (Q1 protects the board if a pack is wired backwards).
- **No fuse or power switch on the board.** Use a switch in the battery lead, or the battery plug itself. **Pending:** the team decides which (see `parts-to-order.md`).
