# Designing PCBs for a Tomachie review

**For Astra and other AI assistants.** Read this before choosing parts. Revisit the relevant checklist when capturing the schematic, routing the board, preparing the upload and evaluating the report.

The goal is a board that works in its intended installation and a review that can find real problems. A high preliminary score only describes the checks Tomachie performed. The CAN encoder scored 100/100 before the detailed review raised a question about protection on the external I²C port.

## Start every project here

1. Read the project specification, design decisions, current schematic, PCB and any previous review. Identify the revision and assembly variant. Note unsaved or conflicting information before relying on an export.
2. Draw the system boundary. Include supplies, cables, other boards, enclosures, loads, grounds and service equipment. Trace each external circuit out through the connector and back to its source.
3. Start a review input log. Record what is required, what is known and what still needs evidence. Use the same names for rails and connectors in the schematic, calculations and form.
4. Before layout, reserve space for protection, bypass capacitors, isolation gaps, test access and any justified tuning options. Check package drawings while placement can still change.
5. Before submission, compare the saved design, regenerated BOMs and preliminary report. Resolve interpretation errors before paying for deeper analysis.

**Never invent a rating, change a requirement to silence a warning, or mark a finding fixed just because it disappeared.** If a required answer is unknown, explain what decision or measurement would establish it.

## 1. Record the inputs that drive the analysis

Keep a versioned file such as `reviews/tomachie-inputs.md`. Use one row per field and operating condition. Preserve previous decisions and explain changes. The [project input log](../reviews/tomachie-inputs.md) illustrates the format. Its numbers belong to that board.

| Connector, pin or net | Field and units | Proposed value | Basis and conditions | Evidence | Status or next action |
|---|---|---|---|---|---|
| J_IN, VIN | Local peak current, A | TBD | Cold start at minimum VIN, full load | Capture current versus time | Measure amplitude and duration |
| J_OUT, switched supply | External load, A | TBD | Peripheral running and starting | Exact peripheral data | Confirm fitted option |
| Field ground to logic ground | Working voltage and withstand | TBD | Installed grounding and applicable requirements | System specification | Establish each separately |

- Distinguish **required**, **manufacturer-guaranteed**, **measured**, **calculated**, **assumed** and **unknown** values. Record source revision, page or figure, conditions and units. Keep typical curves separate from guaranteed limits.
- Record the maximum local air temperature at the PCB with the enclosure closed, nearby heat sources active and the intended cooling operating. Check credible loss of cooling separately. Keep component junction limits and ambient temperature in different fields.
- Identify each operating mode, startup sequence, load combination and firmware dependency. If two loads cannot run together, document how the design enforces that exclusion, including during reset.

### Power and isolation questions

| Form topic | What to establish before entering a value |
|---|---|
| Input voltage | AC or DC, nominal and operating minimum/maximum at the connector. Record survivable excursions separately with polarity, duration and source impedance where known. |
| Continuous and peak input current | State the measurement point. Record worst sustained load, burst amplitude, duration and repetition. Include startup and hot-plug. Distinguish a local protected branch from a daisy-chain trunk. |
| Power passed through | Budget simultaneous downstream loads, cable and contact drop, copper heating and protection upstream of the board. A fuse hold rating describes the fuse. It does not establish load current. |
| Power supplied to a peripheral | Use the peripheral's operating and startup demand. Account for onboard pull-ups, indicators and discharge paths once in the rail budget. A switch's trip threshold does not predict peripheral demand. |
| Isolation | Name the two domains. Establish sustained voltage **across the barrier** and any separate dielectric withstand test, including waveform, duration and acceptance criteria. Check every crossing and the PCB spacing against the applicable requirements. |
| Derating | State the selected policy and its rationale. Check temperature, tolerance, aging, bias, pulse stress and credible faults independently of the selected profile. |

**When the form requires an unknown value**, check the system requirements and ask for the missing decision or clarification of the field. Tomachie rejected four empty isolation fields for two connectors on the encoder. That message did not establish which individual fields were mandatory. Never substitute zero, the supply voltage or a component's test rating. A one-second DC test does not establish a continuous working voltage or a longer AC withstand rating. Keep any explicitly approved comparison scenario separate from design requirements.

## 2. Make the schematic readable by people and software

### Symbols, footprints and BOM

- [ ] Give every fitted component a stable reference, electrical value with units, exact manufacturer, orderable manufacturer part number (`MPN`), footprint, package type and datasheet. Keep distributor codes such as `LCSC Part` separate. Preserve suffixes for package, grade, tolerance and pinout.
- [ ] For resistors, capacitors and inductors, put just the magnitude and unit in KiCad's `Value` field. Tomachie v5.232 could not parse `4.7nF Y2` on WX-CAN. Use `4.7nF` and preserve the safety class, voltage and tolerance in separate fields or the description. Keep critical ratings visible on the sheet and available to purchasing.
- [ ] Include applicable voltage, power, tolerance, dielectric and temperature ratings. Check the selected part against its ordering table. A matching family name or nominal capacitance is insufficient for a substitution.
- [ ] Verify every symbol pin and footprint pad against the package drawing. Name pins by function. Check pin 1, orientation, cathodes, exposed pads, shield tabs, duplicate pins, NC pins and pads the manufacturer requires you to omit.
- [ ] Assign electrical types by function. An `OUT` pin can be a signal or a power output. Investigate library warnings before changing pin types, adding power flags or suppressing ERC.
- [ ] Mark do-not-populate parts with the structured DNP attribute. Document default switch positions and mutually exclusive options. Check the actual assembled circuit for every supported variant.
- [ ] Keep reusable symbols and footprints available to the project. Verify that updating from the library preserves the selected part, pin mapping and fields on a fresh checkout.

### Write notes Tomachie can associate with the circuit

Use searchable schematic text on the relevant sheet. **Name the reference, pin or net in the text.** Tomachie's preliminary report says it does not infer the subject from a note's position. Put the decisive fact on the sheet even if a longer calculation lives in a design document. Remove superseded notes.

These examples demonstrate the level of detail to supply. Replace the example values and references for each project.

```text
J1.8 and J2.8 carry CAN_V+ through the board. U1 protects only
the local branch. Check the connector and trunk for the chain load.

C8 = Samsung CL21A226MAQNNNE, 22 µF nominal.
At +5V_F = 5.07 V, estimated effective capacitance is 9.7 µF
typical from Samsung's DC-bias curve, section 3, graph 3.

J5.1 receives isolated 24 V from the external DDR-60L-24.
U8 and U9 each share a loop with a drive input containing 4.7 kΩ.
A return short to INCOM bypasses that resistor. Fault protection open.
```

For rail metadata, Tomachie v5.232 suggested `VOLTAGE_NOM`, `VOLTAGE_MIN`, `VOLTAGE_MAX` and `VOLTAGE_EXCURSION_MAX` on a net class directive. Check support in the chosen editor and verify the parsed values in the preliminary report. Keep the schematic notes and input log consistent if metadata is unavailable.

## 3. Check the electrical design before routing

- [ ] **Power path.** Trace every rail from the input through protection, switches, converters, transformers and rectifiers to its loads. Include quiescent current, efficiency, dropout, cable drop and losses. Estimate converter input current using `Iin ≈ Pout / (Vin × efficiency)` plus losses omitted from that efficiency figure. Check low input voltage and high load together.
- [ ] **Unregulated rails.** Check the voltage at each downstream IC during cold start, maximum input and minimum load, including when a switched load is disconnected. Compare steady operation and transient peaks with the corresponding datasheet limits.
- [ ] **Pull-up audit.** Trace the current path before adding a resistor. For a logic output, identify what sets the inactive level in each power state. An LED and its series resistor can already provide the load for a sinking output. A boost converter's `SW` pin can be the internal MOSFET drain connected to the inductor and diode. Check the application circuit before treating it as a logic output.
- [ ] **Protection.** Compare legitimate load peaks with minimum trip limits and timing. Check worst fault energy against component survival using maximum trip delay. Include faults upstream of the local protector. A slow resettable fuse can protect wiring while an LED in the same path fails first.
- [ ] **Capacitors and magnetics.** Use effective capacitance at operating bias and temperature. Check regulator stability, ESR, ripple, inductor saturation and transformer winding currents. Record missing data. Evaluation-board output current alone cannot establish winding RMS ratings.
- [ ] **MCU and interfaces.** Verify exact package, alternate functions, boot straps, reset states, pin limits, aggregate GPIO currents and firmware configuration. Check power sequencing, unpowered peripherals, back-power paths and rail discharge. For I²C, calculate combined pull-ups, low-level voltage and rise time with the intended cable and peripheral.
- [ ] **Transient protection.** Compare the actual pulse waveform, polarity and current with the protector's clamp data. Verify the receiver's pin structure, injection limits and powered-off behaviour. A series resistor needs a current path to develop a voltage drop. Do not assume an internal clamp diode exists.
- [ ] **Fault behaviour.** Trace open switches, broken wires, shorted returns, reverse connections, loss of power and failed protection parts. Check what both the controller and external equipment observe. Reject any change that can bypass a required interlock. Record unresolved faults for controlled testing.

## 4. Check the physical current paths

- [ ] Place the smallest local bypass at the supply pin it serves. Follow the complete pin–capacitor–return loop, including vias and plane breaks. Check every supply, analog reference and exposed pad against the manufacturer's guidance.
- [ ] Route exposed signals from the connector to the protection pads before branching to the rest of the board. Keep the clamp return short. Check both sides of the PCB. A nearby protector on a long stub can be ineffective.
- [ ] Minimize switching loops. Keep switch nodes away from feedback, clocks, sensors and communication pairs. Follow return planes under signals, especially through layer changes. Check differential-pair geometry with the actual stackup.
- [ ] Check creepage and clearance across every layer, pad, via, pour, mounting hole and metal enclosure feature. Document shield, drain, signal return and chassis connections separately. Include temporary ground paths through debuggers and test instruments.
- [ ] Check access to rails, references, reset, programming and diagnostic nodes with the intended probe or fixture. Account for installed connectors and mechanical obstructions. Keep useful debug points even if they add little automated coverage. Avoid test stubs on sensitive signals.
- [ ] Inspect the assembled orientation, silkscreen, polarity marks, connector mating space and mechanical clearances. Refill copper, save the board and inspect the resulting return paths after every routing change.

### Plan test access before placement

| Circuit | What to check |
|---|---|
| Power rails and returns | Map each rail to a probe and a return in the same domain. Include both sides of an isolation barrier. Where voltage drop or startup matters, plan measurements at the source and load. |
| Controlled indicators | Identify the LED terminal Tomachie evaluates. For an active-high LED fed through a series resistor, reserve access between the resistor and anode. Exercise the driver and observe the pad with a high-impedance probe. Driving the pad directly bypasses the resistor. Verify always-on indicators separately. |
| Protection and filters | Identify the exact joint a test must detect as open. A pad beyond a ferrite bead can show the expected voltage with a TVS cathode unsoldered. Agree on probe access, inspection or an unpowered test with the assembler and validate detection with a known fault. |
| Feedback and clocks | Check whether the probe can reach an existing lead. Consider probe capacitance, leakage and stub length before adding a pad. Prefer an output measurement or a functional test when it answers the same question. |

For exposed copper pads, verify mask openings, paste exclusion, probe diameter, pitch and clearance with the board assembled. Export a probe map with reference, net, measurement return, board side, coordinates and origin. Mark the viewing direction.

## 5. Prepare a consistent review package

Run the project's normal checks. For KiCad 10, run this example from the directory containing the `.kicad_pro` file. Change the base name for each project. The commands use a fresh directory for each run and leave the design files unchanged.

```sh
(
  set -e
  project="can-encoder"
  cli="${KICAD_CLI:-kicad-cli}"
  if ! command -v "$cli" >/dev/null 2>&1 && [ -x /Applications/KiCad/KiCad.app/Contents/MacOS/kicad-cli ]
  then
    cli="/Applications/KiCad/KiCad.app/Contents/MacOS/kicad-cli"
  fi
  "$cli" version
  out=$(mktemp -d ../review-checks.XXXXXX)
  printf 'Review files in %s\n' "$out"
  "$cli" sch erc --format json -o "$out/erc.json" "$project.kicad_sch"
  "$cli" pcb drc --refill-zones --schematic-parity --format json -o "$out/drc.json" "$project.kicad_pcb"
  "$cli" sch export netlist --format kicadxml -o "$out/net.xml" "$project.kicad_sch"
  "$cli" sch export pdf -o "$out/schematic.pdf" "$project.kicad_sch"
)
```

Read the reports. A successful command alone does not establish a clean design. Review exclusions, warnings, unconnected items and schematic parity. The [KiCad CLI documentation](https://docs.kicad.org/10.0/en/cli/cli.html) explains that `--refill-zones` alone does not save the refill. Save the final board in KiCad before packaging it.

1. Regenerate the full and assembly BOMs. Expand grouped references and compare each designator, quantity, value, MPN, supplier code, footprint and DNP status against the netlist and PCB. Account explicitly for mechanical items, fiducials and test points.
2. Inspect the exported PDF at readable scale. Check note placement, label collisions, polarity, legibility and all hierarchical sheets. Compare changed nets pin by pin with the previous revision.
3. For a single variant, submit **one fitted BOM** covering every installed part, including externally sourced and hand-fitted items. Exclude DNP parts and bare-board features. Keep the full inventory and supplier-specific order lists outside the ZIP. On WX-CAN, comparing those lists separately produced six DNP discrepancies and two apparent omissions.
4. Build a fresh ZIP from one saved revision. For KiCad, include the `.kicad_pro`, root and child `.kicad_sch` files, current `.kicad_pcb` for layout analysis and applicable `.kicad_dru` rules. Preserve relative paths. If Tomachie cannot retrieve a datasheet, put the exact PDF in the project's `datasheets/` folder when permitted. Exclude backups, alternate projects, stale analyses and confidential material outside the approved scope.
5. Extract the ZIP into a clean directory. Repeat ERC, DRC and schematic parity checks there. Compare the extracted netlist's reference, pin and net assignments with the approved design. Record the revision, variant, tool version and archive checksum. Check [Tomachie's current upload instructions](https://www.tomachie.com/en/index.html) before submitting. Obtain authorization before uploading a design or placing a paid order.

## 6. Read the preliminary report before ordering enrichment

- [ ] Reconcile sheet names, device counts, DNP list, connector pinouts, rail sources, isolation boundaries and BOM differences. If counts differ, compare actual pin membership and counting conventions before declaring a wiring fault.
- [ ] Check which notes Tomachie extracted. Confirm that the right component or net appears in each note. Look for missing datasheets, truncated MPNs, unrecognized packages and skipped checks.
- [ ] Cross-check the power coverage table against the full test-point inventory, KiCad netlist and PCB pads. On WX-CAN, v5.232 flagged two rails whose pads appeared in the inventory. Check how power symbols and global labels on different sheets were grouped. Add a second pad when it serves a measurement need. Document any remaining report discrepancy.
- [ ] Review generated test points and markup separately. Compare each proposed reference and net with the final routed design before creating a fixture. On WX-CAN, Tomachie proposed `TP53` for `BOOST_FB`. The routed board uses `TP53` for `+5V_ISO`. Regenerate the probe map and retire stale test instructions whenever assignments change.
- [ ] Check switch contact pairs against the manufacturer's drawing and footprint. Distinguish commons, throws and mechanical tabs. Trace each switch position with the selected DNP options. For grounded configuration inputs, test with the switch open before exercising each pole. Never drive a closed contact high.
- [ ] Compare the protection table with every external port and service connector. List any omitted paths for manual review. Check which fitted packages the inspection model recognized and whether the assembler can see the joints it credits.
- [ ] Recheck **every prefilled value** against the input log, including units, peaks, isolation, ambient temperature and derating. Capture the values actually submitted. Record outstanding assumptions and the review sections requested.
- [ ] Correct material parsing or revision errors before commissioning analysis. Where appropriate, request power, functional, EMC/ESD and PCB analyses. Check that the returned results actually cover the intended rails and interfaces.

## 7. Evaluate findings and close the loop

Save the report version and date with the reviewed design. Match repeat findings by circuit, device and failure mode because section numbers can change. Include separate layout and power-integrity results. Check modeled loads, missing rails, default values and unsolved cases before relying on a pass.

Keep the preliminary score, solder-joint coverage and estimated defect escapes separate. Record the joint count, assumed defect rates and inspection methods behind each estimate. Check uncovered opens and shorts individually, even at 100/100. Report a locally corrected score item as **rescore pending** until a fresh run confirms it.

For each finding, trace the actual pins and copper, read the exact device datasheet, reproduce the calculation and check the proposed remedy for side effects. For example, ST's [GPIO guidance, page 12](https://www.st.com/resource/en/application_note/an4899-stm32-microcontroller-gpio-hardware-settings-and-lowpower-consumption-stmicroelectronics.pdf#page=12) explains why assuming a diode to VDD on an STM32 FT input can invalidate a clamp-current calculation.

Record one row per finding. Keep severity separate from resolution.

| Report and ID | Circuit and failure mode | Evidence and decision | Change and verification | Remaining work |
|---|---|---|---|---|
| Encoder 11.3.1, Low | J4 transients reaching U6 | FT input model checked. Added series impedance. | R37/R38 fitted in design, SDA rerouted through U11, ERC and DRC clean | Verify I²C levels, timing and ESD recovery on hardware |

Use **Open** for unresolved risks, **Changed, test pending** for implemented remedies awaiting measurements, **Verified** for a defined check with passing evidence, and **Retain by design** for an intentional choice with documented justification. Record a **Report error** only when evidence disproves the claim. Keep any valid underlying risk open.

After edits, repeat the affected checks and refresh the BOMs, schematic PDF, layout outputs and input log. In the handoff, state separately whether the design is ready for another review, prototype fabrication or release. List each outstanding test with its conditions, expected result and responsible person.
