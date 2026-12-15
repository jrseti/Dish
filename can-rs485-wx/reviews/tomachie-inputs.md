# WX-CAN review inputs

Revision B · 2026-12-15 · default SEN0657 assembly · KiCad 10.0.1

Use the local WX-CAN Design Spec, revision 106, for intended installation and operating conditions. The estimates below come from its Power and Field wiring sections. Revision B supersedes the original outline and debug access instructions. The [preliminary design review](tomachie-review.md) covers the 97/100 submission and local corrections. The [following review](https://tomachie.com/v/17ae0277000bece751b8755eab3f2bbf5bc9) scored 99/100 and confirmed the C49, indicator and rail corrections. The [TP55 review](https://tomachie.com/v/bd1318aacc149ef55e65106b44981f4d9c06) scored 99/100. Section 14.13.2 listed JP1 pin 1 as the only pin without either open or short coverage. The TP56 revision awaits a new review. Prototype tests remain open.

## Revision B changes

- TP56 probes TERM between R25 pin 2 and JP1 pin 1. The [probe map](probe-map.pdf) includes the revised TP47 and TP54 positions. The board uses TP56 for termination testing. BOOST_FB has no dedicated pad.
- With the board powered off, discharged and disconnected from the sensor cable, check continuity from TP56 to TP48 (B) through the intact copper bridge. Check for approximately 120 Ω from TP47 (A) to TP56 across R25. Parallel paths can affect the in-circuit reading. JP1 has no paste or fitted component.
- TP55 gives direct access to FUSED_12V at D11 pin 1 (cathode), after F1 and before FB2. Probe the front pad between F1 and Q2 against TP54 (GND_ISO). With the sensor supply enabled, expect about 12 V. Compare with TP20 after FB2 and TP21 at the divider output (TP55 divided by six).
- A normal rail reading is possible with an open D11 joint. With power removed and the board discharged, check continuity from TP55 to the metal cathode terminal of D11 itself. Probing the PCB land alone would bypass the solder joint.
- RS485 termination is enabled by default, superseding the unpopulated option in the revision 106 design spec. R25 is 120 Ω. The normally closed JP1 copper bridge connects R25 across A and B on the transceiver side of R23 and R24. The nominal DC path at J3 is 140 Ω through these three resistors alone. Check the SEN0657 for existing termination before adding a far-end resistor.
- +3V3_ISO enters the MCU sheet through a hierarchical input. All 16 supply pins on the sheet use that input, including the four U6 supply pins wired together.
- GND_ISO enters the MCU sheet through a hierarchical input. Sheet-local ground symbols connect all 29 return pins to that input. C23–C27 share the +3V3_ISO bypass rail. FB1 feeds the VDDA filter formed by C28 and C29.
- Job 6c9bba72 identified footprint naming as the remaining score item. The [IPC footprint map](ipc-footprints.csv) records the changes for 48 references including DNP options R29 and R30. The three connector families J1/J2, J3 and J7 retained their manufacturer or header names. Tomachie grouped them separately with unknown compliance. The names describe the packages. They do not certify land pattern dimensions or guarantee inspection coverage.
- SW1 uses a J-leaded outline. SW4 uses a single inline outline for its three switch contacts, with two additional mechanical tabs on pads 4 and 5. The TP55 review recognized the SW1 and SW4 package names.
- The SOT-23 parts share the original land pattern. The two names distinguish the [AO3401A outline](https://www.aosmd.com/sites/default/files/res/package/SOT23.pdf) from the [SM712](https://www.lcsc.com/datasheet/C7420375.pdf) and [MMBT3904](https://www.lcsc.com/datasheet/C20526.pdf) outlines. See the [surface mount naming guide](https://www.cskl.de/fileadmin/csk/dokumente/produkte/pcbl/IPC-7351B_Footprint_Naming_Convention.pdf) and [through-hole naming examples](https://www.pcb-3d.com/wordpress/tutorials/ipc-7251-naming-convention-for-through-hole-3d-models-and-footprints/).


- After job 47f2115b, the board gained TP50 (CAN_ACT_A), TP51 (RS_ACT_A), TP52 (STATUS_A), TP53 (+5V_ISO at the boost input) and TP54 (GND_ISO). Use this [probe map](probe-map.pdf) for the revised layout. The vendor proposal assigned TP53 to BOOST_FB. That assignment does not apply here.
- C49 uses 4.7nF in Value and carries the Y2 rating separately. The [Vishay VY2 ordering table](https://www.vishay.com/docs/28535/vy2series.pdf) gives 300 VAC Y2, ±20% and 7.5 mm lead spacing for VY2472M49Y5US63V7. The component test specification does not establish system withstand.

- The upright dog and UFO logo on the front silkscreen sits between U5 and C22. The grouped vector artwork measures 5.60 × 7.92 mm. The finest details may merge in printing.

- The silkscreen update adds editable reference designators to all 188 footprints. Letter width and height are both 0.8 mm with 0.1 mm strokes. There are 86 front references and 102 back references opposite the corresponding parts in crowded groups. All components and test pads remain on the front. The [two-sided silkscreen preview](silkscreen.pdf) shows the front on page 1 and the back as viewed from behind on page 2. Solid pads indicate solder mask openings in this preview. Confirm the 0.1 mm stroke with the board fabricator.

- The 60 × 60 mm outline puts the mounting holes on a 53 × 53 mm square. The right two holes moved 10 mm to the right from Revision A. Check the standoff pattern before ordering.
- J1 and J2 face the top edge. The XKB X12ADGWA3DY1027 drawing on page 1 places the front face 5.29 mm ahead of the locating posts. At y = 6.17 mm the posts give 0.88 mm nominal inset. The library STEP model uses the X12ADH variant and agrees on front setback. Use the X12ADG drawing for production checks. The Phoenix J3 model extends 8.00 mm from the pin line at y = 51.00 mm, leaving 1.00 mm at the bottom edge. These dimensions apply to the board connectors alone. Allow additional space for plugs, cable bends and latch operation.
- All 53 test points are exposed 0.8 mm pads on F.Cu with front mask openings and no paste. The minimum centre spacing is 1.92 mm between TP16 and TP24. Use [the probe map](probe-map.pdf) and [coordinates](test-points.csv), viewed from above with the RJ45s at the top. Reference field measurements to TP43 and isolated measurements to TP3 or TP54. TP10 and TP11 require EFUSE_RTN at R6 pin 2. Keep the two ground domains separate when attaching instruments.
- J7 matches the encoder's vertical 2.54 mm BOOMELE header, C49257. From left to right, pin 1 is PA10 RX (TP2), pin 2 is PA9 TX (TP1) and pin 3 is GND_ISO (TP3). Use a short, isolated 3.3 V logic UART adapter at 115200 baud. Cross TX and RX, leave adapter power disconnected and disable its outputs when the board is off. J7 connects directly to the MCU without an external ESD clamp. Reserve it for local service inside the enclosure. Do not connect RS-232, 5 V signals or permanent field wiring.
- J3 pins 3 and 4 route through R23 and R24 to the D10 clamp pads before U10. D10 has a nearby ground via. The CAN trunk runs between J1 and J2 with branches to D5 and D17. Check residual transients at both CAN ports and U10 with the intended cable and arrestor. PCB connectivity alone cannot verify clamping performance.

| Connector or net | Operating condition | Value | Basis | Next check |
|---|---|---|---|---|
| J7 pins 1 and 2 | Local USART1 service | 3.3 V logic, 115200 baud | Same pin order as the encoder | Check UART idle, unpowered state and ground isolation |
| J1 and J2 pin 8 | DC input to pin 3 or 7 | 21.6 to 26.4 V, nominal 24 V | Required | Check at far end of chain |
| J1 to J2 | Shared trunk current | 0.5 A maximum total | System budget | Check simultaneous loads, cable drop and upstream protection |
| CAN_V+_SW | Local steady load | Around 25 mA at 24 V | Estimate | Measure with Modbus and CAN active |
| CAN_V+_SW | Local peak | Around 45 mA | Estimate | Capture duration, duty and inrush separately |
| CAN_V+ | SW4 off | About 0.51 mA at 24 V | Calculated through R21, excluding leakage | Check pass-through with local power off |
| U1 | Electronic breaker | 146 mA typical, auto-retry | R6 = 68 kΩ, MODE open, 12/68 − 0.03 A | Check trip and retry on prototype |
| U1 | UVLO and OVP | 20.0 V and 27.8 V nominal | R3 to R5, spec | Check tolerance across temperature |
| +5V_F | Normal and peak | 5.16 V, 95 and 175 mA | R9/R10 = 120 kΩ / 22 kΩ, estimated loads | Verify buck ripple, C8 bias and switching loop |
| +5V_ISO | Normal and peak | Around 5.3 V, 70 and 80 mA | Unregulated secondary, estimated | Capture cold start, minimum load and maximum input voltage |
| +3V3_ISO | Normal and peak | 3.3 V, 40 and 45 mA | Estimated including status LEDs | Verify VDDA, UART idle, reset and HSE startup |
| BOOST_12V | Boost enabled, PB5 low | 12.02 V nominal before Q1 | 1.233 × (1 + 1050/120) | Check light-load overshoot and hot plug |
| J3 pins 1 and 2 | SEN0657 running | Switched 12 V, under 10 mA expected | ≤7 m via DLA2-24D3, F1 hold 50 mA | Measure startup demand and cable-end voltage |
| SENS_ADC | After F1, before FB2 | About 2 V for 12 V | 100 kΩ / 20 kΩ, 100 nF | Check offset, settling time and power-down behavior |
| J3 pins 3 and 4 | Half-duplex A and B | 4800 baud, 8N1, address 1 | USART2 hardware DE, receiver always on | Handle echo and allow 200 ms between polls |
| J1 and J2 pins 1 and 2 | CAN H and L | 500 kbit/s, target 120 Ω differential | ISO1042, split 2 × 60.4 Ω at end nodes | Verify timing, sample point, waveform and final IDs |
| Field to logic | Sustained potential across barrier | Unknown | Functional isolation | Establish maximum installed ground difference |
| Field to logic | Dielectric withstand | Unknown | No system acceptance test specified | Establish waveform, voltage, duration and leakage criteria |
| J1 and J3 | Transients and surge | Unknown | D1, D5, D17, D10, D11 and upstream arrestor | Validate residual clamp voltages, energy and return path with installed wiring |
| PCB ambient | Closed utility box at full load | Unknown | Maintain at least 10 mm from servo-drive heatsinks | Record local air and component temperatures |
| PCB ambient | Cooling failure | Unknown | No measured derating profile | Resolve temperature limits and derating policy before release |

## Design decisions and checks

- The encoder 1.4 reference used 56 kΩ for R6. The weather node uses 68 kΩ for the required breaker setting. U1 pin 7 has internal bias and TP8 access. Preserve the separate RTN and GND_F connections. See [TI TPS2660, section 9.3.5.1.2, equation 4](https://www.ti.com/lit/ds/symlink/tps2660.pdf).
- U1 through U5 retain their reference identities. U6 is the STM32G431CBT6. SW1 closed sets the corresponding PB12–PB15 input low with firmware pull-ups enabled. Use J4 for Tag-Connect SWD. TP1, TP2 and TP3 provide UART TX, RX and isolated ground.
- R32 is Yageo RC0402FR-071M05L, 1.05 MΩ, C477184. Confirm U11 VIN stays within its 1.8–6 V operating range, including at no load. See [TI TPS61040 electrical characteristics and feedback divider](https://www.ti.com/lit/ds/symlink/tps61040.pdf).
- SW4 disconnects the local branch via Q20. J1/J2 and the input clamp stay live. SW3 closes both poles at a CAN endpoint only. R13 and R14 bypass L2. Remove both before fitting the choke.
- Fit R25 and leave JP1 intact. To disable termination, cut the copper link between the two JP1 pads. To restore it, bridge the pads with solder. Leave R2, C22, L2, R29 and R30 unpopulated. R29 and R30 provide optional idle bias. PB5 defaults low through R39.
- J1 and J2 pin 6 pass through separately from the shells. R1 and C1 reference the shells to GND_F. H4 is the plated chassis lug. Use a conductive standoff. R48 and C49 couple GND_ISO to chassis. H1–H3 are unplated. End the sensor shield at the external arrestor. Avoid bridging the isolation barrier through service equipment.
- Mounting centers are x = 3.5 and 56.5, y = 3.5 and 56.5 mm. Keep y = 30–34 mm free of copper on every layer. T1, U5 and optional C22 span this strip. Confirm actual package creepage, standoff hardware and system isolation requirements before fabrication.
- The proposed 1.6 mm stack has 35 µm outer copper, 15.2 µm inner copper, 0.22 mm outer dielectric layers and a 1.024 mm core. The CAN trunk beneath the jacks has 0.16 mm traces and 0.24 mm edge gap. A 2D electrostatic estimate for a straight section gives about 120 Ω differential with assumed FR4 Dk 4.1, mask Dk 3.5 and 0.20 mm coplanar ground clearance. Breakouts, protection, branches and layer changes vary. Obtain the fabricator's impedance calculation and approved stackup.
- In1 carries separate return planes. In2 distributes field and isolated power, with a separate CAN reference area and wide 24 V pass-through. Outer layers carry signals and ground fills. The design adds 98 ground stitching vias. U12 sits on a slotted, pour-free tongue, about 20.1 mm center to center from U6. Verify sensor bias in the closed box.
- Verify the fit of both RJ45 bodies and latches, the vertical slide switch travel, DIP access, Tag-Connect probe clearance and the mating J3 plug in the installed enclosure. Review polarity against the actual assembly preview. Verify boost and rectifier loop behavior, local bypass adequacy and TVS return impedance on the prototype.

## Diode and LED polarity

Pin 1 and pad 1 are the cathode (K or −). Pin 2 and pad 2 are the anode (A or +). The top silkscreen dot marks pad 1 on each of the following parts.

- LEDs D2, D4, D8, D9, D12 and D13 use the local WX symbols and LED footprint.
- Diodes D3, D6, D7, D11, D14 and D20 use the same polarity convention.

The [polarity table](diode-polarity.csv) lists each net and pad centre in millimetres from the top-left board corner, looking down at the component side with the RJ45 connectors at the top. Match the package cathode mark from the manufacturer's drawing to pad 1 in the assembly preview. The design checks cover the symbols, netlist, pads and silkscreen. Physical placement still needs assembly verification.

D1 is a bidirectional TVS. D5, D10 and D17 have three pins and retain their device-specific pinouts.

## Review files

Open can-rs485-wx/kicad/can-rs485-wx.kicad_pro in KiCad 10. In the review archive, extract both the can-rs485-wx and parts directories side by side. The schematic PDF has seven pages. The board PDF shows F.Cu, In1.Cu, In2.Cu, B.Cu, front and back legend, and front fabrication at 3× from the front. Back text appears reversed in this view. Use the front probe map to identify the numbered pads. The silkscreen rings mark the contact locations.

The full BOM lists 188 references, including 59 board features, five DNP parts and 124 fitted items. The JLC BOM covers 123 items including C49, [Vishay VY2472M49Y5US63V7, LCSC C3287114](https://www.lcsc.com/product-detail/C3287114.html). C49 uses a radial through-hole footprint with two 1 mm drills on 7.5 mm centers. Source [Phoenix Contact 1803293](https://www.phoenixcontact.com/en-pc/products/printed-circuit-board-connector-mc-15-4-g-381-1803293) for J3 separately. Confirm lead pitch, lead forming and required capacitor test rating. Supplier availability can change.

### Shared and board-specific libraries

The working project resolves MyParts from the Dish parts submodule using `${KIPRJMOD}/../../parts/myparts.kicad_sym` and `${KIPRJMOD}/../../parts/myparts.pretty`. This revision was verified against branch `ipcnames` at commit `af6f6bfee9892bf52b005f7311b2cd30eb8155e7`. For a fresh checkout, verify that parts contains this revision or a compatible successor. The previous Dish gitlink at 347c5eb3 lacks 17 of the required symbols.

Use KiCad's standard libraries for the stock parts. WX.pretty holds the local board variants. WX_KiCad.pretty holds six KiCad land patterns under IPC names. Keep the library prefix when updating assignments. WX:RESC1005X40N for R9 and R10 and WX_KiCad:RESC1005X40N for the other 0402 resistors have different pad sizes and spacing. U11 uses MyParts:SOT95P280X145-5N directly. When refreshing SW4 from MyParts, retain its board-specific footprint assignment. For example, the shared LED symbols use pin 1 as the anode. The WX LED symbols and footprints use pin 1 as the cathode. J7 also uses a local symbol with named passive pins. Its physical header comes from MyParts.

The review file can-rs485-wx-rev-B-TP56.zip includes a subset of shared symbols and footprints under parts for use outside the repository. Keep the full parts submodule in the working tree. The upload archive includes one fitted BOM with all 124 parts, including J3 and C49. Keep the full inventory and purchasing files in the working project. The review PDFs are in the local reviews directory.

Existing MYPARTS and MYPARTS_DATASHEETS environment paths are still used for optional external models and datasheets. KiCad standard libraries supply the power flag. The JSON reports list the active checks and ignored categories inherited from the reference project. No individual ERC or DRC exclusions were added.

## Verification status

The saved board passes KiCad 10.0.1 ERC and DRC under the project settings. There are no unconnected items or schematic parity differences. All 464 previous pin assignments are unchanged. TP56 brings the total to 465. Compared with the TP55 revision, only the front copper, front mask and two silkscreen layers changed in the 11 Gerber plots. TP56, C31 and C33 have their reference text on the back. The board audit checked the layer, net, value, footprint, assembly status, manufacturer and supplier fields against the schematic, as well as all four layers of the 4 mm isolation strip. The routing check found no right-angle bends along uninterrupted tracks away from pads and junctions.

This package is ready for review. Prototype fabrication and production release remain subject to the following checks. Suggested owners are roles pending assignment.

| When | Owner | Check and expected result |
|---|---|---|
| Before ordering | Mechanical | Confirm mating drawings and tolerances for J1, J2 and J3. Bodies stay inside the board outline, plugs seat and latch, and switches and service probes remain accessible. |
| Before ordering | PCB designer and fabricator | Confirm the stack and 120 Ω CAN target, manufacturing clearances, H4 hardware and the required isolation dimensions. Check placement and polarity in the assembly preview. |
| Before qualification | System designer | Define the working and withstand voltages, environmental limits, surge conditions and acceptance criteria for the installed system. |
| On a prototype | Hardware and firmware | Verify the rail and startup conditions in the table above. Exercise CAN and RS485 with the intended harness and terminations. Verify 115200 baud UART in both directions, no back-powering, probe access with connectors fitted and sensor accuracy at operating temperature. |
| Before release | Hardware and test | Verify switching ripple, surge residuals, isolation and enclosure temperatures against the agreed limits. Record actual measurements and the external review findings for this revision. |
