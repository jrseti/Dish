# CAN Encoder Board: design notes (§15.5–15.8)

**Spec:** `encoder-board-design-spec.md` rev 1.4 (2026-12-03), which matches the captured design including §6.9–§6.12. These notes were written against rev 1.0.
**Phase:** schematic captured 2026-12-02 (§15.8, see §6). Decisions D1–D7 accepted by Jon 2026-12-02. Cross-review changes 2026-12-03 (§6.9). SHT40 sensor added and QWIIC_FLT moved to PB13, 2026-12-03 (§6.10). Second and third cross-reviews 2026-12-03 (§6.11, §6.12).
**Stock data:** JLCPCB/LCSC, 2026-12-02 (daily snapshot 11:51 UTC; MT6701 STD checked live).
**Draft BOM:** `bom_draft.csv` (same folder). Its reference designators were kept unchanged at capture; TP8 was added, and TP9–TP26 on 2026-12-03 (§6.8). U12, R33/R34, C42 and TP27/TP28 followed the same day (§6.10). The released BOMs are in `../kicad/bom/` (§6.3).

---

## 0. Decisions (all accepted by Jon 2026-12-02)

| # | Topic | Problem | Proposal |
|---|---|---|---|
| D1 | **U7 MT6701** (✅ part): **accepted 2026-12-02** | MT6701CT-STD-R (C3003196) is gone from JLC stock: 5 pcs live, last listed 52 on 2026-11-30, below the 50-pc rule. No other STD listing has stock. | **MT6701CT-ACD-R, C3202694** (NOVOSENSE, 3,490 pcs, $1.93). Same SOP-8 die and pinout. The suffix only changes factory EEPROM defaults for ABZ mode (AB = 1024 PPR, Z = 4 LSB). With MODE tied to VDD the part is in I²C/SSI mode, so the SSI frame (14-bit angle + Mg[3:0] + CRC-6) is the same. Bench-check SSI on the first samples. |
| D2 | **§7.1 field update over CAN**: **accepted 2026-12-02** | **No STM32G4 has an FDCAN ROM bootloader** (AN2606 Rev 71, Table 3 / Table 116). G431 ROM bootloader interfaces: USART1 (PA9/PA10), USART2 (PA2/PA3), USART3 (PC10/PC11), I²C2 (PC4/PA8), I²C3 (PC8/PC9), SPI1 (PA4–PA7), SPI2 (PB12–PB15), USB DFU (PA11/PA12). FDCAN ROM bootloaders exist only on G0B1/G0C1, G5 and H5. | Keep the ✅ G431 and FDCAN1 on PA11/PA12. Do CAN firmware update with a **user-flash bootloader**: ST OpenBootloader built with its FDCAN interface, or CANopen program download (0x1F50) in a small resident loader. Reserve the first 16–24 KB of flash for it. ROM recovery stays available over **USART1 on the UART test pads** (BOOT0 pad high + reset). No hardware change; the §7.1 wording needs updating. |
| D3 | **J5 cable shield** | J5 carries the three limit-loop circuits on the isolated LS island. The original four-position header used one spare contact. | Ground the cable shield at the cabinet/drive end (PE) only. The three-position XH header has one contact per circuit. Insulate the drain wire at the encoder. |
| D4 | **T1 transformer**: **accepted 2026-12-02** | Würth 750315371 has 0 JLC stock. The first pick, Linekey LT51-111 (C20416481), has only 636 pcs and a single source. | **Maxinmicro MXPP6-3K6110, C19943838** (1,800 pcs, $0.84), with **Linekey LT31-111, C7471251** (1,184 pcs, $1.03) as a drop-in second source. The two datasheets match: 7.10 × 6.55 × 4.2 mm body, identical recommended land pattern (10.26 / 8.02 / 2.54 mm pitch, 0.9 mm pads), the same pin-out (1-2-3 primary with CT at 2, 6-5-4 secondary with CT at 5), 1:1.1, 11 V·µs min (need 7.6), 475 µH min. One footprint, ≈ 3,000 pcs across two vendors. Trade-off: hipot is 3 kVDC/1 s (MXPP6) or 2.5 kVAC/60 s (LT31) instead of LT51-111's 5 kVAC. Both are ample for the functional 4 mm barrier (§10.6), but the transformer, not the ISO1042, now sets the barrier rating. Other options: LT51-111 (636 pcs, 5 kVAC, 9 × 8.6 × 7.3 mm); VPSC VPT85BB-01A C2875071 (7,602 pcs, 11.4 V·µs, but only 1.5 kVDC and 1 W). |
| D5 | **U5 ISO1042 grade** (✅ part): **accepted 2026-12-02, ISO1042DWR** | The spec lists ISO1042**B**DWR (C2671499: 119 pcs, $6.02). The B suffix is the *basic*-isolation grade. | **ISO1042DWR (C1848126)** replaces ISO1042BDWR in the BOM: reinforced grade, 378 pcs, $3.66, same DW-16 pinout and footprint, already used on the main board. |
| D6 | **J1/J2 RJ45** (🔍): **accepted 2026-12-02** | The main board's Kinghelm KH-RJ45-58-8P8C has a **stainless-steel (SUS) shell**, is rated only **−25 °C**, and sits flush (no overhang). This fails §10.3 (prefer copper-alloy) and §10.5 (3–4 mm overhang). | **XKB X12ADGWA3DY1027, C2916453** (26,446 pcs, $0.66): shielded, no LED or magnetics, **C2680 brass shell**, Ni-plated, −40 to +85 °C, 15.8 mm deep. This needs a new MyParts footprint. **Corrected at capture:** the drawing has no step under the nose (the "3.10" is pin length below the seating plane). The Ø3.3 peg holes limit the edge overhang to ≈ 3.0 mm; see §6.5. |
| D7 | **LS1_OK / LS2_OK polarity**: **decided 2026-12-02, emitter follower** | §9.4's collector pull-up made the line **low when the switch is closed (OK)**, so the names read inverted. | **Jon chose the emitter follower:** collector to 3V3_ISO, emitter drives LS1_OK/LS2_OK, 10 kΩ pull-down + 100 nF to GND_ISO. **High = OK** (loop current flowing). Low = limit, open loop or no loop power. Still fail-safe. Same parts. §9.4's "collector pull-up" sentence needs updating in the spec. |

---

## 1. 🔍 part resolutions

Status column: **B** = JLC Basic, **P** = JLC Preferred Extended (no loading fee), **E** = Extended. No consigned parts are needed. Stock is in pcs on 2026-12-02. All ICs and connectors are ≥ 50 pcs.

| Ref | Function | Chosen part | LCSC | St. | Stock | Why |
|---|---|---|---|---|---|---|
| U1 | eFuse | TI TPS26600PWPR | C544399 | E | 4,479 | ✅ spec part, in stock |
| U2 | 24→5 V buck | TI **LMR51606XDBVR** (4–65 V, 0.6 A, 400 kHz, SOT-23-6) | C21260865 | E | 7,238 | 60 V-class as §5.2 prefers. Main-board precedent (it replaced LMR36006 there). LMR36506 is not stocked at JLC; TPS560430 is only 36 V |
| U3 | Push-pull driver | TI SN6505BDBVR | C74518 | E | 31,634 | ✅ |
| T1 | 1:1.1 isolation transformer | Maxinmicro MXPP6-3K6110 (2nd source on the same footprint: Linekey LT31-111, C7471251, 1,184 pcs) | C19943838 | E | 1,800 | See D4 |
| D_ISO1/2 | Rectifiers | CJ **B5819W SL** (40 V 1 A Schottky, SOD-123) | C8598 | B | 2.0 M | ≥ 1 A, low Vf (~0.32 V at 100 mA), Basic, and small enough for the 4 mm L strip beside T1. SS14 (C2480, Basic, in MyParts) is the SMA-size fallback |
| U4 | 3.3 V LDO | TI **TLV76733DRVR** (1 A, 16 V in, WSON-6 2 × 2) | C2848334 | E | 2,088 | Thermal: θJA 77.7 °C/W vs 166–250 °C/W for SOT-23-5 AP2112K/XC6220 (notes §2.4). Vin max 16 V covers 5V_ISO at no load |
| U5 | Isolated CAN | TI ISO1042DWR (reinforced) | C1848126 | E | 378 | See D5. Replaces the spec's ISO1042BDWR (C2671499, 119 pcs) |
| U6 | MCU | ST STM32G431CBT6 | C529355 | E | 5,749 | ✅ |
| U7 | Angle sensor | NOVOSENSE MT6701CT-ACD-R | C3202694 | E | 3,490 | See D1 |
| U8, U9 | LS optos | Everlight **EL817S1(C)(TU)-F** (C-rank, CTR 200–400 %, 5 kVrms) | C2912100 | E | 304,775 | C-rank as §9.4 asks; no Basic opto exists. LTV-817S-TA1 (C125121, in MyParts, 6,922 pcs, unranked 50–600 %) is the library fallback, pin-compatible |
| U10 | Qwiic load switch | TI **TPS2553DBVR** (adjustable ILIM, active-high EN, FAULT) | C55266 | E | 34,277 | §7.5 |
| U11 | I²C/3V3 ESD | ST USBLC6-2SC6 | C7519 | E | 12,790 | 2 lines + rail clamp. Cheaper UMW clone C2687116 if wanted |
| Y1 | 8 MHz HSE | YXC **X32258MOB4SI** (3225, CL 12 pF, ±10 ppm, ESR ≤ 180 Ω, −40/+85 °C) | C2682775 | E | 332,914 | 12 pF CL keeps gm_crit low (notes §2.7) |
| D_LS1/2 | Anti-parallel diodes | 1N4148W (SOD-123) | C81598 | B | 3.9 M | |
| D (LED TVS) ×2 | Bidirectional TVS across LED + diode | SMF5.0CA (5 V, 200 W, SOD-123FL) | C19077498 | P | 1.3 M | §9.3. Note: LED + anti-parallel diode already clamp to about ±1.3 V, so this TVS conducts only at high surge current; it is close to redundant. Jon could make it DNP. **Withdrawn 2026-12-03:** since D11/D12 were removed, these are the only on-board differential clamp; keep them fitted (notes §6.9) |
| ~~D (loop TVS) ×2~~ | +24V_LS ↔ POT_RTN / NOT_RTN | ~~SMAJ30CA~~ | ~~C19077548~~ | | | **Removed 2026-12-03 (notes §6.9):** if one shorted, the drive input would stay on with the limit switch open |
| F1 (F_LS) | LS PTC | Eaton **PTS120660V005** (50 mA hold, 150 mA trip, **60 V**, 1206) | C4153695 | E | 18,867 | 60 V covers the DDR-60L-24 OVP (34 V), which the 30 V MF-USMF005-2 would not. R ≤ 50 Ω drops < 0.5 V at 9.2 mA |
| D_IN | Input TVS | Littelfuse **SMBJ28CA** (bidirectional) | C151259 | E | 9,745 | §5.1 says SMBJ28A/30A class. **Bidirectional** because a unidirectional TVS conducts on reversed input and defeats the TPS26600 reverse-polarity block (main-board finding). VBR ≥ 31.1 V clears OVP; clamp 45.4 V < 62 V abs max. MyParts part |
| D_CAN | CAN bus TVS | PESD2CANFD27V-TR-(TP) (TECH PUBLIC, SOT-23) | C54561881 | E | 4,222 | 27 V standoff suits a 24 V system (NUP2105L is only 24 V). Main-board part, in MyParts. Nexperia original C552488 (SC-70, 3,060) is the alternative |
| L_CM | CM choke (DNP) | TDK ACT45B-510-2P-TL003 | C76584 | E | 14,414 | §8.2. DNP, with 0 Ω bypasses fitted |
| SW1 | Node ID, 4-pos | KINGTEK DSIC04LSGET (2.54 mm SMD, −40/+85 °C) | C54950 | E | 4,040 | Full pitch per §10.7 baseline. −40 °C rated (the SHOU HAN 2.54 mm parts are −30 °C) |
| SW2, SW3 | I²C PU / CAN term, 2-pos | KINGTEK DSIC02LSGET | C54949 | E | 9,895 | Same family |
| J1, J2 | RJ45 | XKB X12ADGWA3DY1027 | C2916453 | E | 26,446 | See D6 |
| J3 | JST-PH 4-pin side-entry (THT) | JST S4B-PH-K-S(LF)(SN) | C157926 | E | 36,366 | ✅ type. JST rates PH at −25 °C (see notes §5) |
| J5 | JST XH 3-pin right-angle (THT) | JST S3B-XH-A(LF)(SN) | C157928 | E | — | 2.50 mm pitch, mates with XHP-3 |
| J4 | Qwiic | JST SM04B-SRSS-TB(LF)(SN) | C160404 | E | 33,282 | ✅ |
| L1 | Buck inductor | SXN SMNR6045-330MT (33 µH shielded, Isat 1.65 A, 178 mΩ) | C135306 | E | 5,787 | Datasheet table. Isat > LMR51606 HS limit max of 1.4 A. Main-board part |
| LEDs | RUN / PWR_F / PWR_ISO (green) | Everlight 19-213/G6W-FN1P1B/5T (570 nm, Vf 1.75–2.35 V) | C2986019 | E | 7,289 | No Basic green 0603 exists. A 525 nm InGaN green (Vf ≈ 3 V) leaves too little headroom on 3.3 V |
| LEDs | ERR / FLT (red) | KENTO KT-0603R | C2286 | B | 8.0 M | |
| C_STITCH | F↔ISO stitching cap (DNP) | KNSCHA AJTF222M2GF0200A082E (2.2 nF Y1, 10 mm pitch) | C2836435 | E | 57,162 | §10.6. The 10 mm lead pitch spans the 4 mm gap. An SMD 1206/1812 2 kV cap cannot reach 4 mm creepage. Main-board part |
| J6 | SWD and VCP | Samtec FTSH-107-01-L-DV-K | C5307809 | E | — | STDC14, top-side SMT |
| J7 | USART1 console | BOOMELE 2.54-1*3PPin | C49257 | E | — | Top-entry 1×3 through-hole header |

**BOM totals** (`bom_draft.csv`):
- 109 placed parts, 55 unique LCSC codes: 26 Basic, 2 Preferred Extended, 27 Extended. Each Extended code carries a JLC loading fee.
- DNP: R2 (shield 0 Ω), L2 (CM choke), C22 (stitching cap).
- J5 has three signal contacts. Ground the cable shield at the cabinet/drive end (D3).

Passives are Basic wherever a Basic part exists; see `bom_draft.csv` for every value. Extended passives, and why:

- 2.2 µF 100 V X7S 1206 (C2803390, 24 V bulk): no Basic ≥ 50 V 2.2 µF part. Main-board part.
- 60.4 Ω 1206 (C57572): termination, main-board precedent. 1206 for pulse and fault energy.
- 4.7 nF 2 kV 1206 (C41017): shield RC.
- 22 µF 25 V 0805: **C45783 is Basic but DigiKey lists the Samsung MPN as obsolete**. JLC still holds 4.58 M. Active Extended alternative: C602037, CL21A226MAYNNNE.

---

## 2. §15.6 calculations

### 2.1 TPS26600 eFuse (U1)

Datasheet SLVSDG2G. The `RTN` pin is a **local reference net (`EFUSE_RTN`)**, not GND_F. Tying RTN to GND disables reverse-polarity protection (datasheet §10, layout guidelines). The PowerPAD connects to RTN. The UVLO/OVP divider, R(ILIM) and C(dVdT) return to RTN. MODE is open. The GND pin goes to GND_F.

- **UVLO / OVP** use a three-resistor divider: R_A from IN to UVLO, R_B from UVLO to OVP, R_C from OVP to RTN. V(UVLOR) = V(OVPR) = 1.19 V typ.
  - V_UV = 1.19 × (R_A + R_B + R_C) / (R_B + R_C)
  - V_OV = 1.19 × (R_A + R_B + R_C) / R_C
  - Solving for 20 V / 28 V gives R_A : R_B : R_C ≈ 0.941 : 0.017 : 0.043.
  - **R_A = 220 kΩ, R_B = 3.9 kΩ, R_C = 10 kΩ** (all Basic; R_total = 233.9 kΩ, 103 µA, 2.5 mW at 24 V).
  - **UVLO rising 20.0 V** (19.8–20.6 V over threshold tolerance), falling 18.5 V.
  - **OVP rising 27.8 V** (27.4–28.7 V), falling 25.7 V.
  - Combining the 1.08–1.125 V falling comparator limits with the divider’s ±1% resistor limits gives about 17.84–19.29 V for falling UVLO before input leakage. At the low end of this range the steady input draw can reach approximately 105 mA. Add ±1 % resistor tolerance (≈ ±2 % on thresholds) to the comparator-only rising figures. Fine for a regulated 24 V supply.
- **MODE = open**: electronic circuit breaker with auto-retry. Overload above I(CB) for t_CB(dly) = 4 ms turns the FET off and asserts FLT; retry after 540 ms.
- **Current limit:** I(CB) = 12 / R(ILIM)[kΩ] − 0.03 A (Eq. 4); I(OL) = 12 / R(ILIM) (Eq. 3).
  - R6 is 56 kΩ ±1% (0603WAF5602T5E, C23206). The typical breaker threshold is 184 mA. The separate overload current-limit equation gives 214 mA.
  - At 184 mA, Figure 23 suggests roughly 30% variation, giving a low-side estimate of about 129 mA. A 35% allowance gives 120 mA at nominal R6, or about 118 mA with R6 at +1%. TI tabulates breaker limits at 120 kΩ and 5.36 kΩ. The intermediate estimates are design assumptions. [TI TPS2660 datasheet, electrical characteristics, Figure 23 and Equation 4](https://www.ti.com/lit/ds/symlink/tps2660.pdf)
  - At the nominal falling UVLO threshold of 18.5 V, steady input draw is approximately 101 mA. A Qwiic overload with CAN held dominant can draw about 124 mA with R23 at 200 kΩ (§3). That fault case can trip a low-threshold unit. The regulator efficiency and load estimates also vary.
  - Verify selective tripping with the intended node population. For example, assuming a 450 mA upstream limit and a 240 mA local trip, two other encoders at 101 mA each leave only 8 mA for other loads before the upstream limiter engages. The weather node can exceed that allowance. The controller uses a timed current limiter and the encoder uses a timed breaker, so which recovers first also depends on the fault waveform and timing.

- **dVdT:** t_dVdT = 8×10³ × V_IN × C(dVdT) (Eq. 2). **C(dVdT) = 47 nF** (Basic) gives **9.0 ms** 0→24 V ramp (datasheet: 10 ms at 47 nF).
  - Inrush into the eFuse output and buck input caps (2.2 µF + 0.1 µF … 4.5 µF) is 6–12 mA.
  - The buck starts at VIN ≈ 4 V and soft-starts its 5 V rail in 2.3 ms. Check input current, FLT and startup at the low-voltage corner. The nominal breaker delay is 4 ms.
- **SHDN:** left open (internal pull-up = enabled), with a test pad. **IMON:** open (unused, per datasheet).
- **FLT:** open-drain. Proposed **red FLT LED** fed from CAN_V+: CAN_V+ → 1N4148W → 10 kΩ → LED → FLT.
  - 2.1 mA when FLT is low; 46 mW in the 0603 resistor (rated 100 mW, 75 V).
  - The diode protects the LED (5 V reverse rating) and the FLT pin on reversed input.
  - It must hang off CAN_V+ because +24V_F and +5V_F are dead when the eFuse has tripped.
  - It also lights briefly below UVLO during power-up. Not read by the MCU (✅ rev A).
  - If F-zone space is tight, drop to a test pad as §5.1 allows.
- **Caps:** IN 2.2 µF 100 V 1206 + 100 nF 50 V; OUT (= buck CIN) 2.2 µF 100 V 1206 + 100 nF 50 V. All are ≥ 2 × 24 V. The TVS clamp (≤ 45 V) only reaches the IN side.

### 2.2 Buck (U2, LMR51606X, 400 kHz)

- **FB divider.** R9 = 118 kΩ and R10 = 22.1 kΩ set U2 to 5.071 V nominal. The 0.788–0.812 V reference and independent ±1% resistors give 4.912–5.235 V before switching ripple.
- **L = 33 µH** (Table 8-1, 5 V, 400 kHz), shielded SMNR6045 (§10.3: ≥ 10 mm from the magnet axis).
  - Ripple ΔI = (24 − 5.07) × 5.07 / (24 × 33 µ × 400 k) = 0.31 A p-p (0.32 A at 28 V).
  - Peak current at the 0.30 A worst-case load is 0.46 A; at the 0.44 A double-fault load it is 0.59 A. Both are below the HS current limit minimum of 0.8 A.
  - Inductor Isat 1.65 A > HS limit max 1.4 A, so the inductor rides out a short without saturating.
- **C_OUT = 22 µF 25 V 0805** (Table 8-1) at the buck. The SN6505B and ISO1042 local caps add ≈ 21 µF more on +5V_F.
- **C_IN** = the eFuse output caps above, plus 100 nF at VIN. **C_BOOT** = 100 nF (datasheet).
- **EN** = 100 kΩ to VIN. The EN pin must not float. The eFuse already provides UVLO, so no EN divider is needed.
- Rating: 0.6 A vs 0.30 A worst case and 0.44 A double fault. §5.4 asks for ≥ 500 mA: met.

### 2.3 SN6505B isolated supply (U3, T1, D_ISO1/2)

- **V·t:** Vt_min ≥ V_IN,max / (2 × f_min) = 5.5 V / (2 × 363 kHz) = **7.6 V·µs**. MXPP6-3K6110 / LT31-111 provide 11 V·µs min (+45 %).
- Turns ratio 1:1.1 CT/CT with a full-wave centre-tap rectifier (2 × B5819W).
- **5V_ISO estimate:** TI's 1:1.1 curve (750315371 class) gives ≈ 5.0 V at 100 mA and ≈ 4.95 V at 190 mA from 5 V, with 85–88 % efficiency. With +5V_F at 5.07 V, expect **≈ 5.0–5.6 V** from full load to near no-load. The MXPP6-3K6110 has no TI curve, so measure it on first boards.
- **LDO input check:** TLV76733 V_IN max 16 V ≫ 5.6 V, so it is safe at no load. Headroom at 176 mA is ≥ 1.5 V vs dropout ≤ 0.25 V (1.4 Ω max R_DS).
- **Caps** (datasheet §9.2.2.4):
  - VCC: 100 nF + 10 µF (datasheet asks ≥ 4.7 µF).
  - Centre tap: 10 µF (1–10 µF).
  - Rectifier output: 10 µF 10 V X7R 0805 + 100 nF.
- EN tied to VCC (always on); CLK to GND (internal oscillator).
- Rectifier leakage: the datasheet warns about Schottky leakage above ~100 °C. B5819W at an 85 °C ambient is fine; use RB168MM-40 if T1/D run hotter.

### 2.4 3.3 V LDO thermal (U4, TLV76733DRVR)

- Design for **60 °C maximum local air temperature at the encoder board** inside the shared motor, axis and gear enclosure. Use the [TLV767 datasheet](https://www.ti.com/lit/ds/symlink/tlv767.pdf#page=6) DRV value of 77.7 °C/W for a first estimate. Actual thermal resistance depends on the PCB and airflow. The recommended junction temperature limit is 125 °C.
- With a **100 mA peripheral** and both lines low, U4 supplies about 181 mA (§3). At 5.5 V input it dissipates (5.5 − 3.3) × 0.181 ≈ 0.398 W. Estimated junction temperature is **91 °C**.
- A load just below U10's limit can persist without asserting FAULT. With the heater off, allow 78 mA on the board plus 159.4 mA through U10 (§2.8), or **237.4 mA** through U4. This already includes the switched bleed resistor and pull-ups.
  - At an estimated 5.0–5.1 V on +5V_ISO, U4 dissipates 0.404–0.427 W and reaches about **91–93 °C**. At 5.5 V, dissipation rises to 0.522 W and estimated junction temperature to **101 °C**. At 85 °C local ambient that last case would exceed 125 °C.
  - Test +5V_ISO at about 240 mA total load. Measure U4 and T1 temperatures and the local air temperature with the motor running and the enclosure closed. Check the ASA gear hub temperature and magnet alignment separately after heat soak. Evaluate venting and fan operation under those conditions.
- For a sustained Qwiic short, verify that firmware drives QWIIC_EN low when FAULT asserts after the switch's typical 7.5 ms delay.
- *Corrected 2026-12-03 (notes §6.9):* with the original R23 = 150 kΩ, the ceiling was 207 mA (283 mA total), giving T_J 122–125 °C at 5.0–5.1 V and 133 °C at 5.5 V. This note had called that case transient, but a load just under the trip never raises FLT.
- SOT-23-5 alternatives at 166–250 °C/W would reach +64…97 °C rise, hence the WSON part. The PCB needs a thermal pad with vias to GND_ISO.

### 2.5 CAN termination and TVS

- Split termination: 2 × **60.4 Ω 1206** + **4.7 nF** (0603 X7R 50 V, Basic) from the centre point to GND_F. Corner f = 1 / (2π × 30.2 Ω × 4.7 nF) ≈ 1.1 MHz, so it filters common-mode noise without loading the 500 kbit/s differential signal.
- SW3 (2-pos DIP) puts one pole in series with each 60.4 Ω. ON is for the last node only.
- Each switch carries ≤ 17 mA in a dominant bit (2 V across 120 Ω node termination).
- PESD2CANFD27V: 27 V standoff ≥ 24 V system, 6 pF. ISO1042 bus pins are ±70 V tolerant.
- ISO1042 **TXD gets a 10 kΩ pull-up to 3V3_ISO**. The datasheet says TXD is only "very weakly" pulled up, and the pull-up keeps the bus recessive while the MCU is in reset. The ISO1042 dominant time-out also protects the bus if PA12 is ever driven low.

### 2.6 LEDs, optos and the LS loop

- LEDs ≈ 2 mA:
  - 3V3_ISO: (3.3 − 1.9) / **680 Ω** = 2.1 mA (green 570 nm and red alike; RUN, ERR, PWR_ISO).
  - +5V_F: (5.07 − 1.9) / **1.5 kΩ** = 2.2 mA (PWR_F).
  - FLT LED: 10 kΩ from CAN_V+ (notes §2.1).
- **Opto output (emitter follower, D7):** collector to 3V3_ISO, emitter to LS1_OK/LS2_OK with a **10 kΩ pull-down + 100 nF** to GND_ISO.
  - LED on: the transistor saturates, so the output is ≈ 3.3 − V_CE(sat) ≈ 3.1 V (> V_IH 2.31 V) → **1 = OK**. It sources 0.31 mA into the 10 kΩ.
  - LED off: dark current ≤ 0.1 µA × 10 kΩ ≈ 1 mV → **0 = not OK**.
  - Edges: rise is limited by the transistor charging 100 nF (fast at ≥ 9 mA capability). Fall is τ = 10 kΩ × 100 nF = 1 ms. Both are well under the 5–10 ms firmware debounce.
  - EL817 C-rank (CTR ≥ 200 % at 5 mA) gives ≥ 9 mA of collector capability at 4.6 mA LED current: > 25× margin over 0.33 mA. It is still > 10× after 50 % CTR ageing.
- **Loop current:** (24 − 1.2 board LED − 1.2 drive LED) / 4.7 kΩ = **4.6 mA**. With the optional 100 Ω and the PTC hot-ish (≤ 50 Ω) it is 4.45 mA.
- **LED RC:** **100 nF** across each opto LED (the top of §9.3's 10–100 nF range, same part as decoupling). It charges through the drive's 4.7 kΩ: τ ≈ 0.5 ms.
- Series resistor position per loop: **0 Ω fitted, 100 Ω optional** (§9.3). This is not a current-limit resistor (§15.2): it drops ≤ 0.46 V.

### 2.7 HSE crystal (Y1)

- X32258MOB4SI: CL = 12 pF, ESR ≤ 180 Ω, C0 ≤ ~5 pF (assumed; datasheet not stocked locally).
- **gm_crit** = 4 × ESR × (2πf)² × (C0 + CL)² = 4 × 180 × (2π × 8 MHz)² × (17 pF)² = **0.53 mA/V** (0.41 mA/V at C0 = 3 pF).
- STM32G431 **Gm_crit,max = 1.5 mA/V** (DS12589), so it passes (AN2867 criterion gm_crit < Gm_crit,max). A 20 pF-CL part would be ≈ 0.96 mA/V, hence 12 pF.
- **Load caps:** C_L1 = C_L2 = 2 × (CL − C_stray) = 2 × (12 − 4) ≈ 16 pF, so **15 pF C0G** (Basic C1644). Effective CL is 10.5–12.5 pF for 3–5 pF stray.

### 2.8 Qwiic load switch (U10, TPS2553DBVR)

- **2026-12-13 · Tomachie 4.13.1 — R23 changed from 220 kΩ to 200 kΩ ±1%.** Use UNI-ROYAL 0603WAF2003T5E (0603, JLCPCB Basic C25811). R3 remains 220 kΩ. The external J4 rating remains **100 mA continuous**.
- [TI TPS2553 equations 1–3](https://www.ti.com/lit/ds/symlink/tps2553.pdf#page=16) give **114.7 / 135.3 / 159.4 mA** minimum, typical and maximum current limit. With R in kΩ, the three calculations including R23 tolerance are 25230 / 202^1.016, 23950 / 200^0.977 and 22980 / 198^0.94.
- At 3.3 V with both SW2 poles closed and both lines low, U10 supplies 100 + 3.3 / 2.2 + 2 × 3.3 / 4.7 = **102.9 mA** including R32 and R26/R27. The margin to the calculated minimum increases from **1.2 mA to 11.8 mA** before rail variation, other resistor tolerances, temperature drift and inrush. The 200 kΩ choice also limits sustained U4 heating (§2.4) compared with 154 kΩ.
- **Hardware change implemented, verification pending.** Check J4 with a 100 mA load, maximum intended cable and peripheral capacitance, startup and hot-plug at 21.6 V input and 60 °C local ambient. Monitor +3V3_QWIIC, QWIIC_FLT and MCU resets. A 144 mA peripheral peak would exceed the minimum limit. Confirm the actual peak and duration before closing the finding.
- EN is active-high on QWIIC_EN, with a **100 kΩ pull-down** so the port is off until firmware enables it.
- FAULT is open-drain → QWIIC_FLT with a 10 kΩ pull-up.
- C_IN 1 µF; C_OUT 10 µF + 100 nF at J4.
- USBLC6-2SC6 on SDA/SCL with its VBUS pin on the **switched port rail**. This protects all three port lines as §7.5 asks.
- **Pull-ups on the switched rail.** SW2 is a 2-pos DIP, each pole in series with a 4.7 kΩ pull-up (R26/R27) to **+3V3_QWIIC** (§7.5).
  - Until 2026-12-03 (notes §6.9) they went to 3V3_ISO. With U10 off, they then back-fed the port rail through the sensor's own clamp diodes and U11's.
  - Now nothing on the board holds SDA/SCL high while the port is off.
  - Both lines then sit at 0 V, so firmware disables I2C1 while the port is off.
- **R32 = 2.2 kΩ discharge** on +3V3_QWIIC (Basic C4190; 1 kΩ until 2026-12-03, notes §6.11). The TPS2553 has no quick output discharge; only the TPS25530-1 has one, and JLC does not stock it.
  - τ = 2.2 kΩ × 10.2 µF ≈ 22 ms with the board's own capacitance: below 0.2 V about 63 ms after EN goes low. A peripheral adds its own input capacitance: 124 ms with 10 µF more, 198 ms with 22 µF more.
  - It draws 1.5 mA while the port is on.
  - For a sensor reset, firmware holds QWIIC_EN low for **≥ 300 ms**, which covers ≈ 35 µF on the peripheral. TP21 shows the rail on the bench.
- J4 pinout 1 GND, 2 3V3, 3 SDA, 4 SCL matches the SparkFun Qwiic convention (black/red/blue/yellow).

### 2.9 MT6701 SSI strapping (U7)

SOP-8 pins: 1 VDD, 2 MODE, 3 OUT, 4 GND, 5 PUSH, 6 A/SDA/**DO**, 7 B/SCL/**CLK**, 8 Z/**CSN**.

- **MODE (pin 2) tied to VDD**: selects I²C/SSI (MODE low = ABZ). The internal 200 kΩ pull-up would also do it, but a hard tie is more robust.
- In SSI mode, pin 8 = CSN, pin 7 = CLK, pin 6 = DO.
- **OUT (pin 3)** and **PUSH (pin 5)** go to test pads.
- Decoupling: 100 nF + 1 µF to GND_ISO (§7.3).
- **SSI_DO: 1 kΩ series resistor**, and **SSI_CSN: 4.7 kΩ pull-up to 3V3_ISO**. Reason: in ROM-bootloader mode SPI1 runs as a slave with PA4 (NSS) pulled down and PA6 (MISO) push-pull. Without the pull-up the MT6701 would be selected and drive DO against PA6.
  - At 3.3 V, a 4.7 kΩ pull-up against a 25 kΩ MCU pull-down gives 2.78 V, above the 2.31 V encoder high-input threshold.
  - The 1 kΩ limits any remaining contention to 3.3 mA. It adds ≈ 15 ns RC on DO; fine at ≤ 4 MHz.
- SSI timing: T_CLK ≥ 64 ns (≤ 15 MHz). DO changes on CLK rising and is sampled on CLK falling (Fig. 24/25). Both figures (datasheet rev 1.9, 2024-05) show CLK idle low, with D13 launched on the first rising edge. That is SPI mode 1 (notes §4.1, §6.9).
- Frame: 24 bits = D[13:0] + Mg[3:0] + CRC-6 (x⁶ + x + 1, over the 18 data bits).
- **I_DD = 10 mA typ / 14 mA max** (spec budget had 12 mA; see notes §3).

### 2.10 SHT40 board temperature and humidity (U12, SHT40-AD1B-R3)

Datasheet: Sensirion SHT4x, **Version 7.3 (June 2026)**, in `parts/datasheets/` since 2026-12-03 (notes §6.12). The Version 1 (October 2020) sheet it replaced had no heater current figures and a weaker die-pad rule.

- **Bus:** I2C3 on PA8 (SCL) and PB5 (SDA), address **0x44** (the -AD1B variant). It has its own bus because:
  - I2C1 sits at 0 V whenever the Qwiic port is off (notes §2.8), and the board's humidity reading should not depend on the port;
  - many Qwiic/STEMMA breakouts (SHT3x, SHT4x) also use 0x44.
- **Pull-ups:** R33 (SDA) and R34 (SCL), 4.7 kΩ to +3V3_ISO. The datasheet minimum is 390 Ω. The bus is a few centimetres long, so the 100 kHz timing (notes §4.1) has ample margin.
- **Decoupling:** C42, 100 nF at VDD.
- **Test pads:** TP27 (I2C_ENV_SCL) and TP28 (I2C_ENV_SDA), for the Tomachie DFT rule (notes §6.8).
- **Supply current:** 0.08 µA idle and 350 µA while measuring. With both lines held low, the pull-ups add 1.4 mA. **Budget: ≤ 2 mA** without the heater (notes §3).
- **Die pad:** not connected to any pin. Datasheet v7.3 §5.3: soldering the die pad, **or an exposed copper pad under it**, is not recommended, because it acts as a heat sink and stops the heater meeting its specification; no copper under the sensor other than the pin pads. The MyParts footprint `SON80P150X150X59-5N` therefore has **only the four pin pads** (pad 5 removed 2026-12-03, notes §6.12; its paste had already gone, notes §6.10), and the symbol has no EP pin. The MCU sheet note says so.
- **Heater:** 200 / 110 / 20 mW at 3.3 V. Datasheet v7.3 Table 4 gives the heater-on supply current as **60 / 33 / 6 mA typical and 100 / 55 / 10 mA maximum**, for 0.1 s or 1 s per command. The datasheet allows a **10 % duty cycle**; this design keeps **5 %** as its own limit. Ambient must be **below 65 °C**.
  - The eFuse limits current, not power, so the input voltage matters: at 20 V (UVLO rising) the draw is 1.2× the 24 V figure. The board cannot measure its 24 V input (it is in domain F), so the rule is load-gated, not voltage-gated.

| Case (notes §3 assumptions; heater at its typical, maximum current in brackets) | 24 V | 20 V |
|---|---|---|
| Worst steady load (Qwiic port at 100 mA) | 78 mA | 93 mA |
| + 200 mW heater | 98 (111) mA | 117 (133) mA |
| + 110 mW heater | 89 (96) mA | 106 (115) mA |
| + 20 mW heater | 80 (81) mA | 96 (97) mA |
| Qwiic port off, worst board load, + 200 mW heater | 64 (77) mA | 77 (92) mA |
| Double fault (Qwiic at 159.4 mA, CAN dominant), no heater | 95.5 mA | 114.6 mA |

  - Firmware enables the SHT40 heater only while the Qwiic port is off and keeps the port off for the whole pulse (up to 1.1 s). The 200 mW setting at maximum heater current draws about 100 mA at 18.5 V with the port off.
  - At nominal falling UVLO the steady and double-fault rows scale to about 101 mA and 124 mA respectively. See §2.1 for breaker tolerance and the effect of the unit’s actual cutoff.
  - With the port off, even the maximum 100 mA heater pulse plus 78 mA board load stays below the 237.4 mA sustained case (§2.4).
- **Placement (layout):**
  - at a board edge, away from U6, U3, U4 and T1;
  - a slot or cut-outs around it if it reads high;
  - mask the sensor opening during conformal coating;
  - the enclosure needs a vent or membrane next to it, or it will read the enclosure's air.

---

## 3. Power budget update (§5.4)

- At the 100 mA J4 rating, the previous approximate 179 mA budget includes the board (78 mA) and R32 (1.5 mA). With both SW2 pull-ups enabled and both lines low, allow **78 + 102.9 ≈ 181 mA** on 3V3_ISO. Changing R23 increases the overload limit and leaves normal peripheral demand unchanged.
- At 5.0 V on +5V_ISO, this requires about 0.905 W. At 75% conversion efficiency from 5.07 V, the transformer driver draws about 238 mA.
  - Adding ISO1042 side 2 at 70 mA and the LED at 2 mA gives **+5V_F ≈ 310 mA** (≈ 1.57 W).
  - At 85% buck efficiency that is **≈ 77 mA at 24 V (1.85 W)**. The table in §2.10 rounds up to 78 mA for the low-input estimates.
  - **SHT40 heater pulses** (≤ 5 % duty, ≈ 1 s each) are not in the steady budget, and firmware allows every heater setting only with the Qwiic port off (notes §2.10). At 200 mW they add 60 mA typical, 100 mA maximum, on 3V3_ISO: 78 (130) mA on +5V_F and ≈ 20 (33) mA at 24 V.
  - At 20 V input (UVLO rising) every 24 V figure is 1.2× higher (notes §2.1).
- Typical: +5V_F ≈ 83 mA, 24 V ≈ 21 mA.
- Faults:

| Case | +5V_F | 24 V in |
|---|---|---|
| U10 near 159.4 mA, typical board load (47 mA), CAN and field LED at 12 mA | 283 mA | 70 mA |
| U10 near 159.4 mA, 78 mA board load, CAN dominant and field LED at 72 mA | 384 mA | 95.5 mA |

For the second case, +5V_F supplies (237.4 mA × 5.0 V) / (0.75 × 5.07 V) + 72 mA ≈ 384 mA. With 85% buck efficiency the branch draws about 106 mA at 21.6 V, 115 mA at 20 V and 124 mA at 18.5 V. At 18.5 V this exceeds the conservative 118 mA breaker estimate (§2.1). Both fault estimates assume the heater is off (§2.10).

---

## 4. §15.7 MCU pin map (STM32G431CBT6, LQFP48), checked in CubeMX 2026-12-02 and again 2026-12-03 (see 4.1)

| Function | Net | Pin | # | Mode / AF | Notes |
|---|---|---|---|---|---|
| HSE in / out | — | PF0-OSC_IN / PF1-OSC_OUT | 5 / 6 | HSE | 8 MHz Y1, 2 × 15 pF |
| Reset | NRST | PG10-NRST | 7 | NRST | 100 nF to GND_ISO, J6 pin 12 |
| Boot select | BOOT0 | PB8-BOOT0 | 45 | BOOT0 (nSWBOOT0 = 1, default) | 10 kΩ pull-down. BOOT0 test pad next to a 3V3_ISO pad (bridge to enter the ROM bootloader). **Do not use PB8 for anything else** |
| SWD | SWDIO / SWCLK | PA13 / PA14 | 37 / 38 | SWD | J6 pins 4 and 6 |
| SWO | SWO | PB3 | 40 | TRACESWO | J6 pin 8 |
| CAN | CAN_RX / CAN_TX | PA11 / PA12 | 33 / 34 | FDCAN1, AF9 | §7.2 pins kept. 10 kΩ pull-up on CAN_TX. No ROM bootloader on FDCAN (D2) |
| Encoder SSI | SSI_CLK | PA5 | 13 | SPI1_SCK, AF5 | |
| | SSI_DO | PA6 | 14 | SPI1_MISO, AF5 | 1 kΩ series at the MCU |
| | (SSI_MOSI_NC) | PA7 | 15 | SPI1_MOSI, AF5 | **Not wired** (NC on the schematic). SPI1 runs full-duplex so that each read is exactly 24 clocks (notes §4.1, §6.11); PA7 toggles into nothing |
| | SSI_CSN | PA4 | 12 | GPIO out | 4.7 kΩ pull-up (notes §2.9) |
| External I²C (Qwiic) | I2C_EXT_SCL / I2C_EXT_SDA | PA15 / PB7 | 39 / 44 | I2C1, AF4 | Both FT_f (Fm+). PA15 is free because only SWD is used. I2C1 on PB8/PB9 would take BOOT0; I2C2 on PA8/PA9 would take USART1 |
| On-board T/RH sensor | I2C_ENV_SCL / I2C_ENV_SDA | PA8 / PB5 | 30 / 42 | I2C3, AF2 / AF8 | U12 SHT40 at 0x44. Both FT_f. 4.7 kΩ pull-ups to 3V3_ISO (notes §2.10). Added 2026-12-03 |
| Debug UART | UART_TX / UART_RX | PA9 / PA10 | 31 / 32 | USART1, AF7 | Same pins as the **ROM bootloader USART1**, so these pads also give recovery flashing |
| ST-LINK virtual COM | VCP_TX / VCP_RX | PA2 / PA3 | 10 / 11 | USART2, AF7 | J6 pins 14 / 13. J7 uses the separate USART1 console. |
| Node ID | NODE_ID0..3 | PB0, PB1, PB2, PB10 | 16, 17, 18, 22 | GPIO in, internal pull-up | SW1 to GND_ISO; ON = 0 |
| Limit switches | LS1_OK / LS2_OK | PB11 / PB12 | 25 / 26 | GPIO in (no internal pull) + EXTI11 / EXTI12 | **Active-high: 1 = loop current = OK**, see D7. Opto emitter follower with 10 kΩ pull-down + 100 nF. Separate EXTI lines |
| LEDs | LED_RUN / LED_ERR | PB14 / PB15 | 28 / 29 | GPIO out, push-pull, high = on | 680 Ω |
| Qwiic power | QWIIC_EN / QWIIC_FLT | PB6 / PB13 | 43 / 27 | GPIO out / GPIO in | 100 kΩ pull-down on EN; 10 kΩ pull-up on FLT. FLT was on PB5 until 2026-12-03 |
| Power | VDD ×3, VBAT, VDDA, VREF+ | 24/36/48, 1, 21, 20 | — | — | 4 × 100 nF + 4.7 µF on VDD/VBAT; 100 nF + 1 µF on VDDA/VREF+ |

**Spare:** PA0, PA1, PB4, PB9, PC13–PC15 (PA7 is SPI1 MOSI since 2026-12-03, unwired). PA0/PA1 are ADC-capable, e.g. for a future 5V_ISO monitor. Board temperature and humidity for TPDO2 come from U12 (notes §2.10); the ADC's internal sensor still gives the die temperature.

**ROM-bootloader side effects** (only when BOOT0 is high at reset):
- SPI1 slave on PA4–PA7: handled by the CSN pull-up and DO series resistor.
- SPI2 slave on PB12–PB15: PB12 = LS2_OK acts as NSS, so when LS2 reads low (at limit or no loop power), PB14 (LED_RUN) may be driven as MISO and the LED can light. PB13 (SCK) carries QWIIC_FLT, which stays high (R25) because U10 is off, so the slave is never clocked. Harmless.
- I2C2 slave on PC4/PA8 and I2C3 on PC8/PC9: PC4, PC8 and PC9 are not bonded on the LQFP48, so neither bus can run. PA8 (I2C_ENV_SCL) stays released and R34 holds it high.
- USB DFU on PA11/PA12: D+ (= CAN_TX) is pulled up, so TXD stays recessive, and the ISO1042 dominant time-out covers any glitch.
- None of these cause damage.

**UCPD dead-battery pull-down on PB6:** PA9/PA10 (the UART pads) are the G431's UCPD1_DBCC1/DBCC2 pins. If PA9 is high at reset, a 5.1 kΩ Rd pull-down appears on PB6 (QWIIC_EN; PB4, spare, via PA10) until firmware sets UCPD1_DBDIS. It only holds the Qwiic port off, which is its default anyway. The .ioc disables it at start-up (`HAL_PWREx_DisableUCPDDeadBattery`).

### 4.1 CubeMX configuration (`../stm32/encoder_stm32.ioc`)

STM32CubeMX 6.17, STM32Cube FW_G4 V1.6.2. Every pin above is labelled with its net name.

**Check (2026-12-02):** every pin number and alternate function in the table matches CubeMX's database (`STM32G431C(6-8-B)Tx.xml`, `GPIO-STM32G43x`). Run headless, CubeMX loads the file and generates code without pin or clock errors. It reports the same four import notes as the main board's `dish_stm32.ioc` (RCC FamilyName, the unused RNG/USB clock values, VP_RIF), and generation leaves the file byte-identical. Pin-map changes: none.

**Re-check (2026-12-03, notes §6.11):** SPI1 changed to full-duplex master with MOSI on PA7. Same result: the file saves back byte-identical with only the four baseline notes, and the generated code has `SPI_DIRECTION_2LINES` with PA5/PA6/PA7 on AF5.

**Re-check (2026-12-03, notes §6.10):** I2C3 was added on PA8/PB5 and QWIIC_FLT moved to PB13. CubeMX loads the edited file and saves it back byte-identical, with the same import notes and nothing new. The generated code sets up I2C3 with the custom timing, PA8 as AF2 and PB5 as AF8 (both open-drain, no pull), and PB13 as an input with no pull.

- **Clock:** 8 MHz HSE ÷2 ×85 ÷2 = 170 MHz (boost mode, 4 wait states).
- **FDCAN1:** classic CAN at 500 kbit/s, clocked from the HSE: prescaler 1, 1 + 13 + 2 = 16 tq, SJW 2, sample point 87.5 %. Auto-retransmission on. 8 MHz also divides evenly for 125 k, 250 k and 1 M.
- **SPI1:** **full-duplex master** (since 2026-12-03, notes §6.11; receive-only before), mode 1 (CPOL 0, CPHA 2nd edge: MT6701 DO changes on CLK rising and is read on falling; Fig. 24 and Fig. 25 both show CLK idle low, see notes §6.9), MSB first, 8-bit frames × 3 = 24-bit SSI frame. ÷64 = 2.66 MHz (≤ 4 MHz, notes §2.9). Software NSS, so SSI_CSN (PA4) is a GPIO that starts high. MOSI is PA7, labelled `SSI_MOSI_NC`, not wired on the board.
  - **Why full-duplex:** in receive-only master mode the SPI generates clocks until it is disabled. RM0440's shutdown procedure for that mode disables SPI after the second-to-last byte's RXNE; `HAL_SPI_Receive` (FW_G4 V1.6.2) disables it only after the last byte, by which time the next byte's eight clocks are running (it then flushes the FIFO). A 3-byte read would be 32 clocks, more if an interrupt intervenes. The MT6701 datasheet (§7.8.1) requires the exact number of clock pulses. A full-duplex `HAL_SPI_TransmitReceive` of three dummy bytes clocks exactly 24 times.
  - Read sequence: CSN low, `HAL_SPI_TransmitReceive(&hspi1, dummy, rx, 3, t)`, CSN high.
- **I2C1:** 100 kHz Standard mode, analog filter on, digital filter 0. `Timing = 0x80C15857`, entered as a custom timing for PCLK1 = 170 MHz with 400 ns rise / 100 ns fall: tLOW 4.72 µs, tHIGH 4.77 µs, data setup 688 ns. CubeMX's G4 default `0x00303D5B` is only right for a 16 MHz I²C clock: at 170 MHz it gives ≈ 650 kHz, and headless generation does not recalculate it. **Recalculate this value if the I²C clock source or PCLK1 changes.**
- **I2C3** (SHT40): the same 100 kHz settings and `Timing = 0x80C15857`, also custom. The SHT40 supports 1 MHz, so 400 kHz is an option if firmware ever needs it.
- **USART1:** 115200 8N1.
- **GPIO:** NODE_ID0..3 inputs with pull-ups. LS1_OK/LS2_OK interrupt on both edges, no pull (EXTI15_10). LED_RUN, LED_ERR and QWIIC_EN start low. QWIIC_FLT (PB13) is an input with no pull.
- **SWD with SWO** on PA13/PA14/PB3. SysTick time base.
- **Interrupts enabled:** FDCAN1 line 0, EXTI15_10, USART1.
- **Not configured** (firmware's choice): the ADC1 internal temperature channel, IWDG, DMA, the linker split for the CAN bootloader (D2).

---

## 5. Other open items and notes for capture

1. **Connector temperature ratings.** JST PH (J3), SH (J4) and XH (J5) are rated −25 °C minimum. The DIP switches and RJ45 chosen above are −40 °C. Flagged only. They are passive connectors, not actuated in the cold.
2. **RJ45 pin 6 (CAN_SHLD):** bussed J1 ↔ J2 only, per §8.1. It is not tied to the shells or to SHIELD, which matches the main board where pin 6 is NC on both jacks.
3. **Shield RC (RJ45 shells → GND_F):** 1 MΩ 1206 ∥ 4.7 nF 2 kV 1206 ∥ 0 Ω 1206 **DNP**. One network for both shells, since they share the SHIELD net.
4. **TPS26600 RTN** is its own net (`EFUSE_RTN`) in zone F; see notes §2.1. ERC needs a power flag on it. *(At capture: not needed. RTN is a passive pin, and ERC is clean without one.)*
5. **Main-board cross-check:** J13 on the main board carries CAN_V+ on pin 8 and GND on pins 3 and 7, matching CiA 303-1 and this board.
6. **Size check (F strip, 55 × 17 mm):** it holds 2 × RJ45 (16.55 mm wide each), eFuse, buck + 6 mm inductor, TVS, CAN TVS, the DIP, the optional FLT LED, the SN6505B, and the F side of the ISO1042. That is tight. If needed, the FLT LED becomes a test pad, and the 0 Ω/choke pair can move to the L-adjacent side of the ISO1042.
7. **New MyParts symbols/footprints needed at capture** (all added; see §6.6):
   - XKB RJ45
   - MXPP6-3K6110 / LT31-111 (one shared footprint)
   - MT6701
   - SN6505B
   - TLV76733DRVR
   - TPS2553DBVR
   - USBLC6-2SC6
   - DSIC02/04LSGET
   - S4B-PH-K-S
   - B5819W
   - PTS120660V005
   - STDC14 programming header and separate 3-pin serial console
   - New symbols reusing existing MyParts footprints:
     - X32258MOB4SI (from X322524MOB4SI)
     - SMAJ30CA (from SMAJ20A; unused since D11/D12 were removed, notes §6.9)
     - SMF5.0CA (from SMF5.0A)
     - EL817S1 (from LTV-817S-TA1)

   STM32G431CBT6, TPS26600, LMR51606X, ISO1042DWR (ISO1042BDWR shares its footprint), PESD2CANFD27V, SMBJ28CA, ACT45B, AJTF222M, SMNR6045, 1206B472K202NT, CL31Y225KCHVPNE and SM04B-SRSS-TB are already in MyParts.
8. **Firmware notes** (not hardware):
   - Reserve flash for the CAN bootloader (D2).
   - LS inputs are active-high (1 = OK), with no internal pull configured.
   - Treat both LS inputs "not OK" at once as `LS_LOOP_POWER_FAULT`.
   - While the Qwiic port is off, disable I2C1 (SDA/SCL sit at 0 V). For a sensor reset, hold QWIIC_EN low ≥ 300 ms (notes §2.8).
   - Read the MT6701 with a full-duplex `HAL_SPI_TransmitReceive` of 3 dummy bytes, never `HAL_SPI_Receive` (notes §4.1). Verify at TP18–TP20 on a logic analyser: exactly 24 clocks per CSN low, D13 on the first falling edge and valid CRCs on consecutive reads (notes §6.9, §6.11).
   - QWIIC_EN defaults off.
   - SHT40 (U12) on I2C3: read it about once a second. Heater: any setting only while the Qwiic port is off, and keep it off until the pulse has ended; ≤ 5 % duty; only below 65 °C (notes §2.10).
   - TPDO2 board temperature and humidity come from U12.

---

## 6. Schematic capture (§15.8), 2026-12-02

### 6.1 Project

`../kicad/can-encoder.kicad_pro`: the root sheet plus seven sub-sheets.

| Page | File | Sheet | Paper |
|---|---|---|---|
| 1 | `can-encoder.kicad_sch` | Top: sheet blocks, domain notes, H1–H4 (M3), H5–H6 (Ø2.0 locating), FID1–3 | A4 |
| 2 | `bus_power.kicad_sch` | Bus_Power: J1/J2 RJ45, shield RC, TVS, eFuse U1, 5.1 V buck U2 | A3 |
| 3 | `can.kicad_sch` | CAN: ISO1042 U5, choke L2 (DNP) / 0 Ω, CAN TVS, termination | A4 |
| 4 | `iso_power.kicad_sch` | Iso_Power: SN6505B U3, T1, rectifier, TLV76733 U4, barrier cap C22 (DNP) | A4 |
| 5 | `mcu.kicad_sch` | MCU: STM32G431 U6, Y1, STDC14 J6, console J7, UART/BOOT0 pads, LEDs, node DIP SW1, SHT40 U12 | A3 |
| 6 | `encoder.kicad_sch` | Encoder: MT6701 U7 | A4 |
| 7 | `i2c_port.kicad_sch` | I2C_Port: TPS2553 U10, USBLC6 U11, Qwiic J4, pull-up DIP SW2, R32 discharge | A4 |
| 8 | `limit_loop.kicad_sch` | Limit_Loop: J3/J5, PTC F1, TVS, optos U8/U9 | A4 |

- **Title blocks:** rev and date follow the spec revision (1.4, 2026-12-03, since notes §6.12; they said 1.0 / 2026-12-02 before). The root-sheet note names the spec revision too.
- **KiCad 10.0.1** (file format 20260306), matching the main board. §15.8 says "KiCad 9", but KiCad 9 cannot open these files.
- **Library tables:** the project tables hold MyParts only, at `${KIPRJMOD}/../../parts/`, as on the main board. Holes, fiducials and test points come from KiCad's stock libraries. 3D models use `${MYPARTS}`.
- **Source:** the sheets were generated by a script in the session scratch folder, which is not kept. From here on the KiCad files are the source; edit them in KiCad.

### 6.2 Checks

- **ERC:** 0 errors and 0 warnings with all severities reported. No exclusions or waivers. The project's ERC settings were not changed.
- **Connectivity:** the exported netlist was compared pin by pin with an independent table of the intended connections: 80 intended nets, 153 symbols (130 before the §6.8 test points; §6.9 removed two and added one; §6.10 added six), no differences.
- **Isolation:** every netlist net lies in a single domain (F, ISO or LS). Only U5, T1, U8/U9 and C22 (DNP) have pins in two domains. No net joins GND_F, GND_ISO and the LS loop. The LS loop touches neither +24V_F, GND_F nor GND_ISO.
- **Fields:**
  - Every BOM part has MPN, Manufacturer, `LCSC Part` (the main board's field name) and Status. All values match `bom_draft.csv`.
  - Footprint-only items have Status "Footprint only" and are excluded from the BOM: TP1–TP35, H1–H6 and FID1–3.
  - Every symbol has a footprint, and all footprints resolve.

### 6.3 Outputs

- `../kicad/can-encoder.pdf`: the schematic, 8 pages.
- `../kicad/bom/can-encoder_bom_jlc.csv`: JLC format (Comment, Designator, Footprint, LCSC); 58 lines, 121 placements as of 2026-12-13. DNP and footprint-only parts are left out.
- `../kicad/bom/can-encoder_bom_full.csv`: 61 lines, 124 parts as of 2026-12-13, with Value, Footprint, Qty, MPN, Manufacturer, LCSC, Status and DNP. The three DNP parts (R2, L2, C22) are listed and marked.

### 6.4 Capture conventions and changes from the draft

- **Power symbols per domain:**
  - GND_F uses the `GNDPWR` symbol; GND_ISO uses the plain `GND` symbol.
  - Rails: +24V_F, +5V_F, CAN_V+, +5V_ISO and +3V3_ISO. +3V3_QWIIC, the switched Qwiic rail, is also a power symbol.
  - The LS loop has no power or ground symbols. Its nets are labelled: +24V_LS, +24V_LS_FUSED, LS1_RTN, LS2_RTN, NOT_RTN and POT_RTN.
- **PWR_FLAGs:** CAN_V+, +24V_F, +5V_F and GND_F (Bus_Power); +5V_ISO and GND_ISO (Iso_Power). +3V3_ISO and +3V3_QWIIC are driven by power-output pins.
- **Pass-through:** CAN_H, CAN_L, CAN_SHLD, GND_F and CAN_V+ go straight through J1 ↔ J2 on the Bus_Power sheet.
- **TP8** (new): a test pad on EFUSE_SHDN. Otherwise the net is left open (§2.1).
- **DNP parts:**
  - R2: 0 Ω hard-tie from the shields to GND_F.
  - L2: CAN choke, bypassed by R13/R14 (0 Ω, fitted).
  - C22: Y1 capacitor across the barrier.

### 6.5 RJ45 overhang (§10.5) and footprint

- **D6 correction.** I re-read the X12ADGWA3DY1027 drawing at full resolution.
  - The front face is 5.29 mm ahead of the peg centre line, and the underside is flat.
  - There is **no step under the nose**: "3.10" is pin length and "3.25" peg length below the seating plane.
- **Overhang limit.** In MyParts `XKB_X12ADGWA3DY1027`, the front face is at y = +8.72 and the Ø3.3 peg holes are centred at y = +3.43 (front edge at +5.08).
  - A 3.0 mm overhang puts the board edge at y = +5.72, leaving a 0.64 mm web in front of the peg holes.
  - **About 3.0 mm is the maximum**: 4 mm would cut through the holes. The original enclosure target was 3–4 mm.
  - The earlier 62 mm layout used this 3.0 mm overhang. The 70 mm layout places both jack faces 0.45 mm inside the outline (§7).
- **Footprint fixes made at capture:**
  - The peg holes were plated pads with no annular ring; they are now NPTH.
  - A `Dwgs.User` line marks the board edge for a 3.0 mm overhang.
  - 3D model: offset (0, −8.72, 6.6) mm, rotation 180°. The STEP is centred on its body rather than seated at z = 0. Checked in 3D renders: the pins sit in the pads, the body sits on the board.
  - Cosmetic only: the STEP is for the -ADH- variant, carries an "LCEDA" logo on its side, and its pin field is 0.145 mm off-centre from the pegs. The footprint follows the datasheet.

### 6.6 New MyParts items (parts submodule)

- **Footprints:** XKB_X12ADGWA3DY1027, SOP254P1020X420-6N (T1), SOP254P930X445-4N (SW2, SW3), SOP254P930X445-8N (SW1), JST_S4B-PH-K-S, FUSC3216X90N, SOD3716X115N, SOD3716X125N, SON65P200X200X80-7N and SOP254P1030X390-4N. Their 3D models are in `myparts.3dshapes`.
  - Renamed 2026-12-05 so Tomachie can classify them: Maxinmicro_MXPP6-3K6110 became SOP254P1020X420-6N, Kingtek_DSIC02LSGET became SOP254P930X445-4N and Kingtek_DSIC04LSGET became SOP254P930X445-8N, in both `myparts.pretty` and `CANEncoder.pretty`. IPC has no switch or transformer family; the SOP name describes their gull-wing leads (2.54 mm pitch, lead span, maximum height). Pads and graphics are unchanged.
- **Symbols (31):**
  - ICs: SN6505BDBVR, TLV76733DRVR, TPS2553DBVR, USBLC6-2SC6, MT6701CT-ACD-R.
  - Magnetics and switches: MXPP6-3K6110, DSIC02LSGET, DSIC04LSGET.
  - Connectors and fuse: S4B-PH-K-S(LF)(SN), X12ADGWA3DY1027, PTS120660V005.
  - Resistors: 0603WAF2203T5E, 0603WAF3901T5E, 0603WAF6802T5E, 0603WAF1203T5E, 0603WAF2202T5E, 0603WAF1501T5E, 0603WAF6800T5E, 0603WAF1503T5E.
  - Capacitors: 0603B472K500NT, CL10A475KO8NNNC, CL10C150JB8NNNC, CL21A226MAQNNNE.
  - Diodes, LEDs and TVS: 1N4148W, B5819W_SL, KT-0603R, 19-213_G6W-FN1P1B_5T, SMAJ30CA, SMF5.0CA.
  - Opto and crystal: EL817S1(C)(TU)-F, X32258MOB4SI.
- **Datasheets:** added to `parts/datasheets/`.
- **Changed 2026-12-03:** `SON80P150X150X59-5N` (SHT40): solder paste removed from pad 5 and the courtyard fixed (notes §6.10), then pad 5 removed altogether and pin 5 (EP) dropped from the SHT40-AD1B-R3 symbol (notes §6.12). `datasheets/SHT40-AD1B-R3.pdf` replaced by Sensirion's Version 7.3 (June 2026).

### 6.7 Open items after capture

1. **RJ45 overhang:** closed 2026-12-03. The initial layout used a 3.0 mm overhang (§6.5). See §7 for the revised edge datum.
2. **Spec text for rev 1.1:** done 2026-12-03. Rev 1.1 covers:
   - D1–D7;
   - the §6.9 changes;
   - the resolved 🔍 parts (spec §13);
   - the CubeMX pin map (spec §7.2);
   - the overhang limit;
   - KiCad 10.


### 6.8 Test points for Tomachie DFT (2026-12-03)

The main board's Tomachie settings (review 2026-12-03, report §14.1) ask for a test point on:
- every power rail;
- every low-speed serial bus signal (SWD, I²C, SPI, UART);
- every regulator feedback or set net.

Its indicator check also wants each LED's drive net reachable.

On the main board, Tomachie accepted three things:
- a connector pin as coverage for a serial bus;
- a through-hole connector pin as coverage for a rail;
- no test points on the eFuse OVP, dVdT and RTN nets.

The same rules applied here:

| TP | Net | Sheet | Rule |
|---|---|---|---|
| TP9 | +24V_F | Bus_Power | Power rail (eFuse output, buck input) |
| TP10 | EFUSE_UVLO | Bus_Power | Set net: U1 UVLO divider |
| TP11 | EFUSE_ILIM | Bus_Power | Set net: U1 current limit (R6) |
| TP12 | EFUSE_FLT | Bus_Power | Indicator drive: D2, low = on |
| TP13 | +5V_F | Bus_Power | Power rail |
| TP14 | BUCK_FB | Bus_Power | Feedback: U2 |
| TP15 | +5V_ISO | Iso_Power | Power rail |
| TP16 | LED_RUN_A | MCU | Indicator drive: D9, high = on |
| TP17 | LED_ERR_A | MCU | Indicator drive: D10, high = on |
| TP18 | SSI_CSN | Encoder | SPI bus with no connector |
| TP19 | SSI_CLK | Encoder | SPI bus |
| TP20 | SSI_DO | Encoder | SPI bus, MCU side of R21 |
| TP21 | +3V3_QWIIC | I2C_Port | Power rail (J4 is SMT, so no through-hole pin) |
| TP22 | QWIIC_ILIM | I2C_Port | Set net: U10 current limit (R23) |
| TP23 | SWDIO | MCU | SWD (also on J6) |
| TP24 | SWCLK | MCU | SWD (also on J6) |
| TP25 | SWO | MCU | SWD (also on J6) |
| TP26 | NRST | MCU | SWD reset (also on J6) |
| TP29 | D2 anode, junction with R7 | Bus_Power | Field-side fault LED anode |
| TP30 / TP31 | I2C_EXT_SCL / I2C_EXT_SDA | Root | External Qwiic bus |
| TP32 / TP35 | NODE_ID0 / NODE_ID1 | MCU | SW1 positions 1 and 2 |
| TP33 / TP34 | NODE_ID2 / NODE_ID3 | MCU | SW1 positions 3 and 4 |

**Already covered, no new pad:**
- +3V3_ISO (TP5), GND_ISO (TP3), and UART_TX/RX (TP1/TP2).
- J4 also exposes the external I²C signals covered by TP30 and TP31.
- CAN_V+, GND_F and CAN_H/L, through the J1/J2 through-hole pins.
- +24V_LS and +24V_LS_FUSED, through the J5/J3 through-hole pins.
- D4 and D8 are always-on rail LEDs and need no test point.

**Not added**, following the main board: EFUSE_OVP, EFUSE_DVDT, EFUSE_RTN.

**Details:**
- All new pads use the TP1–TP8 style: `MyParts:TestPoint_Pad_D0.8mm`, footprint only, not in the BOM.
- Four previously unnamed nets got names so the pads can be labelled: EFUSE_ILIM, QWIIC_ILIM, LED_RUN_A and LED_ERR_A.
- Checks afterwards:
  - ERC: 0 errors, 0 warnings.
  - Connectivity and isolation domains: clean.
  - BOMs: unchanged.

**SWD:** TP23–TP26 duplicate the J6 STDC14 signals on purpose (Jon, 2026-12-03). This matches the main board, which has SWD test points alongside its J9 header.

**Still to confirm:** run Tomachie on this board once it has a PCB.

### 6.9 Cross-review changes (2026-12-03)

Jon had Codex (gpt-6.2-astra) review the captured schematic. Claude checked each finding against the netlist and the datasheets. Jon chose option 1A and approved 3 and 4 on 2026-12-03.

| # | Finding | Verdict | Change |
|---|---|---|---|
| 1 | If D11 or D12 (SMAJ30CA, +24V_LS ↔ POT_RTN / NOT_RTN) fails short, it bypasses the limit switch. The drive's DI stays on (≈ 5 mA through its 4.7 kΩ) with the switch open, and no fuse clears 5 mA. | Agreed | **D11/D12 removed.** No part may connect +24V_LS to a loop return. |
| 2 | SSI should be SPI mode 2 (CLK idle high). | Not agreed | None. Datasheet rev 1.9 (2024-05) Fig. 24 and Fig. 25 both show CLK idle low, with D13 launched on the first rising edge and read on the first falling edge. That is mode 1, as configured. Mode 2 would read DO on the first falling edge, before D13 is out. Check at TP18–TP20 at bring-up. |
| 3 | Pull-ups to 3V3_ISO back-feed the switched port rail through U11 or the sensor's clamp diodes, and the TPS2553 has no output discharge. | Agreed | R26/R27 moved to +3V3_QWIIC. **R32 (1 kΩ) discharge** added (§2.8). |
| 4 | The 100 mA Qwiic budget was not enforced. With R23 = 150 kΩ a peripheral could draw up to 207 mA without raising FLT, which takes U4 past 125 °C. | Agreed; it also corrected §2.4 | **R23 150 kΩ → 220 kΩ**: 105 / 123 / 144 mA (§2.4, §2.8, §3). |

**Limit loop after the change:**
- The parts left on each loop fail safe if they short. D13, D15 and C38 (and D14, D16 and C39) sit across the opto LED only. A short there blinds the board's opto, so the MCU reads LIMIT, and the drive still follows the switch.
- **Surges:**
  - Switch closed: differential surges pass through F1 into D15/D16, which are now the only on-board differential clamp. Keep them fitted.
  - Switch open: the voltage stands across the open contacts and the connector pins, so no board part is stressed.
  - If the drive input needs a clamp, fit it at the drive end across DI and INCOM, where a short turns the input off.
- A short between wires in the J3 or J5 cable still bypasses a switch. That is inherent in the series loop and not new.
- D13–D16 keep their references, so D11 and D12 are now unused.

**Checks afterwards:**
- ERC: 0 errors, 0 warnings.
- Netlist: 147 symbols, 0 connectivity errors, 0 domain violations. +24V_LS now connects only F1.1 and J5.1.
- Only `i2c_port.kicad_sch` and `limit_loop.kicad_sch` changed.
- BOMs:
  - SMAJ30CA (an Extended part) and the 150 kΩ line are gone.
  - R23 joins R3 on the 220 kΩ line, and R32 joined R21 on the 1 kΩ line, so no new part numbers (R32 became 2.2 kΩ later the same day, notes §6.11).
- The PDF was re-exported.

### 6.10 SHT40 sensor and QWIIC_FLT move (2026-12-03)

Jon asked for a simple I²C temperature and humidity sensor on one of the STM32's other I²C buses. He approved the SHT40 on I2C3, with QWIIC_FLT moving to PB13, on 2026-12-03.

| Change | Detail |
|---|---|
| U12 SHT40-AD1B-R3 | Sensirion, **C2848306**, Extended, 20,601 in stock (live check 2026-12-03). Symbol, footprint and datasheet were already in MyParts |
| C42 | 100 nF, CC0603KRX7R9BB104 (Basic, joins the 100 nF line) |
| R33 / R34 | 4.7 kΩ pull-ups on SDA / SCL to +3V3_ISO, 0603WAF4701T5E (Basic, joins R26/R27's line) |
| TP27 / TP28 | I2C_ENV_SCL / I2C_ENV_SDA test pads |
| U6 pin 30 (PA8) | was spare → I2C_ENV_SCL (I2C3_SCL, AF2) |
| U6 pin 42 (PB5) | QWIIC_FLT → I2C_ENV_SDA (I2C3_SDA, AF8) |
| U6 pin 27 (PB13) | was spare → QWIIC_FLT (GPIO in, no pull) |

- **Why PB13 for QWIIC_FLT:** PB4 would be the other free pin, but it carries the UCPD dead-battery pull-down via PA10 (notes §4). PB13's only ROM-bootloader role is SPI2 SCK, an input, and QWIIC_FLT is static there (notes §4).
- **Why not I2C2 on PA8/PA9:** PA9 is USART1 TX, the debug and ROM-bootloader UART.
- **New nets:** I2C_ENV_SCL and I2C_ENV_SDA, both local to the MCU sheet. QWIIC_FLT keeps its name and its hierarchical pin; only the MCU pin changed.
- **The root sheet note** now cites spec rev 1.2 (it still said rev 1.0).
- **Die pad paste removed (Jon, 2026-12-03):** in the MyParts footprint `SON80P150X150X59-5N` (parts submodule), pad 5 is now `F.Cu F.Mask`, with no `F.Paste`. Pads 1–4 are unchanged. KiCad 10 reads the file with pad 5 on copper and mask only. Only U12 uses this footprint. The MCU sheet note says the die pad is not connected and not soldered, and why. Sensirion calls soldering it optional and recommends against it, because the heater can raise the sensor's temperature (notes §2.10).
- **Courtyard fixed (Jon, 2026-12-03):** the imported footprint's courtyard was a triangle (three lines, one diagonal) of the 1.5 mm body size, while the pads reach ±0.93 mm in x. It is now a rectangle ±1.20 × ±1.00 mm: the pads and body plus the 0.25 mm IPC-7351B excess. Note that the other imported MyParts footprints keep body-only courtyards.

**Checks afterwards:**
- ERC: 0 errors, 0 warnings.
- Netlist: 153 symbols and 80 intended nets, 0 connectivity errors, 0 domain violations. I2C_ENV_SCL = U6.30, U12.2, R34.2, TP27. I2C_ENV_SDA = U6.42, U12.1, R33.2, TP28. QWIIC_FLT = U6.27, U10.4, R25.2. U12 pin 5 is unconnected.
- Only `mcu.kicad_sch` and the root sheet changed.
- BOMs: the 100 nF and 4.7 kΩ lines grew by one and two parts, and U12 is the only new line: JLC 51 lines / 112 placements; full 54 lines / 115 parts.
- CubeMX: see notes §4.1.
- The PDF was re-exported.

### 6.11 Second cross-review (2026-12-03)

Astra reviewed rev 1.2 and withdrew its SPI mode 2 claim. Three findings remained; Jon had all three applied on 2026-12-03.

| # | Finding | Verdict | Change |
|---|---|---|---|
| 1 | Receive-only SPI generates extra clocks: `HAL_SPI_Receive` disables SPI after the last byte, not before it as RM0440 prescribes, so a 24-bit read sends ≥ 32 clocks. | Agreed. The MT6701 datasheet (§7.8.1) demands the exact clock count. | **SPI1 full-duplex master**, three dummy bytes, mode 1 unchanged. MOSI = PA7, NC on the schematic (notes §4.1). Encoder sheet note added. |
| 2 | The heater margin holds only at 24 V; at 20 V the double-fault case plus a 110 mW pulse is ≈ 122 mA. Sensirion quotes ≈ 75 mA peak. The spec's +5V_ISO row says ≤ 200 mA while the notes have 222 mA. | Partly agreed. The 20 V arithmetic is right, and the double-fault case is at I(CB) min at 20 V with no heater at all. The 75 mA figure is not in the datasheet revision in the repo. The 200 mA row was stale. | **Heater rule:** 110/200 mW only with the Qwiic port off; 20 mW any time (notes §2.10). Spec §5.2: +5V_ISO ≈ 225 mA sustained; the MXPP6 datasheet gives no current rating, so measure the rail at that load on first boards (notes §2.3). |
| 3 | At R23's +1 % corner, I_OS min is 104.1 mA; R32 (3.3 mA) and both pull-ups (1.4 mA) leave 99.4 mA for the peripheral. | Agreed (a nit). | **R32 1 kΩ → 2.2 kΩ** (Basic C4190): 1.5 mA, 101.2 mA left at the corner. Discharge recalculated with peripheral capacitance; firmware hold ≥ 300 ms (notes §2.8). |

**Checks afterwards:**
- ERC: 0 errors, 0 warnings.
- Netlist: 153 symbols, 80 intended nets, 0 connectivity errors, 0 domain violations. R32 = 2.2 kΩ, C4190.
- `encoder.kicad_sch` (note), `i2c_port.kicad_sch` (R32, note) and `mcu.kicad_sch` (heater note) changed.
- MyParts: new symbol 0603WAF2201T5E (2.2 kΩ 0603, C4190), cloned from the 1 kΩ symbol; datasheet copied.
- BOMs: R32 leaves the 1 kΩ line and gets its own 2.2 kΩ line (Basic): JLC 52 lines / 112 placements; full 55 lines / 115 parts.
- Budget: 3V3_ISO worst case 179 mA, +5V_F 304 mA, 24 V 77 mA (notes §3).
- CubeMX: notes §4.1. The PDF was re-exported.

### 6.12 Third cross-review (2026-12-03)

Astra reviewed rev 1.3 and found no wiring blocker. Jon had everything below applied on 2026-12-03.

| # | Finding | Verdict | Change |
|---|---|---|---|
| 1 (medium) | The 20 mW heater, allowed at any time, still adds ≈ 4 mA at 20 V to a double-fault case already at I(CB) min. Sensirion's Table 4 gives heater maxima of 100 / 55 / 10 mA. | Agreed. The repo's Version 1 datasheet had no heater currents; the current Version 7.3 (June 2026) Table 4 confirms 60/33/6 mA typ, 100/55/10 mA max. | **Every heater setting only while the Qwiic port is off** (notes §2.10, §5). The double fault during a brown-out may trip the eFuse regardless; accepted and written down (notes §2.1). |
| 2 (low) | The root-sheet note still cited spec rev 1.2, and the PDF repeated it. | Agreed. | Root note → rev 1.4, and the **title blocks** of all eight sheets now carry rev 1.4 / 2026-12-03 instead of 1.0 / 2026-12-02 (notes §6.1). |

**Found while checking finding 1, from datasheet v7.3:**
- **Die pad:** the land-pattern rule now says not to solder the die pad *or put an exposed copper pad under it*, since it heat-sinks the sensor. Pad 5 is removed from the footprint and pin 5 from the symbol (notes §2.10, §6.6). U12 now has four pins, all connected.
- **Duty cycle:** the datasheet allows 10 %; this design keeps its 5 % limit.
- **Datasheet** replaced in `parts/datasheets/`.

**Checks afterwards:**
- ERC: 0 errors, 0 warnings.
- Netlist: 153 symbols, 80 intended nets, 0 connectivity errors, 0 domain violations. U12 has no unconnected pin any more.
- All eight sheets changed (title blocks); only the root note and the U12 notes on the MCU sheet changed in content.
- BOMs unchanged (55 / 52 lines, 115 / 112 parts). The PDF was re-exported.
- Still first-board measurements: the 24-clock SSI waveform (TP18–TP20) and the 5V_ISO rail at 225 mA.

## 7. Routed PCB, 2026-12-04

The finished outline is 70.0 × 70.0 mm. The layout gained 5 mm at the right and bottom edges when the original MyParts footprints were restored. U7 is locked at (37.25, 18.00) mm from the top-left outline corner. On the 180° axis, the 56-tooth encoder gear meshes with the 84-tooth dish gear at 70 mm nominal shaft spacing. The 58 mm gear-tip circle on the KiCad User.Comments layer extends 11 mm past the PCB top edge. Section 10 of the design specification gives the enclosure datums. The preview shows the default assembly with C22, L2 and R2 unpopulated. [KiCad layout](../kicad/can-encoder.kicad_pcb) · [Top-side preview](pcb-layout-top.png)

The four Ø3.2 mm M3 mounting holes are on a 64.0 × 64.0 mm square, 3.0 mm in from each edge. J7 pin 1 is at (2.26, 8.40) mm.

J4 accepts the Qwiic cable from the left, 15.25 mm below the top edge. SW2, the two-position I²C pull-up switch, is at the top. U11 sits beside J4 to protect the external bus.

All 116 populated components are on the top. J6 is a Samtec STDC14 header at (4.70, 27.60) mm for the STLINK-V3MINIE with a separate USART2 virtual COM connection. J7 uses the CM5 controller’s 2.54 mm console pinout: 1 MCU RX, 2 MCU TX, 3 GND_ISO. J7 and TP1–TP3 use USART1. TP4 (BOOT0) and TP5 (3V3) are adjacent on top for bootloader access. The other 33 probe pads are on the back. TP1 and TP2 carry UART_TX and UART_RX. TP26 is on the back near J6.

Traces run on the top and bottom layers. The crystal connections stay on top. L2 (`In1.Cu`) carries separate `GND_ISO` and `GND_F` planes. L3 (`In2.Cu`) carries one continuous `+3V3_ISO` fill in the isolated logic area, clear of the Ø15 mm magnet keepout. The LDO output feeds the plane through a via 1.14 mm from the centre of C20 pad 1. U4’s exposed ground pad connects directly to the internal ground plane through a filled, copper-capped via.

In the field area, a separate `+5V_F` pour on L3 distributes filtered buck output power to the SN6505B transformer driver (U3) and the field side of the ISO1042 CAN transceiver (U5). A 0.35 mm top-layer trace connects C8 pad 1 to the plane through a via 1.00 mm from the pad centre. The 24 V pass-through between J1 and J2 stays on the outer layers.

Selected backside probe centres on the 70 mm layout are listed below. The KiCad PCB gives the positions of all probe pads. These coordinates are measured from the top-left board corner in the top view, with X increasing right and Y increasing down.

| Probe | Signal | X (mm) | Y (mm) |
|---|---|---:|---:|
| TP1 | UART_TX | 29.39 | 24.19 |
| TP2 | UART_RX | 19.05 | 16.70 |
| TP18 | SSI_CSN | 31.72 | 30.29 |
| TP24 | SWCLK | 25.02 | 26.39 |
| TP26 | NRST | 6.07 | 26.87 |
| TP29 | D2 anode (R7.2) | 35.47 | 53.80 |
| TP30 | I2C_EXT_SCL | 14.20 | 13.80 |
| TP31 | I2C_EXT_SDA | 11.05 | 13.50 |
| TP32 | NODE_ID0 | 27.60 | 19.50 |
| TP33 | NODE_ID2 | 22.85 | 28.20 |
| TP34 | NODE_ID3 | 25.35 | 36.45 |
| TP35 | NODE_ID1 | 34.50 | 29.64 |

KiCad 10.0.1 reports zero ERC or DRC violations, zero unconnected items and zero differences between board and schematic. Forty placements returned to their original MyParts footprints, including J1, J2 and R15. Of the 163 board footprints, 149 use MyParts, nine use the standard mounting-hole and fiducial libraries, and five use four project-local definitions. SW1–SW3 use corrected DIP-switch silkscreen. T1 uses a corrected courtyard. J3 uses a corrected STEP offset to align the pins with their holes. J5 uses the shared MyParts XH footprint and model. A netlist comparison against the preceding board retained every existing pin connection. C43 and D17 added five connections. With the former spare J5 pad removed and TP29–TP35 added, the pad and hole total is 450. The assembly BOMs group parts by their base package and orderable part number. [Project footprint library](../kicad/CANEncoder.pretty)

J1 and J2 face the bottom wall at Y = 69.55 mm, nominally 0.45 mm inside the board. Their centre lines are X = 16.00 mm and X = 40.00 mm. R15 has 2.92 mm of nominal clearance to each jack shell. Each Ø3.3 mm peg hole leaves a 4.09 mm web to the bottom edge. Check plug insertion and latch access against the enclosure wall.

C10 and C11 bypass the two field-side supply and return pin pairs on U5. The preceding termination-routing comparison is archived in [termination-routing.svg](termination-routing.svg).

The horizontal limit-loop barrier runs from Y = 27.84 to 32.56 mm. U9 is centred at (49.50, 25.35) mm and shares U8’s 180° footprint orientation. The all-layer isolation barrier maintains the 4 mm copper clearance.


### Pre-order layout changes

D17 protects J1 and D5 protects J2. C1 connects the RJ45 shells to field ground at high frequency. C43 bypasses U11 at the Qwiic connector. PA3 and PA10 have internal pull-ups in the application configuration. The four-layer board retains its ground and power planes and all populated parts on the front.

The U2 feedback path measures 2.40 mm with zero vias. C5 reaches VIN in 6.12 mm on the front. U2, C5 and C6 each have a field-ground via within 1.05 mm of the ground-pad centre. The paths from the adjacent shell lugs of J1 and J2 to C1 each measure about 4.5 mm. The CAN lines run together on the back between the jacks. The switched Qwiic supply path from U10 to J4 is 39.7 mm with eight layer changes. C43 sits at the connector-side clamp.

The populated STEP has 116 component bodies. The smallest bounding-box gap is 0.66 mm at R9/R10 and C8/D3.

The four mounting-hole keepouts extend 3.02 mm from the hole centres for Ø5.5 mm screw heads. Through-hole ground pads have thermal reliefs except J2 pin 3, which has a solid connection where neighbouring jack pins obstruct the spokes. The production stackup target is JLC04161H-3313. Confirm this option when ordering. [JLCPCB stackup table](https://jlcpcb.com/impedance)

**Fabrication:** specify filled and copper-capped via-in-pad (POFV) for U4’s exposed ground pad. Check the fabricator’s order settings as well as the KiCad via flags. Measure U4 case temperature, ambient and the isolated rail in the enclosure at sustained load. C18 and C20 use Samsung CL21B106KPQNNNE, 10 µF X7R. Its typical DC-bias curve gives roughly 4.5–5 µF at 5.0–5.5 V and about 6.7 µF at 3.3 V. Check rectifier ripple under load. [Samsung characteristic curves](https://datasheet.octopart.com/CL21B106KPQNNNE-Samsung-Electro-Mechanics-datasheet-182023444.pdf)

**Prototype tests:** use the eFuse bench checks below and check Qwiic hot-plug droop on the MCU rail. C22 remains DNP. Compare receiver noise and ESD recovery with C22 fitted and unfitted using the installed harness. Test U11 with the longest intended Qwiic cable and a representative powered-off sensor during hot-plug and ESD testing before changing the I²C series resistance. C8’s active alternative CL21A226MAYNNNE (C602037) is listed in the draft BOM.


### CAN pass-through and shell clearance

J1 pin 8 connects to J2 pin 8 through 35.85 mm of continuous 0.65 mm copper on B.Cu. The downstream bus current stays on that layer. The eFuse input taps the bus separately. With both boards loaded, measure the voltage between the two pin-8 contacts at the maximum intended downstream current.

The local design rules require 0.80 mm from RJ45 shell copper to field-ground pours and 0.50 mm to other field-ground copper. The closest surface pad pair is J2’s outer shell lug and R2’s field-ground pad, at 0.504 mm. C1’s 2 kV component rating does not establish a board withstand voltage. Test direct discharges to both shells with the production enclosure and cable shield arrangement. Monitor CAN traffic and MCU resets during and after each discharge. [IEC 61000-4-2](https://webstore.iec.ch/en/publication/68954)

R5 and C18 can be read with C5 and T1 installed. Leaders on the front silkscreen identify parts in the crowded power circuits. All 1,422 routed trace segments are horizontal, vertical, or 45°. The gear, connectors, mounting holes, and test pads retain their mechanical positions.

### Encoder eFuse bench checks

1. Power a single board at 24 V with a light load. Lower the voltage slowly and measure the voltage at the input connector when TP9 (+24V_F) shuts off. Record this unit’s falling UVLO and restart at 24 V. Apply the 100 mA Qwiic load with CAN active and the heater off. Repeat down to roughly 0.2 V above the measured cutoff (typically 18.7 V at the board). Monitor local input voltage, TP9 and TP12 (FLT) relative to GND_F. The loaded board should keep running without a fault or reset. Repeat at the intended temperature extremes and exercise the maximum heater pulse separately with the Qwiic port off.
2. On a single board at a stable 24 V, connect a controlled electronic load between +24V_F and GND_F. Measure total branch input current with the downstream RJ45 empty. Increase the load in small steps, holding each step longer than the breaker delay. Capture current immediately before TP12 asserts and TP9 collapses, then back off the load and verify recovery. Record input voltage, current, temperature and unit ID. Each result characterizes that specimen.
3. With the controller and intended daisy-chain loads powered, repeat the single-node overload downstream of that encoder’s U1. Monitor the controller’s J13 supply and the other nodes’ CAN traffic and reset state while the local eFuse trips and retries. Check at nominal and lowest operating voltage. A shared-bus shutdown fails the coordination test.
