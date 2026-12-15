# CAN–RS485 Weather Station Node: Design Spec

> Exported 2026-12-13 from the living Claude Doc (rev 106). The two drawings are given as text below. If this copy and the live doc disagree, the live doc wins.


Dec 3, 2026 · @Jon

## Overview

This board (working name WX-CAN) is a small node powered from the 24 V on the CAN cable. Once a second it polls the DFRobot SEN0657 over Modbus RTU and sends wind, temperature, humidity, pressure, light and rain to the CM5 mainboard as classic CAN frames.

**Requirements**

- Power comes only from CAN\_V+: 24 V nominal, 21.6–26.4 V, with 500 mA total for the whole bus. The board also powers the sensor, which accepts 10–30 V DC and draws under 10 mA ([SEN0657 wiki](https://wiki.dfrobot.com/sen0657/)).
- The CAN physical layer is the encoder board's isolated ISO1042 sheet, running at 500 kbit/s.
- The RS485 port is a Modbus RTU master. Sensor defaults are 4800 baud, 8N1, address 1.
- An STM32 with a CAN controller and a UART that drives the RS485 DE pin in hardware.
- No WiFi or Bluetooth. The board mounts in the utility box with the controller and servo drives, and the sensor cable (7 m at most) enters through a DIN-rail arrestor.
- 50 × 50 mm with an M3 hole in each corner, no enclosure. It mounts next to the controller board in the shielded utility box.
- A 24 V on/off switch on the bus side, as on the cm5-servo-dish-controller board.

**Key decisions**

| Area | Choice | Why |
| --- | --- | --- |
| MCU | STM32G431CBT6 (LQFP48) | FDCAN plus USART hardware DE. Same G4 family and HAL as your G474 dish controller firmware. |
| Isolation | The encoder board's ISO1042 CAN sheet, with the MCU, RS485 and sensor in one isolated domain powered through the encoder board's SN6505B isolated supply | Matches the encoder board. Surges and ground offsets from the mast cable stay off the CAN bus, its 24 V and the other nodes. |
| 24 V to logic | The encoder board's bus\_power and iso\_power sheets: TPS26600 eFuse, LMR51606 to +5V\_F, SN6505B and transformer to +5V\_ISO, TLV76733 to +3V3\_ISO. A small boost makes 12 V for the sensor. | Already proven on the encoder board, and identical on every node. The eFuse adds UVLO, OVP and a 146 mA circuit breaker per node. |
| Sensor power | MCU-switched supply | Firmware can power-cycle a hung sensor without anyone climbing the mast. |
| CAN payload | Classic CAN, 11-bit IDs, 8-byte frames, 1 Hz default | All fields fit. Works with CAN FD controllers at any arbitration bitrate. |
| Box climate | SHT45 fitted on the board | Logs utility-box temperature and humidity and flags condensation risk before it reaches the servo drives and controllers. |

## System block diagram

*Block diagram (text version of the doc's drawing):*

- **Field domain (GND_F = CAN_GND):** J1/J2 RJ45 (CAN_V+, CAN_H/L, GND) → SW4 + Q20 on/off → TPS26600 eFuse → LMR51606 buck → +5V_F. CAN_H/L → PESD2CANFD27V, SW3 split termination → ISO1042 bus side. +5V_F → SN6505B → T1 (across the barrier).
- **Barrier:** only the ISO1042 and T1 (plus the 2.2 nF Y1 footprint C22, not fitted) cross it.
- **Isolated domain (GND_ISO):** T1 → 2 × B5819W → +5V_ISO → TLV76733 → +3V3_ISO. STM32G431 ↔ ISO1042 logic side (FDCAN1), ↔ THVD1450 (USART2 + DE), ↔ SHT45 (I2C1). +5V_ISO → TPS61040 12 V boost → high-side P-FET switch → PTC → J3. THVD1450 A/B → SM712 → J3 → Citel DLA2-24D3 arrestor at the box wall → SEN0657 sensor (≤ 7 m).

Power comes in on the RJ45s and data goes out on the same cable. The isolated domain (MCU, RS485 and sensor) reaches the field domain only through the ISO1042 and the isolated module.

## Power

The power chain is the encoder board's two power sheets, copied unchanged, plus one small addition for the sensor. bus\_power.kicad\_sch (rev 1.4) protects the 24 V input and makes +5V\_F. iso\_power.kicad\_sch carries power across the barrier and makes +5V\_ISO and +3V3\_ISO. A small boost converter on the isolated side makes the 12 V the sensor needs. The node draws about 25 mA typical and 45 mA peak from the 24 V bus (estimate).

**Field side: bus\_power sheet (copied)**

| Ref | Part | Function |
| --- | --- | --- |
| J1, J2 | X12ADGWA3DY1027 shielded RJ45, no magnetics (C2916453) | CAN in and out. CAN\_H, CAN\_L, CAN\_SHLD, GND\_F and CAN\_V+ pass straight through. |
| D1 | SMBJ28CA bidirectional TVS (C151259) | Input clamp. Bidirectional so the eFuse's reverse blocking still works. |
| U1 | TPS26600PWPR eFuse (C544399) | UVLO 20.0 V, OVP 27.8 V, circuit breaker at 146 mA typical with auto-retry, 9 ms soft start, reverse-input blocking. Red LED D2 lights on a trip. |
| U2, L1 | LMR51606XDBVR buck (C21260865), 33 µH | +5V\_F at 5.16 V. Green LED D4. |
| R1, C1, R2 | 1 MΩ in parallel with 4.7 nF 2 kV; 0 Ω not fitted | RJ45 shells to GND\_F. R2 is the hard-tie option. |

**On/off switch (the one change to the bus\_power sheet)**

SW4 turns this node's 24 V on and off without breaking the bus. It uses the cm5-servo-dish-controller's circuit: the slide switch drives the gate of a P-channel FET, Q20, which sits between the bus CAN\_V+ net and the eFuse input. Only the gate network's current flows through the switch. The J1-to-J2 pass-through, D1 and C2 stay live for the nodes downstream.

1. Insert Q20 (SQJ457EP, −60 V P-FET) with its source on CAN\_V+ and its drain on a new net, CAN\_V+\_SW.
2. Copy the dish controller's gate network: R20 (100 kΩ) from gate to source, D20 (BZT52C15) from gate to source with its cathode on the source, and R21 (47 kΩ) from gate to GND\_F. D20 clamps gate-source voltage to 15 V, inside Q20's ±20 V rating.
3. Wire SW4 (SS-12F49-G050, LCSC C2876010) with its common pin on the gate and one throw on the source; leave the other throw unconnected. Gate shorted to source = off. Throw open = R21 pulls the gate down = on.
4. Move U1's IN pins, the top of R3 (the UVLO/OVP divider) and the D3/R7 fault-LED feed onto CAN\_V+\_SW. Otherwise the 234 kΩ divider and the fault LED keep drawing from the bus with the switch off.
5. Keep D1 (SMBJ28CA), C2 (2.2 µF 100 V) and C3 (100 nF) on the bus side. Add 100 nF at U1 IN on the switched side.
6. Leave out the dish controller's second FET (its reverse-polarity Q1). The TPS26600 already blocks a reversed input down to −60 V.

With SW4 off, every LED on the node is dark and the node drops off the bus. R21 still sits across the bus in that position, so an "off" node draws about 0.5 mA (24 V / 47 kΩ). Raising R21 to 470 kΩ would cut that to about 50 µA; the values here match the dish controller so both boards share parts. Turning on charges only the 100 nF at U1 IN through Q20, and the eFuse's 9 ms soft start limits the inrush beyond it. Q20 carries under 50 mA in normal running.

The FET is also what makes this switch safe to use. SS-12F49-G050 is rated 24 V DC / 1 A, below the 26.4 V bus maximum, so it should not switch the bus directly. On the gate it never sees more than D20's 15 V and carries under 1 mA. Q20 takes the full bus voltage instead: up to the SMBJ28CA's \~45 V clamp during a surge, inside its 60 V rating.

Pulling the eFuse's SHDN pin low would also turn the node off, using only a signal-level switch. But the [TPS2660 datasheet](https://www.ti.com/lit/gpn/TPS2660) references the SHDN thresholds to GND and its absolute maximum to RTN, and this sheet keeps RTN separate from GND\_F. Switching the eFuse input with Q20 avoids that question entirely.

**Isolated side: iso\_power sheet (copied)**

| Ref | Part | Function |
| --- | --- | --- |
| U3 | SN6505BDBVR push-pull driver (C74518) | Runs from +5V\_F |
| T1 | MXPP6-3K6110, 1:1.1, 3 kVDC (C19943838); LT31-111 fits the same footprint | Crosses the barrier |
| D6, D7 | B5819W | Full-wave rectifier to +5V\_ISO |
| U4 | TLV76733DRVR LDO (C2848334) | +3V3\_ISO |
| C22 | 2.2 nF Y1, not fitted | Optional GND\_F to GND\_ISO stitching |
| D8 | Green LED | PWR\_ISO |

**New for this board: 12 V for the sensor**

The sensor needs 10–30 V, which the isolated supply doesn't provide. A TPS61040 boost (or an MT3608) steps +5V\_ISO up to 12 V. That feed then goes through the high-side P-FET switch, the 50 mA PTC and the SMAJ18A TVS to J3 (see RS485). The sensor draws under 10 mA at 12 V, about 0.12 W, which is roughly 30 mA from +5V\_ISO. This replaces the B2412S-1WR3, so the board now has only one isolation transformer.

**Load budget (estimates)**

| Rail | Loads | Typical | Peak |
| --- | --- | --- | --- |
| +3V3\_ISO | MCU about 30 mA, LEDs 6 mA, ISO1042 VCC1 up to 3.5 mA, RS485 transceiver about 1 mA | About 40 mA | About 45 mA |
| +5V\_ISO | U4 plus the sensor boost | About 70 mA (0.35 W) | About 80 mA |
| +5V\_F | SN6505B input (about 80% conversion), plus ISO1042 VCC2: 2.8 mA recessive, up to 73 mA while transmitting ([ISO1042](https://www.ti.com/lit/gpn/ISO1042)) | About 95 mA | About 175 mA |
| CAN\_V+ (24 V) | U2 at about 85% | About 25 mA | About 45 mA |

**Notes**

- The eFuse breaker trips at 146 mA, three times this node's 45 mA peak. Its 9 ms soft start keeps hot-plug inrush well clear of the trip point.
- T1 is checked against its datasheet. It has no power rating, but nothing in it limits this 0.35 W load:
  - Volt-seconds: the core is rated 11 V·µs minimum. Each half-cycle puts about 6 V·µs on it at 5.16 V and 424 kHz, and about 8 V·µs even at 5.5 V with the oscillator 20% slow.
  - Copper: about 90 mA of primary current through 155 mΩ per half-winding (310 mΩ max end to end) loses about 1 mW.
  - Output: +5V\_ISO should sit near 5.3 V, enough headroom for the TLV76733 and the boost.
  - Isolation: 3 kV DC for 1 s with 15 pF coupling. That is functional isolation: fine behind the arrestor, but lower than the ISO1042's 5 kVrms, so T1 is the barrier's weakest link.
- The MCU can't measure the 24 V bus. +5V\_ISO doesn't track it either, because it comes from the regulated +5V\_F. The heartbeat reports the sensor's 12 V rail instead, so the mainboard should watch bus voltage at its own end.
- The encoder sheet's note about keeping L1 10 mm from the magnet axis doesn't apply here: this board has no magnet.

## CAN interface

The CAN interface is the encoder board's sheet (can.kicad\_sch, rev 1.4), copied unchanged. It is a TI ISO1042 isolated transceiver with bus protection, an optional common-mode choke and switchable split termination. The bus runs at 500 kbit/s. Its logic side is the isolated domain (+3V3\_ISO, GND\_ISO) and its bus side is the field domain (+5V\_F, GND\_F = CAN\_GND), so this board follows the same two-domain layout (see Power).

**Parts on the copied sheet**

| Ref (encoder sheet) | Part | Function |
| --- | --- | --- |
| U5 | ISO1042DWR, SOIC-16W (LCSC C1848126) | Isolated CAN FD transceiver: ±70 V bus fault, 5000 Vrms isolation, classic CAN to 1 Mbps ([datasheet](https://www.ti.com/lit/gpn/ISO1042)). VCC1 = +3V3\_ISO, VCC2 = +5V\_F, pins 11 and 16 joined. |
| R12 | 10 kΩ | TXD pull-up to +3V3\_ISO, so the bus stays recessive while the MCU is in reset |
| C9, C12 | 100 nF, 1 µF | VCC1 decoupling |
| C10, C11, C13 | 100 nF, 100 nF, 1 µF | VCC2 decoupling |
| L2 | TDK ACT45B-510-2P-TL003, 51 µH CMC, not fitted | To use it: fit L2, remove R13 and R14 |
| R13, R14 | 0 Ω | Choke bypass, fitted |
| D5 | PESD2CANFD27V, SOT-23 (LCSC C54561881) | 27 V CAN TVS to GND\_F |
| R15, R16, C14 | 2 × 60.4 Ω (1206) + 4.7 nF | Split termination |
| SW3 | DSIC02LSGET 2-pos DIP | Both ON = terminated. Last node on the bus only. |

**Notes on bringing the sheet across**

- Sheet pins: CAN\_TX (input), CAN\_RX (output), CAN\_H, CAN\_L. The ISO1042 has no standby pin, so the MCU needs no STB line.
- SW3's footprint points at `CANEncoder:Kingtek_DSIC02LSGET`, not the MyParts library its symbol defaults to. Copy that footprint into this project or repoint it to `MyParts:Kingtek_DSIC02LSGET`. Re-annotate after import: the symbol instances still belong to the can-encoder project.
- The bus supply tops out at 26.4 V, just under D5's 27 V rating. A CAN\_V+-to-CAN\_H miswire therefore won't make D5 conduct continuously, and the ISO1042 itself tolerates ±70 V.
- The RJ45s and both supplies come from the encoder board's bus\_power and iso\_power sheets (see Power).

**Connector pinout (from bus\_power.kicad\_sch, CiA 303-1)**

| RJ45 pin | Signal |
| --- | --- |
| 1 | CAN\_H |
| 2 | CAN\_L |
| 3, 7 | CAN\_GND (GND\_F) |
| 4, 5 | Not connected |
| 6 | CAN\_SHLD, passed straight through J1 to J2 |
| 8 | CAN\_V+ (24 V) |

**Bit timing at 500 kbit/s**

Run FDCAN from a 40 MHz kernel clock (PLL from the 8 MHz HSE) with prescaler 5. That gives 16 time quanta per bit: 1 sync + 13 (seg 1) + 2 (seg 2), SJW 2, for an 87.5% sample point. If the mainboard and encoder board use a different sample point, match theirs. At five frames per second this node uses about 650 bit/s, roughly 0.13% of the bus.

## RS485 sensor interface

The RS485 port sits in the isolated domain, alongside the MCU. The ISO1042 and transformer T1 separate that whole domain from the CAN bus and the 24 V supply, so a fault or surge on the sensor cable can't reach the other nodes. The transceiver can therefore be an ordinary 3.3 V part, and the ISOW1432 is no longer needed.

**Logic side (to MCU)**

- Transceiver: TI THVD1450 or a similar 3.3 V half-duplex RS485 part, powered from +3V3\_ISO with 100 nF.
- TXD and RXD to USART2 (PA2/PA3). DE to PA1, USART2's hardware DE pin, so the UART times the driver itself. /RE tied to GND\_ISO keeps the receiver always on.

**Bus side (to sensor)**

| Item | Part / value | Purpose |
| --- | --- | --- |
| A/B TVS | SM712 (−7 / +12 V asymmetric) to GND\_ISO | Fine-stage clamp behind the DIN-rail arrestor |
| Series resistors | 10 Ω pulse-rated, one in A and one in B | Shares surge energy with the arrestor and the TVS |
| Termination | 120 Ω via jumper, not fitted by default | At 7 m and 4800 baud, reflections don't matter |
| Bias resistors | Footprints for about 680 Ω: A up to +3V3\_ISO, B down to GND\_ISO. Not fitted. | Fit only if the sensor misbehaves on an idle, unterminated bus |
| Sensor power switch | TPS61040 boost from +5V\_ISO to 12 V, then a high-side P-FET driven by an NPN from PB5 | Firmware can power-cycle the sensor |
| Sensor power fuse | PTC, about 50 mA hold, after the switch | Limits a shorted cable |
| Sensor power TVS | SMAJ18A, sensor feed to GND\_ISO | Fine-stage clamp on the power pair |
| Ferrite beads | On sensor power and ground at J3 | Keeps switching noise off the cable |
| GND\_ISO bleed | 1 MΩ in parallel with 4.7 nF, 2 kV Y capacitor, GND\_ISO to the chassis lug | Stops the isolated domain floating up. Holds it to PE during a surge without a DC ground loop. |

**Sensor wiring**

| Sensor wire | Signal | Board terminal |
| --- | --- | --- |
| Brown | VCC (10–30 V) | 12 V boost output, via the sensor switch |
| Black | GND | GND\_ISO |
| Yellow | 485-A | A |
| Blue | 485-B | B |

The field cable, the arrestor and the earthing are covered in the next section.

## Field wiring and surge protection

The board lives in the utility box with the controller and the servo drives, with no enclosure of its own. The sensor is at most 7 m away. All four sensor wires enter the box through one Citel DLA2-24D3 on the DIN rail, which protects both pairs (RS485 and power) in a single module.

**Selected arrestor: Citel DLA2-24D3** ([datasheet](https://mouser.com/datasheet/2/785/INC_202501EN_DLA2_24D3-2256187.pdf), about $121 at [Zoro](https://zoro.com/citel-line-protector-24v-4-dla2-24d3/i/G502664196))

| Spec | Value | Fit for this node |
| --- | --- | --- |
| Lines | 2 pairs, 4 wires + shield + ground | Pair 1: A/B. Pair 2: sensor power and GND\_ISO. |
| Max continuous voltage (Uc) | 28 V DC | Well above the regulated 12 V sensor feed |
| Max load current | 300 mA | Sensor draws under 10 mA |
| Series resistance | 4.7 Ω per line | About 0.1 V drop on the power pair, negligible for RS485 at 4800 baud |
| Residual voltage | 40 V | Board's secondary protection takes it from there (below) |
| Technology | Gas tube + TVS hybrid, up to 10 Mbps |  |
| Surge rating | 20 kA Imax (8/20 µs), 5 kA Iimp (10/350 µs) |  |
| Listing | UL 497B |  |
| Spare plug-in module | DLA2M-24D3 | Replace after a strike without rewiring |

**Wiring, from mast to board**

1. Sensor's 1.5 m adapter cable to the 7 m field cable, spliced in a small IP67 junction box with glands at the mast.
2. 7 m field cable: outdoor, UV-rated, shielded 2-pair, 22–24 AWG. Shielded outdoor CAT5e works. One twisted pair carries A/B, the other carries power and ground.
3. Into the utility box through a gland, straight to the DLA2-24D3's unprotected (line) side. Land the shield on the arrestor's shield terminal. Leave the shield unconnected at the mast.
4. Arrestor ground terminal to the box's PE bar: 2.5 mm² (14 AWG), as short and straight as possible. This connection matters more than anything on the board.
5. Arrestor protected side to board J3: short wires, kept away from the servo motor cables. Where they must cross, cross at 90°.
6. Board chassis lug (the bottom-left mounting hole) to the box through a metal standoff. The shielded box is bonded to the same PE bar, so the GND\_ISO bleed network and the arrestor share one earth reference.

**How the arrestor and the board share a surge**

- The arrestor is the coarse stage. Its gas tube carries the bulk current to PE, and its TVS clamps the residual to about 40 V.
- The board is the fine stage. On A/B, the arrestor's 4.7 Ω plus the board's 10 Ω limit what reaches the SM712 to a couple of amps. On the power pair, the 4.7 Ω, the 50 mA PTC and the ferrite do the same for the SMAJ18A.
- GND\_ISO connects to chassis/PE through 1 MΩ in parallel with a 4.7 nF, 2 kV Y capacitor. During a surge, the lines are clamped to PE and GND\_ISO is held to PE by the capacitor, so the voltage between them stays within the board TVS ratings. In normal running, no DC ground loop forms with the servo drives' ground.
- No arrestor is needed at the mast for a 7 m run. Bond the mast to the same site earth as the utility box.

**Alternatives considered**

| Option | Notes |
| --- | --- |
| Citel DLA-12D3 (data) + DLA-24D3 (power) | Two 1-pair modules. The data module is rated for RS232/RS485 with Uc 15 V, so A/B are clamped tighter. Costs about twice as much: the DLA-12D3 alone is $110 at [Mouser](https://www.mouser.com/c/?q=DLA-12D3). Worth it only if the board's SM712 stage is ever left off. |
| DEHN BLITZDUCTOR XT BXT ML4 BD 24 | Two balanced pairs, LifeCheck wear monitoring. Needs a separate BXT BAS base part and costs more. |
| Phoenix Contact TTC-6P-2X2-24-PT-I | Very narrow, two floating 2-wire circuits, push-in terminals. Plug and base sold separately. |

## MCU and pin map

The STM32G431CBT6 (LQFP48, 128 KB flash) covers the job with spare pins. FDCAN1 goes on PA11/PA12 rather than PB8/PB9, because PB8 doubles as BOOT0 on the G4. If you'd rather match the encoder board's MCU, the STM32G0B1CBT6 is a cheaper FDCAN part. Then re-check the alternate functions in CubeMX before layout.

| Function | Pin | Peripheral / AF | Notes |
| --- | --- | --- | --- |
| CAN RX | PA11 | FDCAN1\_RX, AF9 | To transceiver RXD |
| CAN TX | PA12 | FDCAN1\_TX, AF9 | To transceiver TXD |
| Spare | PB4 | GPIO out | Free: the ISO1042 has no standby pin |
| RS485 TX | PA2 | USART2\_TX, AF7 | To RS485 transceiver DI |
| RS485 RX | PA3 | USART2\_RX, AF7 | From RS485 transceiver RO |
| RS485 DE | PA1 | USART2\_DE, AF7 | Hardware driver enable |
| Sensor power enable | PB5 | GPIO out | High = sensor on, through an NPN driving the high-side P-FET. A 100 k pull-down holds the sensor off until firmware starts. |
| Sensor 12 V sense | PA0 | ADC1\_IN1 | 100 k / 20 k divider, 100 nF. The bus itself can't be measured from the isolated side. |
| Status LED | PB0 | GPIO out | Heartbeat and fault codes |
| CAN activity LED | PB1 | GPIO out |  |
| RS485 activity LED | PB2 | GPIO out |  |
| Node ID DIP (4 bit) | PB12–PB15 | GPIO in, pull-ups | 16 addresses |
| Debug UART | PA9 / PA10 | USART1, AF7 | 3 test pads (TX, RX, GND), 115200 baud |
| I2C expansion | PA15 / PB7 | I2C1\_SCL / SDA, AF4 | SHT45 at 0x44, 2.2 kΩ pull-ups to +3V3\_ISO. No expansion header, to save space. |
| SWD | PA13 / PA14 / PB3 / NRST | SWDIO / SWCLK / SWO | Tag-Connect TC2030-NL footprint |
| HSE | PF0 / PF1 | 8 MHz crystal | Needed for FDCAN timing |
| BOOT0 | PB8 | — | 10 k pull-down |

VDDA and VREF+ get a ferrite and 1 µF + 100 nF, so the sensor-rail reading stays clean.

## Connectors and mechanical

The board is 50 × 50 mm with an M3 hole in each corner. It mounts on standoffs next to the controller board inside the shielded utility box, with no enclosure of its own. It fits, but only with both RJ45s along one edge and a densely packed isolated half.

*Floorplan (text version of the doc's drawing).* Top view, mm, origin at the board's top-left corner, x to the right, y down. Zones are to scale; part outlines are indicative, not placement.

| Item | x (mm) | y (mm) | Notes |
|---|---|---|---|
| Board outline | 0–50 | 0–50 | 4-layer, top-side assembly |
| M3 holes | centres (3.5, 3.5), (46.5, 3.5), (3.5, 46.5), (46.5, 46.5) | | 3.2 mm drill, ~6.4 mm keepout. Bottom-left (3.5, 46.5) = chassis lug for the GND_ISO bleed; others unconnected |
| J1 CAN in (RJ45) | 8.0–23.9 | 0–21.3 | Opening on the top edge; body assumed 15.9 × 21.3 mm |
| J2 CAN out (RJ45) | 26.1–42.0 | 0–21.3 | As J1 |
| SW4 on/off | 0.4–6.3 | 7.8–19.9 | SS-12F49-G050, vertical, ~14 mm tall; Q20 and gate parts next to it in the field zone |
| SW3 termination DIP | 43.0–49.5 | 7.5–20.5 | Right edge |
| Field zone parts | 0.8–49.2 | 21.8–28.0 | eFuse, TVS, 5 V buck, SN6505B, CAN protection |
| Isolation gap | full width | 30.0–34.0 | Drawn 4 mm wide, centre line y = 32.0. Copper-free across the full width; only the ISO1042, T1 and the optional C22 span it (see Layout rules) |
| T1 | 8.0–18.3 | 28.5–35.6 | Straddles the gap |
| ISO1042 | 32.0–42.3 | 27.0–37.3 | Straddles the gap |
| RS485 + sensor power | 2.0–19.5 | 36.5–41.5 | THVD1450, SM712, boost, P-FET switch, PTC |
| J3 sensor terminal | 7.5–23.5 | 42.0–50.0 | 4-pos 3.81 mm, on the bottom edge |
| MCU | 25.0–34.0 | 37.5–46.5 | STM32G431CBT6 |
| LDO, SWD, ID DIP | 35.0–43.0 | 38.5–49.0 | TLV76733, TC2030-NL pads, SW1 |
| SHT45 | 44.5–49.0 | 37.5–42.0 | Edge-slotted island, slot from about (43.4, 36.4) to the right edge, down to y 43.1 |

The two RJ45s take 32 mm of the top edge and 21 mm of depth, which pushes the barrier down to about 30 mm. That leaves roughly 16 mm for the whole isolated side.

| Ref | Part | Position | Notes |
| --- | --- | --- | --- |
| J1, J2 | X12ADGWA3DY1027 RJ45 (bus\_power sheet) | Top edge, side by side | CAN in and out, wired in parallel. Never a magjack: its centre taps would load CAN\_V+ and the pairs. |
| SW4 | SS-12F49-G050 vertical slide switch (LCSC C2876010), plus Q20 gate circuit | Left edge, field zone | 24 V on/off (see Power) |
| SW3 | DSIC02LSGET 2-pos DIP (can sheet) | Right edge, beside J2 | CAN termination |
| J3 | 4-pos pluggable terminal, 3.81 mm pitch | Bottom edge, between the lower holes | Sensor: switched 12 V, GND\_ISO, A, B. Wired from the arrestor's protected side; the cable shield ends at the arrestor. |
| J4 | Tag-Connect TC2030-NL footprint | Isolated zone | SWD programming |
| SW1 | 4-pos DIP, 1.27 mm pitch | Isolated zone | Node ID |
| TP | 3 test pads | Isolated zone | Debug UART (TX, RX, GND), in place of a header |

**What it takes to fit 50 × 50 mm**

- 4-layer board (signal, GND, power, signal), parts on the top side only.
- 0402 passives in the isolated zone. 0603 is fine on the field side.
- J3 at 3.81 mm pitch instead of 5.08 mm, with no fifth shield position, since the shield ends at the arrestor.
- The debug UART goes on test pads, and the J6 I2C expansion header is dropped, because the SHT45 is on the board.
- If placement still won't close, go to 50 × 60 mm and put the extra 10 mm into the isolated zone.

**Layout rules**

- Leave a copper-free isolation gap across the full board width between the field and isolated zones. It runs under the ISO1042 and T1 (and the optional C22 Y1 capacitor), and must be at least as wide as their package creepage. No pour, trace or via crosses it.
- Route the CAN pair as a 120 Ω differential pair from the RJ45s to the ISO1042, with D5 right at the connectors.
- Join J1 pin 8 to J2 pin 8 (CAN\_V+) with a short, wide pour. The two jacks sit side by side, so this path is only a few millimetres long.
- Mounting holes: the top two sit in the field zone and the bottom two in the isolated zone. Make three of them non-plated, or plated with no net. The bottom-left hole is the chassis lug: plated, tied to the GND\_ISO bleed network, and mounted on a metal standoff to the box, next to J3 and the sensor TVS. No hole connects to GND\_F. The RJ45 shells reach GND\_F only through the bus\_power sheet's 1 MΩ in parallel with 4.7 nF (R2 is the hard-tie option).
- SHT45: on the right edge of the isolated zone, at least 10 mm from the TLV76733, SN6505B, T1, LMR51606 and the MCU. Cut slots on three sides and keep pour out from under it.
- Put the fault and power LEDs (D2, D4, D8) along the left edge near SW4, so the switch and its state can be seen together. SW4 stands vertically (about 14 mm tall), so it can be reached from above with the board mounted. Place Q20 and its gate parts in the field zone next to it.
- In the box, keep the board at least 10 mm from servo-drive heatsinks, and route motor cables away from the sensor wiring and the CAN cables.

## SEN0657 Modbus reference

The sensor answers function 0x03 (read) and 0x06 (write) at 4800 baud, 8N1, address 1. All values are 16-bit, high byte first. DFRobot's FAQ asks for at least 200 ms between polls and a response timeout of at least 200 ms. Sources: [Modbus-RTU reference](https://wiki.dfrobot.com/sen0657/docs/21686), [example code](https://wiki.dfrobot.com/sen0657/docs/21687).

**Measurement registers (read with 0x03)**

| Register | Quantity | Raw to engineering units | Notes |
| --- | --- | --- | --- |
| 0x01F4 | Wind speed | ÷ 10 → m/s | 0–40 m/s |
| 0x01F6 | Wind direction, 8 sectors | as is | 0 = N, 2 = E, clockwise |
| 0x01F7 | Wind direction | as is → degrees | 0–359, 0 = N |
| 0x01F8 | Humidity | ÷ 10 → %RH |  |
| 0x01F9 | Temperature | int16 ÷ 10 → °C | Treat as signed. DFRobot's sample 0xFF9B only makes sense as −10.1 °C. |
| 0x01FA | Noise | ÷ 10 | Not fitted on the 7-in-1; ignore |
| 0x01FB / 0x01FC | PM2.5 / PM10 | as is | Not fitted on the 7-in-1; ignore |
| 0x01FD | Pressure | ÷ 10 → kPa | Register table says "actual value", but the example code divides by 10. Confirm on the bench. |
| 0x01FE / 0x01FF | Light, high / low word | uint32 → lux | 0–200,000 lux |
| 0x0201 | Rainfall | ÷ 10 → mm | Accumulated; zero with 0x6002 |

**Configuration and calibration (write with 0x06)**

| Register | Function | Value |
| --- | --- | --- |
| 0x07D0 | Device address | 1–254 |
| 0x07D1 | Baud rate code | 0 = 2400, 1 = 4800, 2 = 9600, 3 = 19200, 4 = 38400, 5 = 57600, 6 = 115200, 7 = 1200 |
| 0x6000 | Wind direction offset | 0 = normal, 1 = rotate 180° |
| 0x6001 | Wind speed zero | 0xAA (takes 10 s) |
| 0x6002 | Rainfall zero | 0x5A |

**Polling plan**

The example code reads four blocks: 0x01F4 × 4, 0x01F8 × 2, 0x01FD × 3 and 0x0201 × 1. With 200 ms spacing that fills about 800 ms, which just fits a 1 s cycle. On the bench, first try one 14-register read from 0x01F4. If the sensor accepts it, a full update takes one transaction of 8 + 33 bytes, about 85 ms at 4800 baud. If it refuses (0x01F5 is undocumented), fall back to the four blocks.

Example frame from DFRobot: request `01 03 01 F4 00 01 C4 04`, reply `01 03 02 00 7D 78 65` = 12.5 m/s.

## CAN message map

The node uses 11-bit IDs of the form 0x5N0–0x5N9, where N is the 4-bit DIP node ID. Data frames go out at 1 Hz by default, and the mainboard can change the rate. No bus-wide ID scheme exists yet, so treat these IDs as placeholders. The frame contents and rates can stay as they are when the scheme is designed.

Multi-byte fields are little-endian, the STM32's native order and the reverse of Modbus. Byte 7 of every data frame carries a 4-bit sequence counter (high nibble) and 4 status bits (low nibble), so the mainboard can spot stale or missing data.

| ID | Name | Direction | Rate | Payload (bytes: field) |
| --- | --- | --- | --- | --- |
| 0x5N0 | WX\_WIND | Node → main | 1 Hz | 0–1: speed u16, 0.1 m/s · 2–3: direction u16, degrees · 4: sector u8 · 5–6: 10-min gust u16, 0.1 m/s · 7: seq/status |
| 0x5N1 | WX\_WIND\_AVG | Node → main | 1 Hz | 0–1: 2-min mean speed u16, 0.1 m/s · 2–3: 2-min vector-mean direction u16, degrees · 4–5: 10-min mean speed u16, 0.1 m/s · 6: reserved · 7: seq/status |
| 0x5N2 | WX\_ATMOS | Node → main | 1 Hz | 0–1: temperature s16, 0.1 °C · 2–3: humidity u16, 0.1 %RH · 4–5: pressure u16, 0.1 kPa · 6: reserved · 7: seq/status |
| 0x5N3 | WX\_LIGHT\_RAIN | Node → main | 1 Hz | 0–3: light u32, lux · 4–5: rainfall u16, 0.1 mm · 6: reserved · 7: seq/status |
| 0x5N4 | WX\_BOX | Node → main | Every 10 s | 0–1: box temperature s16, 0.01 °C · 2–3: box humidity u16, 0.01 %RH · 4–5: dew point s16, 0.01 °C · 6: flags (bit 0 condensation risk, bit 1 SHT45 error) · 7: seq/status |
| 0x5N7 | WX\_HEARTBEAT | Node → main | 1 Hz | 0: state u8 · 1: fault flags u8 · 2–3: sensor 12 V rail u16, 10 mV · 4–5: Modbus errors u16 (rolling) · 6: firmware version u8 · 7: seq/status |
| 0x5N8 | WX\_CMD | Main → node | On demand | 0: command · 1–7: arguments (table below) |
| 0x5N9 | WX\_CMD\_ACK | Node → main | Reply | 0: command echoed · 1: result (0 = OK) · 2–7: returned data |

**Status bits (low nibble of byte 7)**: bit 0 sensor not answering, bit 1 CRC or framing error on the last poll, bit 2 sensor powered off, bit 3 value out of range or stale.

**Commands (WX\_CMD byte 0)**

| Code | Command | Arguments |
| --- | --- | --- |
| 0x01 | Set publish period | 1–2: period u16, ms (min 1000) |
| 0x02 | Power-cycle sensor | 1: off time u8, 100 ms units |
| 0x03 | Zero rainfall | none (writes 0x5A to 0x6002) |
| 0x04 | Zero wind speed | none (writes 0xAA to 0x6001; sensor busy 10 s) |
| 0x05 | Raw Modbus read | 1–2: register u16 · 3: count u8 (≤ 2). Values return in the ACK. |
| 0x06 | Raw Modbus write | 1–2: register u16 · 3–4: value u16 |
| 0x07 | Wind direction offset | 1: 0 = normal, 1 = rotate 180° |
| 0x7F | Reboot node | 1–2: key 0xA55A |

## Firmware architecture

The firmware is a bare-metal superloop on the STM32 HAL/LL, with no RTOS. A 1 ms SysTick drives three small state machines: Modbus master, CAN publisher and sensor health. Everything below fits easily in the G431's 128 KB flash and 32 KB RAM.

| Module | Job | Implementation notes |
| --- | --- | --- |
| `modbus_master` | Build requests, send, collect and validate replies | USART2 with hardware DE (CR3.DEM). End of frame comes from the USART receiver timeout (RTO = 3.5 characters) with DMA RX. CRC-16/Modbus by table. |
| `wx_sensor` | Poll schedule, decode, scale, range-check | One 14-register read, or the 4-block fallback. Temperature parsed as int16. |
| `wind_stats` | 2-min and 10-min means, 10-min gust | 600-sample ring buffer at 1 Hz. Direction mean via summed sin/cos, so 350° and 10° average to 0°, not 180°. |
| `can_node` | FDCAN init, filters, TX scheduling, command handling | 500 kbit/s, 87.5% sample point. Hardware filter accepts only 0x5N8. Automatic bus-off recovery. TX through the FIFO. |
| `health` | Sensor-rail ADC, sensor watchdog, LEDs | 5 missed polls in a row power-cycle the sensor (2 s off), with backoff up to 60 s. |
| `config` | Persistent settings | Last flash page: publish period, sensor baud, wind offset. Node ID read from the DIP at boot. |
| box\_climate | Read the SHT45, compute dew point, flag condensation risk | I2C1 at 0x44, high-precision measurement every 10 s, CRC-8 checked. Dew point by the Magnus formula. Condensation risk when box temperature is within 3 °C of the dew point. Skip readings taken just after a heater pulse. |

**One poll cycle**

1. Send the read request. Bus turnaround is handled by the USART's DE timing.
2. Wait for the receiver timeout or a 300 ms deadline.
3. Check address, function, byte count and CRC. On failure, set the status bit and count the error.
4. Decode and scale into the shared `wx_data` struct, stamped with the tick time.
5. Update the wind statistics.
6. On the publish tick, send frames 0x5N0–0x5N3, then the heartbeat.

An independent watchdog (IWDG, about 2 s) is kicked from the main loop only. A stuck Modbus or CAN state then resets the node. After power-up, the first poll waits 2 s for the sensor to boot. That delay is my guess, not a DFRobot figure, so tune it on the bench.

## Preliminary BOM

These are the main active parts and connectors. Passives follow each datasheet's reference circuit. The three encoder-board sheets bring their LCSC part numbers with them. Check stock for the new parts when you pick footprints.

| Ref | Part | Qty | Function |
| --- | --- | --- | --- |
| U1 | STM32G431CBT6 | 1 | MCU |
| bus\_power sheet | TPS26600PWPR eFuse, LMR51606XDBVR buck + 33 µH, SMBJ28CA, 2 × X12ADGWA3DY1027 RJ45, LEDs, shell RC | 1 set | 24 V input protection, +5V\_F, CAN connectors |
| can sheet | ISO1042DWR, PESD2CANFD27V, 2 × 60.4 Ω + 4.7 nF, DSIC02LSGET DIP, ACT45B choke (not fitted) | 1 set | Isolated CAN |
| iso\_power sheet | SN6505BDBVR, MXPP6-3K6110 (or LT31-111), 2 × B5819W, TLV76733DRVR | 1 set | +5V\_ISO and +3V3\_ISO |
| U10 | THVD1450 or similar 3.3 V RS485 | 1 | RS485 transceiver |
| U11 | TPS61040 boost (or MT3608) + inductor | 1 | 12 V sensor supply from +5V\_ISO |
| Q1, Q2 | P-FET (≥30 V) + NPN | 1 each | Sensor power switch |
| D10 | SM712 | 1 | RS485 surge |
| D11 | SMAJ18A | 1 | Sensor supply TVS |
| F1 | PTC about 50 mA hold | 1 | Sensor output |
| Y1 | 8 MHz crystal | 1 | HSE |
| J3 | 4-pos 3.81 mm pluggable terminal | 1 | Sensor |
| SW1 | 4-pos DIP, 1.27 mm pitch | 1 | Node ID |
| U12 | SHT45-AD1B-R2, DFN-4 1.5 × 1.5 mm | 1 | Utility-box temperature and humidity |
| SW4 | SS-12F49-G050 vertical SPDT slide, through-hole, 24 V DC / 1 A (LCSC C2876010), same part as the dish controller | 1 | 24 V on/off, drives Q20's gate |
| Q20 | SQJ457EP P-FET, −60 V, PowerPAK SO-8 | 1 | 24 V on/off switch element, ahead of the eFuse |
| D20 | BZT52C15 15 V zener | 1 | Q20 gate clamp |
| R20, R21 | 100 kΩ, 47 kΩ | 1 each | Q20 gate pull-up and pull-down |

Also on the board: the 4.7 nF, 2 kV Y capacitor and 1 MΩ bleed resistor (GND\_ISO to chassis), and the unfitted RS485 bias resistor footprints.

Off-board: Citel DLA2-24D3 arrestor (spare module DLA2M-24D3), DIN-rail PCB carrier, 7 m outdoor shielded 2-pair cable, IP67 junction box at the mast, and 2.5 mm² PE wire.

## Open questions and next steps

All three encoder-board sheets (CAN, bus power, isolated power), the bitrate and the bus limits are in, so the design is ready for schematic capture.

- [x] Share the encoder board's CAN sheet: transceiver, ESD, termination, connector part numbers and RJ45 pinout. Then fix the CAN interface section to match it.
- [ ] No bus-wide CAN ID scheme yet. The 0x5N0 map here is a placeholder to fold in once the scheme is designed. Sample point still to confirm (87.5% assumed).
- [x] 24 V bus tolerance and total bus current. This decides whether the fixed-input B2412S is enough and how wide the CAN\_V+ pass-through must be.
- [x] Cable run settled: 7 m at most, through a Citel DLA2-24D3 in the utility box. RS485 termination stays off.
- [x] Share the encoder board's power and connector sheets: how +5V\_F and +3V3\_ISO are made, and the RJ45 pinout. Then those parts can match too.
- [x] T1 checked: volt-seconds, copper loss and isolation are all fine at 0.35 W.
- [x] On/off switch: matched to the cm5-servo-dish-controller, so both boards use one part: SS-12F49-G050 (C2876010) on the gate of a SQJ457EP P-FET.
- [x] RJ45 part confirmed as X12ADGWA3DY1027 (LCSC C2916453). Still to check: its body size against your XKB\_X12ADGWA3DY1027 footprint courtyard before placement. The floorplan assumes 15.9 × 21.3 mm.
- [ ] Bench test 1: does a single 14-register read from 0x01F4 work?
- [ ] Bench test 2: is the pressure register in 0.1 kPa, and does temperature go negative as int16 (freezer test)?
- [ ] Next deliverables: KiCad schematic, then the firmware skeleton (Modbus master + FDCAN) on a NUCLEO-G431KB before the board arrives.
