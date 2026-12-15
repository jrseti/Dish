# WX-CAN weather node: design spec (pointer)

Full spec (living doc): https://claude.ai/artifact/Ct93BSNZHx8kZgqvLNscYK, started 2026-12-03.

Key decisions so far:
- Board: 50 × 50 mm with an M3 hole in each corner, 3.5 mm from each edge. 4-layer, parts on the top side only. No enclosure; it mounts on standoffs next to the controller board in the shielded utility box.
- Floorplan:
  - J1 and J2 side by side on the top edge, SW4 on the left edge, SW3 on the right edge.
  - The isolation gap runs across the board about 30 mm down, with T1 and the ISO1042 straddling it.
  - The isolated zone holds the MCU, RS485, sensor power, an edge-slotted SHT45, and J3 (4-pos, 3.81 mm pitch) on the bottom edge.
  - The bottom-left hole is the chassis lug for the GND_ISO bleed network. The other three holes are unconnected.
  - Fallback if placement won't close: 50 × 60 mm.
- On/off switch: same circuit and part as the cm5-servo-dish-controller.
  - SW4 is SS-12F49-G050 (LCSC C2876010): vertical, through-hole, 24 V / 1 A.
  - SW4 drives the gate of Q20 (SQJ457EP P-FET), which sits between bus CAN_V+ and a new CAN_V+_SW net.
  - Gate network: R20 100k gate-source, D20 BZT52C15 clamp, R21 47k to GND_F. SW4 shorts gate to source = off.
  - The dish board's reverse-polarity FET is omitted, because the TPS26600 already blocks reverse input.
  - CAN_V+_SW feeds U1 IN, the R3 divider and the fault-LED supply. D1 and C2 stay on the bus side, so the pass-through stays live with the switch off.
  - An "off" node still draws about 0.5 mA through R21.
- MCU: STM32G431CBT6 (LQFP48). FDCAN1 on PA11/PA12, USART2 on PA2/PA3 with hardware DE on PA1. 8 MHz HSE.
- Three encoder-board sheets (rev 1.4) are copied unchanged, except for the on/off switch:
  - can.kicad_sch: ISO1042DWR, PESD2CANFD27V, split termination on SW3. The bus runs at 500 kbit/s.
  - bus_power.kicad_sch: 2 × X12ADGWA3DY1027 RJ45 (LCSC C2916453, CiA 303-1 pinout), SMBJ28CA, TPS26600 eFuse (UVLO 20 V, OVP 27.8 V, 146 mA breaker), LMR51606 making +5V_F.
  - iso_power.kicad_sch: SN6505B + MXPP6-3K6110 making +5V_ISO, TLV76733 making +3V3_ISO. T1 was checked against its datasheet.
- Added for this board: a THVD1450 RS485 transceiver, a TPS61040 boost to 12 V for the sensor with a P-FET switch, SM712/SMAJ18A/PTC protection, and an SHT45 for box climate (CAN frame 0x5N4).
- Bus: 21.6–26.4 V, 500 mA total. This node draws about 25 mA typical and 45 mA peak.
- Sensor run: at most 7 m, protected by a Citel DLA2-24D3 arrestor at the box.
- CAN IDs: there is no bus-wide ID scheme yet. The 0x5N0–0x5N9 map is a placeholder.

Open: the RJ45 body size against the footprint courtyard (floorplan assumes 15.9 × 21.3 mm), the CAN ID scheme, the sample point, and the sensor bench tests.
