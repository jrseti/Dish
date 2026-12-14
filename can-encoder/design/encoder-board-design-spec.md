# CAN Encoder Board — Design Specification

**Revision:** 1.4 — **schematic captured; the spec matches the captured design** — 2026-12-03 (see §16). Rev 1.0, ready for schematic capture: 2026-12-02
**Owner:** Jon (Bramson Welch & Associates)
**Target tools:** KiCad 10 (10.0.1, as on the main board; KiCad 9 cannot open the captured files), JLCPCB fab + PCBA, firmware in STM32CubeIDE + CANopenNode
**Status legend:** ✅ decided · 🟡 proposed (awaiting Jon) · ❓ open question · 🔍 verify stock/LCSC # at schematic time
**Companion files:** `design_notes.md` (calculations, decisions D1–D7, capture and review notes) and `bom_draft.csv` in this folder. The KiCad project is in `../kicad/`, and the CubeMX file is `../stm32/encoder_stm32.ioc`.

---

## 1. Purpose

One board per dish axis (azimuth, elevation) reading axis angle through a magnetic encoder on a geared shaft, reading the two NC end-of-travel limit switches, and publishing position + limit state over isolated CANopen to the main controller. Two boards are daisy-chained from the main PCB over RJ45/CAT5e-6 (max run ≈ 3 m). The main PCB also commands the axis servo drive (DSY-C series, e.g. DSY-C400L2A2-M17S) over CANopen; each axis's limit switches are wired as series current loops through this board (observe) and the drive's overtravel inputs (act), powered by a separate Mean Well DDR-60L-24 isolated 24 V supply.

## 2. Requirements (from Jon)

| # | Requirement | Status |
|---|---|---|
| R1 | Powered from 24 VDC on the CAN cable (CAN_V+), protected by an eFuse. Supply is **regulated 24 V** | ✅ |
| R2 | Two RJ45 jacks: IN and optional pass-through to next node | ✅ |
| R3 | STM32 + associated circuitry in an isolated area | ✅ |
| R4 | STM32 with native CAN suitable for CANopen | ✅ |
| R5 | Magnetic angle encoder (AS5600 requested; better alternative wanted) | ✅ **MT6701** (§6) |
| R6 | Enclosure locates the shaft magnet over U7 and meshes the encoder gear with the 84-tooth dish gear | 56-tooth encoder gear for a 180° axis, enclosure dimensions in §11 |
| R7 | External I2C port on JLCPCB C160404 (JST SH 4-pin) | ✅ |
| R7a | **Switch to enable/disable on-board I2C pull-ups** (many Adafruit STEMMA QT boards already carry pull-ups) | ✅ §7.5 |
| R8 | Two NC limit switches, opto-isolated from the board; state published over CANopen | ✅ §9 |
| R9 | Limit switches also drive the **DSY-C servo drive** DI inputs over a ≤ 2 m cable | ✅ series loop, §9 |
| R10 | Limit loop and drive INCOM powered by a **Mean Well DDR-60L-24** isolated DC-DC | ✅ §9.2 |
| R11 | Simple on-board I²C temperature and humidity sensor, on one of the STM32's other I²C buses (added 2026-12-03) | ✅ **SHT40** on I2C3, §7.7 |

## 3. Mechanical context

- The dish shaft carries an 84-tooth module-1 spur gear with a 20° pressure angle, 51.5 mm bore and 16 mm face width. The 180° axis uses a matching 56-tooth encoder gear.
- Nominal shaft spacing is **70.0 mm**. The encoder gear has a 56 mm pitch diameter and a 58 mm tip diameter for standard, unshifted teeth.
- The external mesh turns the encoder 270° for 180° of dish travel. In a common viewing direction, dish displacement is −2/3 of encoder displacement.
- The single-turn reading repeats every 240° of dish travel. The full permitted range, including overtravel, must span less than 240° for a unique reading at startup. Confirm azimuth travel before selecting its gear.
- Firmware must map the raw angle into the calibrated travel interval across sensor wrap, then apply the gear ratio, installed direction and axis zero.

## 4. Isolation domains

| Domain | Reference | Contents |
|---|---|---|
| **F — Field / bus** | CAN_GND (RJ45 pins 3, 7) = 24 V return | RJ45 ×2, CAN_V+ pass-through, TVS, eFuse, 5 V buck, ISO1042 side 2, CAN termination, SN6505B + transformer primary. **No limit-switch circuitry.** |
| **L — Isolated logic** | GND_ISO | SN6505B transformer secondary + rectifier, 3.3 V LDO, STM32, MT6701, SHT40, I2C port + pull-up switch, LEDs, node-ID switch, SWD |
| **LS — Limit loop** | none on board (referenced to the external DDR-60L-24 output) | J3, J5, PTC F_LS, LS→MCU opto LEDs, each with an anti-parallel diode, RC and TVS across it |

Barrier-crossing parts only: ISO1042 (CAN, F↔L), transformer T1 driven by SN6505B U3 (power, F→L), optos LS→MCU (LS→L), optional stitching cap (§10).

## 5. Power

### 5.1 Input / protection (Domain F)
- CAN_V+ (RJ45 pin 8) and CAN_GND (pins 3, 7) are **tied straight through J1 ↔ J2** (pass-through, not through the eFuse). ✅ No second eFuse on the pass-through (rev A).
- TVS at input: ✅ **SMBJ28CA, bidirectional**. Its 45.4 V clamp is below the eFuse's 62 V abs max. It must be bidirectional: a unidirectional TVS conducts on a reversed input and defeats the TPS26600 reverse-polarity block (main-board finding).
- **eFuse: TI TPS26600PWPR** (HTSSOP-16, LCSC C544399) ✅: 4.2–60 V, integrated reverse-polarity protection, adjustable current limit, UVLO/OVP, IMON, FLT.
  - R6 = **56 kΩ ±1%**, giving a typical breaker threshold of **184 mA** for the local branch. Estimated worst steady draw is 78 mA at 24 V and 101 mA at the nominal 18.5 V falling UVLO (§5.4).
  - Supply is regulated 24 V → **UVLO ≈ 20 V rising and 18.5 V falling, OVP ≈ 28 V rising** (set by divider).
  - MODE: **circuit-breaker with auto-retry** (not continuous current limit), so a faulted node disconnects within ms instead of sitting at ILIM and loading the shared CAN_V+ supply.
  - dVdT cap for soft-start (inrush into buck input caps).
- FLT is on Domain F; ✅ not read by MCU in rev A (drive a red PWR_F fault LED from FLT if pin budget allows, otherwise leave as a test point).

### 5.2 Rails
| Rail | Domain | Source | Load | Notes |
|---|---|---|---|---|
| +24V_F | F | eFuse out | ≈ 35 mA typ, ≈ 80 mA worst case (§5.4) | |
| +5V_F | F | 24→5 V sync buck, **≥ 500 mA**, 60 V-class for surge margin: ✅ **TI LMR51606X** (4–65 V, 0.6 A, 400 kHz), set to 5.07 V | ISO1042 side 2, SN6505B input → ≈ 305 mA worst (§5.4) | |
| +5V_ISO (unregulated) | L | ✅ **TI SN6505B push-pull driver + 1:1.1 isolation transformer** (✅ Maxinmicro MXPP6-3K6110, with Linekey LT31-111 as a second source on the same footprint; D4) + B5819W Schottky full-wave rectifier + bulk cap | ≈ 237 mA sustained with the Qwiic load just below the highest current limit (design_notes §2.4); with the port off and the SHT40 heater on, ≈ 140 mA nominal, ≈ 180 mA with the heater at its 100 mA maximum | ≈ 5.0–5.5 V depending on load; feeds the 3.3 V LDO only. The transformer datasheet gives no current rating: measure this rail at about 240 mA on first boards |
| +3V3_ISO | L | LDO ≥ 300 mA, Vin up to ≥ 6 V: ✅ **TI TLV76733DRVR** (1 A, WSON-6, chosen for its 77.7 °C/W thermal resistance) | ≈ 47 mA typ, ≈ 181 mA worst incl. Qwiic 100 mA (§5.4) | |

### 5.3 Supplier restriction — no Mornsun parts ✅
Mornsun Guangzhou Science & Technology is on the OFAC SDN list (DigiKey flags its SKUs, e.g. B2424S-1WR3, as last-time-buy and non-cancellable). **Do not use Mornsun parts anywhere in this design**, including via LCSC/JLC. Replacement (SN6505B chosen):

| Function | Candidates | Notes |
|---|---|---|
| 5 V → 5 V_ISO (logic supply) | ✅ **TI SN6505B + transformer** (chosen). Alternatives if needed: Murata NME0505SC / MEJ1S0505SC (SIP, 1 W); RECOM R1SX-0505 (SMD, 1 W) | SN6505B route is fully SMD and JLC-assemblable |

### 5.4 Power budget (estimates — verify against final datasheets)
The limit loops are powered by the external DDR-60L-24 (≈ 4.6 mA per loop), **not** by this board.

| Load | Rail | Typical | Worst case | Notes |
|---|---|---|---|---|
| STM32G431 @ 170 MHz | 3V3_ISO | 30 mA | 50 mA | Run mode, peripherals on; can be cut by clocking lower |
| MT6701 | 3V3_ISO | 10 mA | 14 mA | Datasheet I_DD max |
| ISO1042 side 1 | 3V3_ISO | 2 mA | 4 mA | |
| LEDs (RUN, ERR, PWR_L) | 3V3_ISO | 4 mA | 6 mA | 2 mA each |
| Opto + I2C pull-ups | 3V3_ISO | 1 mA | 2 mA | |
| SHT40 + I2C3 pull-ups | 3V3_ISO | 0.4 mA | 2 mA | Heater pulses excluded (below) |
| **Qwiic port (J4)** | 3V3_ISO | 0 | **100 mA** | External load rating. R32 and both enabled pull-ups add up to 2.9 mA at nominal values. The calculated U10 minimum is 114.7 mA (§7.5) |
| **3V3_ISO total** | | **≈ 47 mA** | **≈ 181 mA** | Includes R32 and both Qwiic pull-ups with both lines low |
| SN6505B + transformer, ~75 % eff. | 5V_F | ≈ 63 mA | ≈ 238 mA | 5V_ISO power ÷ (0.75 × 5.07 V) |
| ISO1042 side 2 | 5V_F | ≈ 10–35 mA | ≈ 70 mA | Worst = bus held dominant (fault) |
| PWR_F LED | 5V_F | 2 mA | 2 mA | |
| **5V_F total** | | **≈ 100 mA (0.5 W)** | **≈ 310 mA (1.57 W)** | |
| **24 V input** (buck ~85 % eff.) | 24V | **≈ 25–35 mA (≈ 0.7 W)** | **≈ 75–80 mA (≈ 1.9 W)** | |

- Two boards on the chain: ≈ 160 mA worst case on CAN_V+ (RJ45 pin 8). Over 3 m of 24 AWG (pin 8 out, pins 3 + 7 return) the drop is ≈ 60 mV — negligible.
- Size the buck for ≥ 500 mA and the isolated supply for ≥ 1 W (≥ 1.2 W at 5V_ISO) to keep margin at worst case.
- The local breaker is set to 184 mA typical. A conservative 120 mA low-side estimate at nominal R6 gives about 19 mA over the estimated steady draw at 18.5 V. Verify the trip point and shared-bus behavior on hardware (design notes §2.1 and bench checks).
- SHT40 heater pulses (§7.7) are not in the table: at its 200 mW setting the heater adds 61 mA on 3V3_ISO and ≈ 20 mA at 24 V for ≈ 1 s, at ≤ 5 % duty. The eFuse limits current, so at 20 V input (UVLO) every figure is 1.2× higher, and the board cannot measure its input voltage. Firmware therefore runs **every heater setting only while the Qwiic port is off** (≤ 92 mA at 20 V with the heater at its 100 mA maximum; design_notes §2.10). A Qwiic overload with the bus held dominant during a brown-out can trip the eFuse by itself; it auto-retries (design_notes §2.1).

**System CAN_V+ budget** (main board CAN_V+ output holds 0.5 A at 85 °C):
| Node | Typical | Worst case |
|---|---|---|
| Encoder board ×3 | ≈ 90 mA | ≈ 240 mA (all Qwiic ports at 100 mA, CAN dominant) |
| RS485→CAN weather node (board only) | ≈ 30 mA | ≈ 60–80 mA (estimate, to be designed) |
| **Total** | **≈ 120 mA** | **≈ 300–320 mA** → ≈ 180 mA headroom |
- Weather-station sensors themselves should **not** be powered from CAN_V+ if they exceed the remaining headroom (heated/ultrasonic sensors can draw watts); use the DDR-60L-24 or a dedicated supply.
- First cable segment carries the whole chain (≈ 0.3 A on the pin 8 conductor) — within common practice for 24 AWG Cat5/6 and RJ45 contacts.

## 6. Encoder selection

| Sensor | Res. (digital) | Interface | Notes |
|---|---|---|---|
| AS5600 (requested) | 12-bit | I2C only (analog/PWM alt.) | Fixed I2C address 0x36, slow digital read |
| **MT6701** ✅ chosen: **MT6701CT-ACD-R** (C3202694, D1) | 14-bit | **SSI** (CRC-checked) or I2C; ABZ/UVW/analog/PWM | SOP-8, cheap. The STD variant (C3003196) went out of JLC stock. ACD differs only in factory ABZ defaults; the SSI frame is the same. Already used in Axis Commander |
| AS5047P (alt.) | 14-bit | SPI, ABI, UVW | Better-documented accuracy/dynamics, higher cost |
| MT6835 (alt.) | 21-bit | SPI | Consider if better accuracy than MT6701 is needed after calibration testing |

**Decision:** MT6701 read via SSI: SPI1 **full-duplex master** (three dummy bytes, so that each read is exactly the 24 clocks the datasheet requires; MOSI on PA7, not wired), **mode 1**, ≤ 4 MHz (2.66 MHz in the .ioc). CLK idles low; DO changes on the rising edge and is read on the falling edge (datasheet rev 1.9, Fig. 24/25). Keeps the I2C port free for external sensors.

**Resolution and accuracy at the dish axis with the 56-tooth encoder gear**
- 16,384 counts per encoder revolution over 240° of dish travel gives **0.01465° of dish travel per count**.
- The encoder’s angular error contributes two-thirds of that angle at the dish axis. Magnet eccentricity, gear runout and backlash also contribute to pointing error.
- Context: 2 m dish at 1420 MHz HPBW ≈ 7° — uncalibrated is usable. For higher frequencies or tighter pointing, a **firmware calibration table** (e.g. 64–256 points, built from sun/known-source scans or a reference encoder) is required. Treat calibration as a planned feature, not an option.

**Magnet:** diametrically magnetized NdFeB, Ø6 × 2.5 mm class; air gap per MT6701 datasheet. 🔍

## 7. Logic section (Domain L)

### 7.1 MCU
- ✅ **STM32G431CBT6** (LQFP48, Cortex-M4 170 MHz, 128 KB flash, FDCAN). Same family as main board's G474 → same HAL FDCAN driver and CANopenNode port.
- 8 MHz HSE crystal for CAN bit timing: ✅ YXC X32258MOB4SI (CL 12 pF, ±10 ppm).
- **Firmware update over CAN (D2).** No STM32G4 has an FDCAN ROM bootloader (AN2606 Rev 71). The G431's ROM bootloader offers only USART, I²C, SPI and USB DFU.
  - CAN update therefore uses a **user-flash bootloader** in the first 16–24 KB of flash: ST OpenBootloader built with its FDCAN interface, or CANopen program download (0x1F50) in a small resident loader.
  - FDCAN1 stays on PA11/PA12.
  - **ROM recovery:** pull the BOOT0 test pad high and reset, then flash over USART1 (PA9/PA10) on J7 or the UART test pads. BOOT0 is PB8, with a 10 kΩ pull-down (nSWBOOT0 = 1, the default).
- Non-volatile data (node config, zero offset, calibration table) stored in **internal flash** (reserved last page(s), written only on SDO command, not continuously). No external EERAM needed for the 180° axis.

### 7.2 Pin map ✅ (checked in CubeMX 2026-12-02, and again 2026-12-03 after the SHT40 change: `../stm32/encoder_stm32.ioc`; full table in design_notes §4)
| Function | Peripheral | Pins |
|---|---|---|
| CAN TX/RX → ISO1042 | FDCAN1, AF9 | PA12 (TX) / PA11 (RX); 10 kΩ pull-up on TX |
| MT6701 SSI | SPI1 (full-duplex master, mode 1) + GPIO CS | PA5 SCK, PA6 MISO (1 kΩ series), PA7 MOSI (not wired), PA4 CSN (4.7 kΩ pull-up) |
| External I2C port | I2C1, AF4 | PA15 SCL, PB7 SDA |
| On-board T/RH sensor (SHT40, §7.7) | I2C3, AF2 / AF8 | PA8 SCL, PB5 SDA |
| LS1_OK, LS2_OK (from optos) | GPIO in, EXTI11 / EXTI12 | PB11, PB12 (high = OK) |
| Node-ID DIP (4 bit) | GPIO in, internal pull-up | PB0, PB1, PB2, PB10 |
| CANopen RUN (green) / ERR (red) LED | GPIO out | PB14 / PB15 |
| Qwiic 3V3 enable (load switch EN) + fault flag | GPIO out / GPIO in | PB6 / PB13 |
| SWD | SWDIO / SWCLK / SWO / NRST | PA13 / PA14 / PB3 / NRST: ✅ STDC14 J6 and test pads |
| ST-LINK virtual COM | USART2, AF7 | PA2 TX / PA3 RX on J6 pins 14 / 13 |
| Debug UART | USART1, AF7 | PA9 TX / PA10 RX: J7 and TP1–TP3 for the console and ROM bootloader |
| HSE | OSC_IN / OSC_OUT | PF0 / PF1, 8 MHz crystal |
| BOOT0 | — | PB8: 10 kΩ pull-down, test pad |

### 7.3 MT6701 circuit
- VDD = 3.3 V_ISO, 100 nF + 1 µF local decoupling.
- MODE tied to VDD (I²C/SSI mode); the unused outputs (OUT, PUSH) go to test pads.
- Sensor centred on the encoder shaft at the PCB datum in §10.1. Magnetic clearance rules are in §10.3.

### 7.4 Absolute position and calibration
- Position = (raw angle − zero offset) mod 2^14, optionally corrected through the calibration table, scaled to the CiA 406 position value.
- Zero offset set by SDO write (or "set zero here" command) and saved to flash.
- Magnet field-strength status from MT6701 reported in status bits; position flagged invalid on field error or SSI CRC error.

### 7.5 External I2C port (J4 — JST SH 4-pin, **C160404**, SM04B-SRSS-TB)
- Qwiic/STEMMA QT pinout: 1 GND, 2 3V3, 3 SDA, 4 SCL. ✅ Matches the SparkFun Qwiic convention (black/red/blue/yellow).
- ✅ **TI TPS2553DBVR (U10)** supplies 3.3 V to J4. R23 = **200 kΩ ±1%** sets a calculated minimum / typical / maximum current limit of **114.7 / 135.3 / 159.4 mA** including resistor tolerance (Tomachie 4.13.1, design notes §2.8). A 100 mA peripheral plus R32 and both enabled pull-ups with SDA and SCL low draws about 102.9 mA, leaving 11.8 mA to the calculated minimum.
- The MCU enables U10 and monitors its fault output. U10 lacks an output discharge circuit, so R32 (2.2 kΩ, 1.5 mA at 3.3 V) discharges the port. Hold QWIIC_EN low for at least 300 ms to reset the sensor.
- **Pull-up select switch SW2:** 2-position SMD DIP switch, one position per line, each in series with a **4.7 kΩ** pull-up to the **switched port rail** (SDA, SCL), so the pull-ups cannot back-feed a sensor while the port is off. ON = on-board pull-ups enabled (for bare sensors without pull-ups), OFF = rely on the external board's pull-ups (most Adafruit STEMMA QT boards carry 10 kΩ). Silkscreen "I2C PU ON/OFF". ✅ KINGTEK DSIC02LSGET.
- ESD/TVS array on SDA/SCL/3V3: ✅ ST USBLC6-2SC6, with its rail pin on the switched port rail.
- Intended for short cables (inside enclosure / < 0.5 m).

### 7.6 Indicators / config
- CiA 303-3 RUN (green) + ERR (red) LEDs; power LEDs on F and L domains.
- D2, D4, D8, D9 and D10 use the IPC-7351B polarity convention. Symbol pin 1 and footprint pad 1 are the cathode (−). Pin 2 and pad 2 are the anode (+). The silkscreen cathode mark identifies pad 1.
- 4-position DIP (SW1) for node ID offset (e.g. base 0x10: Az = 0x10, El = 0x11). LSS can supersede later. Node IDs must not collide with the servo drives (drive node ID set by its own DIP + P10.06).

### 7.7 On-board temperature and humidity sensor ✅ (R11, added 2026-12-03)
- ✅ **Sensirion SHT40-AD1B-R3** (C2848306): ±0.2 °C and ±1.8 %RH typical, DFN-4 1.5 × 1.5 mm, I²C address 0x44, on **I2C3** (PA8 SCL, PB5 SDA).
- A bus of its own: I2C1 sits at 0 V while the Qwiic port is off, and Qwiic breakouts may also use 0x44.
- 4.7 kΩ pull-ups to 3V3_ISO, 100 nF at VDD, test pads on SCL and SDA.
- The centre die pad is not connected; the footprint has no pad under it at all, and no copper under the sensor other than the four pin pads, as the datasheet (v7.3 §5.3) requires: copper there heat-sinks the sensor.
- Heater: firmware only, any setting only while the Qwiic port is off (§5.4); ≤ 5 % duty (the datasheet allows 10 %); below 65 °C ambient. Heater-on current up to 100 / 55 / 10 mA for the 200 / 110 / 20 mW settings.
- Layout: at a board edge, away from the MCU, LDO, SN6505B and transformer; mask the sensor opening during conformal coating. The enclosure needs a vent or membrane next to it (§11).

## 8. CAN interface

### 8.1 Connectors J1 (IN), J2 (OUT) — shielded RJ45, CiA 303-1 pinout
| Pin | Signal |
|---|---|
| 1 | CAN_H |
| 2 | CAN_L |
| 3 | CAN_GND |
| 4 | reserved (NC) |
| 5 | reserved (NC) |
| 6 | (CAN_SHLD) |
| 7 | CAN_GND |
| 8 | CAN_V+ (24 V) |

- Pins 1, 2, 3, 6, 7, 8 bussed J1 ↔ J2 (pass-through).
- Jack shells → chassis/shield net; shield to CAN_GND through 1 MΩ ∥ 4.7 nF (DNP-able 0 Ω option).
- Compatibility note: the DSY-C drive's CN1/CN2 use pins 1 (CAN_H), 2 (CAN_L), 3 (GND) and list pins 4–8 as unused, so the same cable pinout works if a drive sits on this chain — CAN_V+ on pin 8 lands on an unused pin. 🔍 Verify with a meter on the actual drive before connecting.

### 8.2 Transceiver
- ✅ **TI ISO1042DWR** (DW SOIC-16, reinforced grade; D5). Side 1 = 3.3 V_ISO, side 2 = 5 V_F. Alternative: Chipanalog CA-IS3050-class.
- Bus protection: a dual CAN TVS at each RJ45 (D17 at J1 and D5 at J2), rated for a 24 V system: ✅ PESD2CANFD27V (27 V standoff; NUP2105L is only 24 V). Optional common-mode choke footprint (TDK ACT45B, DNP) with 0 Ω bypass.
- **Termination:** split 2 × 60.4 Ω + 4.7 nF to CAN_GND, enabled by a 2-pos DIP/jumper (on for the last node in the chain).
- Bit rate: 500 kbit/s default; must match the servo drives on the same bus.

## 9. Limit switches — series loop powered by a Mean Well DDR-60L-24 ✅

### 9.1 Concept
Each NC limit switch is part of **one series current loop** powered by a separate isolated 24 V supply at the drive end. The same current passes through the switch, an opto LED on this board, and the DSY-C drive's own opto input, so the drive and the STM32 always see the same switch state:

> DDR-60L-24 +V → (fuse) → J5.1 → board PTC → J3 → **NC switch** → J3 → board opto LED → J5.2/J5.3 → drive DI1/DI2 (internal 4.7 kΩ + bidirectional opto) → drive INCOM → DDR-60L-24 −V

- Loop current ≈ (24 V − ~1.2 V board LED − ~1.2 V drive LED) / 4.7 kΩ ≈ **4.6 mA**, set by the drive's internal resistor. No current-limit resistor on this board.
- **Fail-safe:** switch closed (normal) → current flows → board opto ON and drive DI conducting = "OK". Limit hit, broken wire, unplugged cable or loss of the DDR-60L-24 → no current → both see "LIMIT".
- **Independent of the encoder board:** the drive's hardware overtravel works whether or not this board is powered or on the CAN bus. The board only *observes* the loop.
- The loop is referenced only to the DDR-60L-24 output. It has **no connection to CAN_GND, +24V_F or GND_ISO** on this board.

### 9.2 External supply — Mean Well DDR-60L-24 (at the drive / control cabinet)
- DIN-rail isolated DC-DC: **18–75 VDC in**, **24 V / 0–2.5 A out** (no minimum load), output adjustable 21.6–28 V, OVP 28.8–34 V, **4 kVDC reinforced I/O isolation**, –40 to +85 °C, 52.5 mm wide (3SU). Input reverse-polarity, short-circuit, overload and UVP protected.
- Set output trim to **24.0 V** (INCOM is a 24 V input).
- Load is ~10 mA for one axis (two loops), ~20 mA if one supply serves both axes. One DDR-60L-24 can serve both axes' limit loops, and has ample headroom for other 24 V I/O.
- Fuse each axis feed at the supply: **0.5 A** fast fuse (DIN fuse terminal) on +V to each J5 cable, so a cable short can't put 2.5 A into the wiring.
- −V goes **only** to the drive's INCOM terminal(s). Do not tie it to CAN_GND. Tying −V to PE at the cabinet is optional (site practice) — not required.
- Input: from the system DC bus (18–75 V covers 24 V and 48 V buses).

### 9.3 Board circuit (Domain LS)
Per switch (×2):
- Opto LED (LS→MCU opto, §9.4) with **anti-parallel diode** (1N4148W-class) for reverse polarity/miswiring.
- **10–100 nF** across the LED for EMI filtering, plus **bidirectional TVS** (low-voltage, e.g. 5–6 V standoff, or a second diode string) across LED+diode to clamp differential transients from the cable.
- Optional series 100 Ω (DNP-able 0 Ω) for additional filtering; adds only ~0.5 V drop.

Shared:
- **PTC F_LS** (~50 mA hold, ≥ 30 V rated; ✅ Eaton PTS120660V005, 60 V, which covers the DDR-60L-24's 34 V OVP) on +24V_LS between J5.1 and J3 so a short in the switch wiring is limited locally as well as by the cabinet fuse.
- **No part from +24V_LS to a loop return** (POT_RTN or NOT_RTN).
  - A part there that failed short would keep the drive's DI on with the switch open, defeating the hardware overtravel. The ≈ 5 mA loop current would not clear any fuse.
  - With the switch closed, differential cable surges go through the per-switch TVS above, through F_LS. With the switch open, they appear across the open contacts.
  - If the drive input needs a clamp, fit it at the drive end across DI and INCOM. A short there turns the input off, which fails safe.
  - Rev 1.0 had a bidirectional TVS here (+24V_LS ↔ each return, ≥ 30 V standoff); rev 1.1 removes it.
- Common-mode transients across the loop are taken by the opto's isolation barrier; Domain LS must keep ≥ 4 mm creepage from both F and L (§10).

### 9.4 To MCU (crosses LS → L)
- Opto: ✅ **Everlight EL817S1(C)(TU)-F**, C-rank (CTR 200–400 %), 5 kVrms. The requirement was CTR ≥ 100 % at IF ≈ 5 mA and ≥ 3.75 kVrms; no JLC Basic opto exists.
- ✅ **Emitter follower** (D7): collector to 3.3 V_ISO, emitter drives LS1_OK/LS2_OK, with a 10 kΩ pull-down + 100 nF to GND_ISO. GPIO + EXTI, no internal pull.
  - **High = OK** (loop current flowing). Low = limit, open loop or no loop power, so the input stays fail-safe.
  - The output sources ≈ 0.31 mA into 10 kΩ, against ≥ 9 mA collector capability at 4.6 mA LED current.
- Firmware debounce ~5–10 ms.
- **Loop-power fault detection:** both limits "active" simultaneously is physically impossible (opposite ends of travel) → report as `LS_LOOP_POWER_FAULT` (DDR-60L-24 off, J5 cable unplugged or both wires broken) instead of two limit events.

### 9.5 Connectors
**J5 — to DSY-C servo drive (3-pin JST XH):**
| J5 pin | Net | Connects to at the drive end | Drive DIDO pin |
|---|---|---|---|
| 1 | +24V_LS (in) | DDR-60L-24 +V via 0.5 A fuse | — |
| 2 | POT_RTN | DI1, assigned FunIN.13 **P-OT** | 3 |
| 3 | NOT_RTN | DI2, assigned FunIN.14 **N-OT** | 4 |
| — | — | DDR-60L-24 −V → **INCOM** | 6 |

**J3 — to limit switches (4-pin):**
| J3 pin | Net | Switch |
|---|---|---|
| 1 | +24V_LS_FUSED (after PTC) | LS1 (forward) common |
| 2 | LS1_RTN → board opto LED → POT_RTN | LS1 NC contact |
| 3 | +24V_LS_FUSED (after PTC) | LS2 (reverse) common |
| 4 | LS2_RTN → board opto LED → NOT_RTN | LS2 NC contact |

- Use a 3-conductor shielded J5 cable (or 2-pair STP), ≤ 2 m. Route it away from motor phase cables or cross them at 90°. Terminate the shield at the **cabinet/drive end (PE) only**. Insulate the drain wire at the encoder end.
- J5 uses the right-angle, 2.50 mm pitch JST XH header **S3B-XH-A(LF)(SN)** (C157928) and mates with an **XHP-3** housing. J3 uses the 4-pin, side-entry 2.0 mm pitch JST PH **S4B-PH-K-S(LF)(SN)** (C157926). Both connect to field wiring through enclosure bulkheads.

### 9.6 DSY-C drive configuration (from DSY-C Series Low Voltage Servo Drive User Manual V1.0, §3.5, §5.2.6)
- DIDO port: DI1 (pin 3), DI2 (pin 4), DI3 (pin 5), INCOM (pin 6, "DI power supply input port, 24 V"); pins 9/10 are NC — the drive does not supply DI power.
- Each DI: bidirectional optocoupler input with internal 4.7 kΩ series resistor. NPN and PNP wiring both supported but not mixed on one drive. **This design uses PNP/sourcing wiring: INCOM → 0 V, current enters at DIx.**
- Assign P-OT (FunIN.13) and N-OT (FunIN.14) to DI1/DI2 via P02.01/P02.02. DI3 remains spare (e.g. ALM-RST); if used, power it from the same DDR-60L-24.
- **P00.13 = 1** (zero-speed stop, position locked — factory default).
- **DI polarity P02.11/P02.12:** overtravel must be valid when the DI is **not conducting**. Expected setting **1 (high level effective)**, but the manual doesn't define high/low in terms of opto current. ❓ **Bench-verify:** with the switch closed the drive must not show overtravel; open the switch and confirm the warning and stop. Also confirm the drive reliably registers ≈ 4.6 mA as ON (manual gives no threshold; this is essentially the full current its own 4.7 kΩ allows at 24 V).
- Confirm LS1/LS2 → P-OT/N-OT mapping matches the motor's positive direction (0x607E polarity).

### 9.7 Safety layering
1. Drive hardware P-OT/N-OT via the series loop — independent of CAN and of this board's power.
2. Main board sees LS state over CANopen (TPDO) and stops the axis in software.
3. Drive soft position limits (0x607D), set from the encoder's absolute position.

## 10. PCB outline, floorplan and layout rules

### 10.1 Board outline ✅
- **70.0 × 70.0 mm**, four layers, 1.6 mm thick. Top corner radii are 2.0 mm and bottom corner radii are 1.5 mm. All populated parts are on the top. The four mounting screws sit in the corners, with the JST connectors along the right edge. The bottom strip holds both RJ45 jacks and the field power and CAN circuits.
- The PCB specifies JLC04161H-3313 for the nominal 1.6 mm build. The signal layers are separated from their adjacent planes by 0.0994 mm prepreg. [JLCPCB stackup table](https://jlcpcb.com/impedance)
- Coordinates are millimetres from the top-left of the outline, with +X right and +Y down.
- **U7 is locked on the top side at (37.25, 18.00) mm.** The 29 mm tip radius places the encoder gear 11 mm beyond the top edge in plan view. Allow enclosure pockets for the RJ45 noses and plugs.

### 10.2 Routed floorplan

| Region | Placement |
|---|---|
| Isolated logic (L) | Upper left and centre, with the rectifier and LDO on the logic side of T1. J4 faces the left edge. SW2 and the SHT40 (U12) sit along the top edge. |
| Limit loops (LS) | Upper right. J5 and J3 both mate from the right edge. U8 and U9 straddle the left boundary, both at 180° in KiCad, with the limit-loop pins facing right. The bottom of the limit-loop copper area is at Y = 27.84 mm and the logic pour starts at Y = 32.56 mm along the horizontal barrier. |
| Field (F) | Bottom. J1 and J2 face the bottom edge. The eFuse, buck and transformer driver sit to their right. U5, T1 and the optional C22 straddle the upper boundary. |
| Isolation | All-layer copper keepouts and a 4 mm inter-domain clearance rule. L2 carries separate field and logic ground planes. L3 carries separate logic 3.3 V and field 5 V pours. The limit-loop island uses outer-layer traces. |

### 10.3 Sensor keepout around U7 at (37.25, 18.00) mm
- **Ø15 mm keepout:** no components except U7 and its decoupling caps; no current-carrying traces (power, LED, CAN); ground pour on inner layers is allowed (copper is non-magnetic).
- **≥ 10 mm from the magnet axis:** no inductors, transformers, ferrite beads, or ferrous parts. This places transformer T1 and the buck inductor at the right / bottom-right of the board.
- The RJ45 shells are on the opposite end of the board. The XKB X12ADGWA3DY1027 uses a C2680 brass shell.
- Enclosure: no steel screws/inserts within ~15 mm of the magnet. Use **brass** (first choice), aluminium, or nylon near the axis; 316/A4 stainless is acceptable but can be slightly magnetic where cold-worked (threads, bends). Never 400-series stainless (410/416/420/430/440C) or 17-4 PH — strongly magnetic.
- Steel dish axis / structure: nearest steel is ≈ 76 mm (3 in) from the magnet (stated by Jon) — negligible effect (magnet field and distortion fall off steeply with distance). Anything steel added later should stay ≥ ~25 mm from the magnet.

### 10.4 Mounting
- Four Ø3.2 mm M3 non-plated holes have a 3.02 mm radial copper keepout from each hole centre on every layer. This accommodates a Ø5.5 mm screw head. The centres form a **64.0 × 64.0 mm square**, inset 3.0 mm from both adjacent edges. H1 and H2 are at (3.0, 3.0) and (67.0, 3.0). H3 and H4 are at (3.0, 67.0) and (67.0, 67.0). At H2, a Ø5.5 mm screw head has at least 1.55 mm of nominal clearance to the J5 header body in plan view. The H2 screw head clears the projected gear-tip circle by 1.57 mm at nominal shaft alignment.
- The two Ø2.0 mm non-plated locating holes are H5 at (41.5, 2.45) and H6 at (12.0, 23.1). Use these for the enclosure pins and the ≤ ±0.25 mm sensor-centering target.

### 10.5 Connector placement
- The CAN jacks J1 and J2 face the bottom wall. Their nominal mating faces are at Y = 69.55 mm, 0.45 mm inside the PCB edge. Their centre lines are X = 16.00 mm and X = 40.00 mm. The 24.00 mm pitch leaves a 7.45 mm gap between the two shell models. R15 sits midway between them at (28.00, 55.25) mm, with 2.92 mm nominal body clearance on each side.
- The Ø3.3 mm locating holes leave a nominal 4.09 mm web to the bottom edge. Size the enclosure openings for plug insertion and latch access at the recessed faces.
- J3 faces the right edge at (63.85, 22.85) mm. J5 also faces right. Pin 1 is at (60.60, 14.75) mm and pin 3 is toward the top edge. The right-angle XH header is 6.1 mm high. Its mating face is at X = 69.80 mm, 0.20 mm inside the PCB edge. Allow room beyond the right edge for the XHP-3 housing, wires and plug withdrawal. The header body overlaps the 56-tooth gear in plan view, so check axial clearance in the enclosure assembly. Route both harnesses to the weatherproof bulkhead connectors.
- J4 (Qwiic, C160404) faces the left wall. Its mating centreline is 15.25 mm below the PCB top edge. The two-position I²C pull-up switch SW2 is at (28.50, 3.20) mm.
- J6 is a top-entry STDC14 header centered at (4.70, 27.60) mm for the STLINK-V3MINIE ribbon cable. Pins 3/4/6/8/12 carry +3V3_ISO reference, SWDIO, SWCLK, SWO and NRST respectively. Pins 5/7/11 connect to GND_ISO. Pins 13/14 carry target USART2 RX/TX. TP23–TP26 provide separate SWD probe access.
- J7 is a top-entry 1×3, 2.54 mm, 3.3 V UART console header. Pin 1 is at (2.26, 8.40) mm. From left to right in the top view the pins are MCU RX (PA10), MCU TX (PA9) and GND_ISO. It uses USART1 independently of the ST-LINK virtual COM port.

### 10.6 General layout rules
- Route traces on `F.Cu` and `B.Cu`. L2 (`In1.Cu`) carries the separate `GND_ISO` and `GND_F` reference planes. L3 (`In2.Cu`) carries `+3V3_ISO` in the logic area and a local `+5V_F` pour from the buck output to U3 and U5 in the field area. Both pours stay within their domains. The logic pour clears U7’s Ø15 mm magnet keepout.
- **Isolation gap ≥ 4 mm** (functional isolation). Keep gaps straight and continuous; silkscreen the barriers.
- Optional 1–2.2 nF / 2 kV stitching capacitor footprint across F↔L (DNP by default). No stitching cap to Domain LS.
- Conformal coat (outdoor), exclude connectors, switches, sensor face and the SHT40 opening (§7.7).

### 10.7 Size-reduction options (not baseline)
If a smaller board is ever needed (~45 × 45 mm): STM32G431KBU6 (UFQFPN32), passives on the bottom side, TI UCC12050 single-chip isolated supply (limit Qwiic port to ~50 mA), half-pitch DIPs.

## 11. Enclosure (3D-printed, ASA on Bambu H2S)

- The **56-tooth module-1 encoder gear** runs on a short shaft supported by two bearings. The shaft-end magnet faces U7 on the component side.
- **Bearings (2 per assembly, 688 size, Ø8 bore × Ø16 OD):** 🟡 source/type open — does not affect the schematic.
  - Preferred: **full-ceramic ZrO₂ 688** (non-magnetic). Sources: VXB/smallbearings.com 8 × 16 × 5 mm (~$30 ea., singles); 123bearing 688-CERA-W4 8 × 16 × 4 mm (~$28 ea.); Lily Bearing 8 × 16 × 4 mm (~$8.40 ea., $200 minimum order — sensible for volume builds). Order full-ceramic (ceramic rings *and* balls), not hybrid; magnet-test on arrival. Light slip/transition fit, no hammered press fit.
  - Low-cost non-magnetic: igus xiros BB-688-B180-30-GL (polymer rings, glass balls, 8 × 16 × 5 mm, ~$10 ea.; 0.05–0.15 mm radial clearance → use spring preload).
  - Fallback in hand: steel 688-2RS (8 × 16 × 5 mm, magnetic) with the bearing nearest the magnet ≥ 20 mm from it.
  - **Design the housing pockets 5 mm deep**; a 4 mm bearing gets a 1 mm spacer. Shaft Ø8 mm brass or aluminium in all cases.
  - Axial stack from the gear end: 56T gear → bearing 1 → bearing 2 (≈ 10–15 mm apart) → non-magnetic shaft/holder (≥ 20 mm if steel bearings) → magnet → air gap → MT6701.
- Use a printed ASA or off-the-shelf 56-tooth, module-1, 20° spur gear. Size the hub for the encoder shaft.
- **Shaft/magnet holder must be non-magnetic:** brass or aluminium preferred, or a printed holder. 304 stainless is risky (becomes noticeably magnetic when cold-worked); 316 is better but check with a magnet. Test any part near the magnet with a strong magnet: no pull = OK, slight pull = cold-worked austenitic (keep ≥ 10 mm away), strong pull = reject.
- Sensor-to-magnet air gap set by a locating step, adjustable by shims.
- Mesh with the 84-tooth dish gear at **70.0 mm nominal shaft spacing**. Allow adjustment for backlash and printed-gear tolerances.
- With the dish shaft directly above U7 in plan view, its centre is at **(37.25, −52.00) mm** and its nearest tooth tip is 9 mm beyond the PCB top edge. Budget that space for the enclosure wall, setback and running clearance. Check shaft height, gear face overlap, and clearance above SW2 and around the left-exiting J4 plug and cable in enclosure CAD. The shaft passes through a lip seal into the electronics compartment.
- Weather: gasketed lid, IP67 RJ45 bulkhead couplers or cable glands, vent membrane, desiccant; UV-stable ASA.
- PCB located by the two Ø2.0 mm locating holes (§10.4) on printed/pressed pins; keeps the sensor centred on the shaft to ≤ ±0.25 mm. Mount with 4 × M3 (brass preferred; A4/316 stainless acceptable).

## 12. Firmware / CANopen outline

- Stack: CANopenNode + CANopenNodeSTM32 (FDCAN in classic mode).
- Device profile: **CiA 406 (encoder)** objects where practical (e.g. 0x6004 Position value); limit/status bits in manufacturer area (0x2xxx).
- TPDO1 (event + inhibit, or SYNC): position (int32), status bits [LS1_OK, LS2_OK, LS_LOOP_POWER_FAULT, magnet field OK, position valid, SSI CRC error].
- TPDO2: raw sensor angle, field-strength status, board temperature and relative humidity (SHT40, §7.7).
- Heartbeat producer (0x1017), EMCY on limit/fault transitions.
- SDO-writable: zero offset, calibration table, direction, TPDO rate. Stored to internal flash on command.

## 13. BOM — key parts (🔍 items resolved at capture, 2026-12-02; reasons in design_notes §1, full BOM in `bom_draft.csv` and `../kicad/bom/`)

| Ref | Function | Part | LCSC | Status |
|---|---|---|---|---|
| U1 | eFuse | TI TPS26600PWPR | C544399 | ✅ |
| U2 | 24→5 V buck, ≥ 500 mA | TI LMR51606XDBVR (4–65 V, 0.6 A) | C21260865 | ✅ |
| U3 | Isolated supply driver | TI SN6505BDBVR (SOT-23-6) | C74518 | ✅ |
| T1 | Isolation transformer, 1:1.1, 5 V → 5 V | Maxinmicro MXPP6-3K6110; second source Linekey LT31-111 (C7471251) on the same footprint | C19943838 | ✅ (D4) |
| D_ISO1/2 | Rectifier | CJ B5819W SL (40 V, 1 A Schottky) | C8598 | ✅ |
| U4 | 3.3 V LDO, ≥ 300 mA | TI TLV76733DRVR (1 A, WSON-6) | C2848334 | ✅ |
| U5 | Isolated CAN transceiver | TI ISO1042DWR (reinforced) | C1848126 | ✅ (D5) |
| U6 | MCU | ST STM32G431CBT6 | C529355 | ✅ |
| U7 | Angle sensor | NOVOSENSE MT6701CT-ACD-R | C3202694 | ✅ (D1) |
| U8, U9 | Optos LS→MCU | Everlight EL817S1(C)(TU)-F (C-rank) | C2912100 | ✅ |
| U10 | Qwiic 3V3 current-limited load switch | TI TPS2553DBVR, ILIM ≈ 114.7–159.4 mA (R23 200 kΩ ±1%) | C55266 | ✅ |
| U12 | Temperature / humidity sensor (I2C3) | Sensirion SHT40-AD1B-R3 | C2848306 | ✅ (R11) |
| Y1 | HSE crystal | YXC X32258MOB4SI (8 MHz, CL 12 pF) | C2682775 | ✅ |
| D_LS1, D_LS2 | Anti-parallel diodes across opto LEDs | 1N4148W | C81598 | ✅ |
| SW1 | Node ID | KINGTEK DSIC04LSGET (4-pos, 2.54 mm) | C54950 | ✅ |
| SW2 | I2C pull-up enable | KINGTEK DSIC02LSGET (2-pos) | C54949 | ✅ |
| SW3 | CAN termination | KINGTEK DSIC02LSGET (2-pos) | C54949 | ✅ |
| J1, J2 | Shielded right-angle RJ45 | XKB X12ADGWA3DY1027 (brass shell, −40 to +85 °C) | C2916453 | ✅ (D6); face 0.45 mm inboard (§10.5) |
| J3 | Limit switches (+24V_LS_FUSED, LS1_RTN, +24V_LS_FUSED, LS2_RTN) | JST S4B-PH-K-S(LF)(SN) | C157926 | ✅ |
| J4 | Qwiic I2C port | JST SM04B-SRSS-TB | C160404 | ✅ |
| J5 | To servo drive (+24V_LS in, POT_RTN, NOT_RTN) | JST S3B-XH-A(LF)(SN) | C157928 | ✅ |
| F_LS | +24V_LS PTC | Eaton PTS120660V005 (50 mA hold, 60 V) | C4153695 | ✅ |
| J6 | SWD and VCP | Samtec FTSH-107-01-L-DV-K, STDC14 | C5307809 | ✅ |
| J7 | Serial console | BOOMELE 2.54-1*3PPin, vertical through-hole | C49257 | ✅ |

**Off-board (control cabinet, per system):**
| Item | Part | Notes |
|---|---|---|
| Limit-loop / INCOM supply | **Mean Well DDR-60L-24** (18–75 V in, 24 V 2.5 A, 4 kVDC isolation, DIN rail) | One unit can serve both axes |
| Fuse per axis feed | 0.5 A fast, DIN fuse terminal | On DDR-60L-24 +V to each J5 cable |

## 14. Open questions (none block schematic capture)

1. Confirm azimuth travel including overtravel and select gearing for its full range. The 84:56 pair gives a unique single-turn reading over a span below 240°.
2. Is the main board's CAN_V+ already current-limited/eFused? (system protection)
3. Is the servo drive on the same CAN chain as the encoder boards, or on a separate main-board port? (bit rate / node ID planning)
4. One DDR-60L-24 for both axes, or one per axis? What feeds its input (24 V or 48 V bus)? (cabinet wiring)
5. Bearing type/source (§11) and enclosure details (enclosure phase).
6. DSY-C drive DI polarity P02.11/P02.12 — bench-verify (§9.6).

## 15. Schematic capture brief (for Claude Code)

**Status:** done. Captured 2026-12-02, with review changes and the SHT40 addition on 2026-12-03; see design_notes §6. The brief below is kept for later revisions and has been updated where the design changed.

### 15.1 Scope of this phase
Create the **KiCad 10 schematic only** (no PCB layout yet) for the CAN encoder board described in §§1–13. Layout follows later using §10. Treat every ✅ item as fixed; do not change a ✅ decision without asking Jon. 🔍 items are yours to resolve (pick the exact part, check JLC/LCSC stock, record the part number). Stop and ask if a ✅ requirement can't be met, a key part is out of stock with no equivalent, or the spec contradicts itself.

### 15.2 Hard rules
- **No Mornsun parts** anywhere (OFAC SDN, §5.3).
- **Three isolated ground domains** that must never be joined by any net: **GND_F** (= CAN_GND), **GND_ISO**, and the LS loop (no ground; floating). Only these parts may connect two domains: ISO1042 (F↔ISO), SN6505B transformer (F→ISO), LS→MCU optos (LS→ISO), and the optional DNP stitching cap (F↔ISO only).
- Limit loop (§9): no connection to +24V_F, GND_F or GND_ISO. No current-limit resistor in the loop (the drive's 4.7 kΩ sets the current). No part may connect +24V_LS to a loop return (§9.3).
- The 24 V pass-through (RJ45 pins 3, 6, 7, 8 and CAN_H/L) runs J1 ↔ J2 directly, not through the eFuse.

### 15.3 Sheet structure (hierarchical)
| Sheet | Contents |
|---|---|
| 1 Top | Hierarchical blocks, board notes, revision, mounting/locating holes, fiducials |
| 2 Bus_Power (F) | J1/J2 RJ45s, shield/chassis RC, input TVS, TPS26600 eFuse, 24→5 V buck, PWR_F LED |
| 3 CAN (F/ISO) | ISO1042, CAN TVS, optional CM-choke footprint (0 Ω bypass), split termination + SW3 |
| 4 Iso_Power (F/ISO) | SN6505B, transformer, rectifier, bulk caps, 3.3 V LDO, PWR_ISO LED, DNP stitching cap |
| 5 MCU (ISO) | STM32G431CBT6, decoupling, 8 MHz HSE, NRST, BOOT0 pad, STDC14 (J6), USART1 console (J7), UART pads, RUN/ERR LEDs, SW1 node-ID DIP, SHT40 on I2C3 |
| 6 Encoder (ISO) | MT6701 in SSI mode, decoupling, mode strapping, test pads for unused outputs |
| 7 I2C_Port (ISO) | J4 (C160404, Qwiic pinout), current-limited load switch, SW2 pull-up DIP + 4.7 kΩ, ESD array |
| 8 Limit_Loop (LS/ISO) | J5, J3, PTC F_LS, 2 × opto with anti-parallel diode, RC and TVS across the LED, emitter-follower pull-downs/filters on the ISO side |

### 15.4 Net naming
- Power: `+24V_F`, `+5V_F`, `GND_F`, `+5V_ISO`, `+3V3_ISO`, `+3V3_QWIIC` (switched Qwiic rail), `GND_ISO`, `+24V_LS`, `+24V_LS_FUSED` (after PTC).
- CAN: `CAN_H`, `CAN_L`, `CAN_V+` (pin 8, before eFuse), `CAN_GND` = `GND_F` (use one name: GND_F, with a net label note).
- LS loop: `LS1_RTN`, `LS2_RTN`, `POT_RTN`, `NOT_RTN`.
- MCU signals: `LS1_OK`, `LS2_OK`, `SSI_CLK`, `SSI_DO`, `SSI_CSN`, `I2C_EXT_SDA`, `I2C_EXT_SCL`, `I2C_ENV_SDA`, `I2C_ENV_SCL`, `QWIIC_EN`, `QWIIC_FLT`, `CAN_TX`, `CAN_RX`, `LED_RUN`, `LED_ERR`, `NODE_ID0..3`.
- Shields: `SHIELD` (RJ45 shells) — RC to GND_F per §8.1. The J5 cable shield terminates at cabinet PE only (§9.5).
- Use distinct ground/power symbols per domain so ERC catches accidental joins.

### 15.5 Parts and fields
- Every placed part gets fields: **MPN**, **Manufacturer**, **LCSC Part** (LCSC number; the main board's field name), **Status** (Basic/Extended/Consigned).
- Passives: 0603 default (0402 only where space needs it later), JLC **Basic** parts wherever possible; X7R/X5R ceramics with voltage rating ≥ 2 × working voltage on 24 V nets.
- ICs/connectors: JLC Extended is fine; check stock ≥ 50 pcs. If a part is only available consigned, flag it.
- Mark DNP parts with the DNP attribute (stitching cap, CM-choke, 0 Ω shield options).

### 15.6 Values to calculate and document
Put each calculation in a text note on the relevant sheet (or a `design_notes.md` in the project):
- TPS26600: R6 = 56 kΩ, breaker threshold 184 mA typical, UVLO ≈ 20 V rising / 18.5 V falling, OVP ≈ 28 V, circuit-breaker + auto-retry mode, dVdT for soft start into the buck input caps.
- Buck: output 5.0 V, ≥ 500 mA, inductor and FB divider per datasheet; switching inductor shielded.
- SN6505B: transformer per datasheet table for 5 V → 5 V, Schottky rectifiers, output cap; confirm LDO input stays within its rating at no load.
- Check 3.3 V LDO dropout and temperature at the 181 mA budget load and at 237.4 mA sustained just below the highest U10 limit. Design for **60 °C maximum local ambient** at the board in the shared motor enclosure (design notes §2.4).
- SHT40 heater current against the eFuse limit and the LDO (design_notes §2.10).
- CAN split termination 2 × 60.4 Ω + 4.7 nF; TVS rated for a 24 V system.
- LEDs ≈ 2 mA each; opto emitter-follower pull-downs 10 kΩ + 100 nF (D7); LS loop LED RC values.
- HSE load capacitors for the chosen crystal.
- Verify the Qwiic current limit (calculated 114.7–159.4 mA) and test 100 mA continuous operation, startup and hot-plug at 21.6 V input and 60 °C local ambient (§7.5).
- MT6701 SSI mode strapping per datasheet.

### 15.7 MCU pin assignment
Propose a pin map covering §7.2 from the STM32G431CBT6 datasheet alternate-function table (FDCAN1 on bootloader-supported pins per AN2606; SPI1 for SSI; one I2C for the Qwiic port; EXTI-capable pins for LS1_OK/LS2_OK). Present it as a table for Jon to confirm in CubeMX **before** finalizing the MCU sheet.

### 15.8 Deliverables
1. KiCad 10 project with the hierarchical schematic, ERC clean (or each waiver explained).
2. Schematic PDF.
3. BOM CSV in JLC format (Comment, Designator, Footprint, LCSC) plus a full BOM with MPN/Manufacturer.
4. `design_notes.md`: calculations (§15.6), pin map (§15.7), every 🔍 resolution with the chosen part and why, and any open issues.
5. Footprints assigned for every symbol (needed for the later layout phase); place the RJ45 mating faces at the bottom as dimensioned in §10.5.


## 16. Revision history

| Rev | Date | Notes |
|---|---|---|
| 1.4 | 2026-12-03 | Third cross-review (design_notes §6.12): SHT40 heater at any setting only with the Qwiic port off, since its maximum current is 100 mA and the double-fault case is already at the eFuse trip at 20 V (§5.4, §7.7); SHT40 datasheet v7.3: no copper pad under the sensor (§7.7); schematic title blocks and root note carry the spec revision |
| 1.3 | 2026-12-03 | Second cross-review (design_notes §6.11): SPI1 full-duplex so each MT6701 read is exactly 24 clocks, MOSI on PA7 unwired (§6, §7.2); SHT40 heater at 110/200 mW only with the Qwiic port off, since the eFuse margin shrinks at low input voltage (§5.4, §7.7); +5V_ISO row ≈ 225 mA (§5.2); Qwiic bleed resistor 2.2 kΩ so the port keeps ≥ 100 mA at the tolerance corner, hold ≥ 300 ms (§7.5); 3V3_ISO worst case 179 mA |
| 1.2 | 2026-12-03 | R11 added: SHT40 temperature and humidity sensor on I2C3 (PA8/PB5), with QWIIC_FLT moved from PB5 to PB13 (§7.2, §7.7, §12, §13); 3V3_ISO worst case 181 mA, and heater limits (§5.4) |
| 1.1 | 2026-12-03 | **Schematic captured; the spec now matches the design.** Cross-review changes: the loop TVS is removed and no part may bridge a limit switch (§9.3, §15.2); Qwiic pull-ups moved to the switched rail, with a discharge resistor and a ≈ 105–145 mA limit; 100 mA is now a port rating (§5.4, §7.5). Decisions D1–D7 (design_notes §0): MT6701CT-ACD-R (§6); user-flash CAN bootloader, as no G4 has an FDCAN ROM bootloader (§7.1); MXPP6-3K6110 transformer with LT31-111 as second source (§5.2); ISO1042DWR (§8.2); XKB RJ45 with brass shell (§10.3, §13); J5.4 unconnected, with the J5 shield grounded at the drive end (§9.5); opto emitter followers, high = OK (§9.4). 🔍 parts resolved (§5, §7, §8, §9, §13); pin map from CubeMX (§7.2); SSI mode 1 (§6); MT6701 14 mA (§5.4); RJ45 overhang 3.0 mm, the most this jack allows, accepted (§10.5); KiCad 10 |
| 1.0 | 2026-12-02 | **Ready for schematic.** Locked: MT6701, STM32G431CBT6, SN6505B + transformer isolated supply, JST-PH J3/J5, Qwiic current-limited load switch with GPIO enable, Tag-Connect SWD + UART pads, no pass-through eFuse, FLT not read in rev A. Bearing section condensed (5 mm pockets). Added §15 schematic capture brief for Claude Code. Open questions reduced to non-blocking items |
| 0.11 | 2026-12-01 | Bearing options listed (Lily $200 MOQ); pocket width set when bearing is bought |
| 0.10 | 2026-12-01 | 688-2RS chrome-steel bearings adopted with ≥ 20 mm magnet-to-bearing stack; non-magnetic 688 fallback |
| 0.9 | 2026-12-01 | Magnetic-material rules: brass/aluminium preferred near magnet, 316 caveats (cold work), no 400-series; bearings near magnet must be non-magnetic or ≥ 20 mm away; steel dish axis ≈ 76 mm noted |
| 0.8 | 2026-11-30 | eFuse ILIM 0.15 A, circuit-breaker + auto-retry mode; system CAN_V+ budget vs main board 0.5 A limit (3 encoder boards + weather node) |
| 0.7 | 2026-11-30 | Added §5.4 power budget (≈ 35 mA typ / ≈ 80 mA worst at 24 V); eFuse ILIM revised to 0.2–0.25 A |
| 0.6 | 2026-11-29 | Board outline 55 × 55 mm with MT6701 at exact board centre (27.5, 27.5); zone floorplan, sensor keepout rules, mounting/locating holes, connector placement (JST-PH J3/J5 proposed), size-reduction options |
| 0.5 | 2026-11-28 | Limit switches redesigned as series current loops powered by external **Mean Well DDR-60L-24**: loop passes through board opto (observe) and drive DI (act); drive INCOM → 0 V (PNP wiring). Removed U3b, drive-side optos, +24V_F limit feed and Domain M; added Domain LS, J3/J5 pinouts, loop-power-fault detection, cabinet fuse |
| 0.4 | 2026-11-28 | J5 option 3b adopted: board supplies the drive's DI power from isolated +24V_M (U3b RECOM RP/RB-2424S); J5 = +24V_M, POT, NOT, SHIELD; DNP 0 Ω fallback to non-isolated tap; Domain M added as third island |
| 0.3 | 2026-11-28 | Removed Mornsun B0505S-1WR3 (OFAC SDN); added §5.3 replacement candidates, incl. 24→24 V module for J5 option 3b |
| 0.2 | 2026-11-28 | 1:1 gearing (absolute single-turn, EERAM removed, 80 mm centre distance); regulated 24 V (UVLO/OVP set); J5 defined for DSY-C servo drive DI inputs (P-OT/N-OT, 4.7 kΩ opto inputs, external 24 V); I2C pull-up enable switch SW2 |
| 0.1 | 2026-11-28 | Initial architecture, domain split, part candidates, open questions |
