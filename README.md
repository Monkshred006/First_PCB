# SN74LS90 decade counter breakout

A two-layer KiCad breakout for the Texas Instruments SN74LS90N. The board brings both clocks, the asynchronous reset and preset inputs, and all four count outputs to two through-hole headers. A surface-mount BCD selector lets QA clock the divide-by-five section for decimal counting. A power LED indicates that the supply is present.

![3D view of the breakout board](Images/Assembly.png)

[Front copper and silkscreen](Images/PCB-front.svg) · [Rear copper and outline](Images/PCB-rear.svg) · [Rear 3D render](Images/Assembly-rear.png)

The current SMD design has a 45.72 × 31.335 mm outline and nominal 1.6 mm board thickness. This is the proposed Rev 5 hardware snapshot. The native schematic title block still reads Rev 3.

## Pinout and operation

| Pin | J1 | J2 |
|---:|---|---|
| 1 | CKB | CKA |
| 2 | R0(1) | QA |
| 3 | R0(2) | QD |
| 4 | **+5 V** | **GND** |
| 5 | R9(1) | QB |
| 6 | R9(2) | QC |

Apply regulated +5 V at J1.4 and ground at J2.4. Share this ground with the clock source and external logic. Drive all unused inputs to defined levels. For normal counting, ground both R0 and both R9 inputs. To initialize at zero, assert both R0 inputs with R9 inactive, then release them before resuming the clock.

For standard BCD counting, close the onboard selector to connect QA to CKB and apply a falling-edge clock to CKA at J2.1. Read the outputs in the order QD, QC, QB, QA for decimal counts 0–9. With the selector open, clock CKA alone for divide-by-two at QA or CKB alone for divide-by-five at QD/QC/QB. Keep the unused clock input at a defined level.

## Circuit and device limits

The SN74LS90N is a 14-pin low-power Schottky TTL ripple counter. Its supply pins are 5 (VCC) and 10 (GND), and package pins 4 and 13 are NC. The 100 nF capacitor provides a local switching-current path. The 1 kΩ resistor limits current in the power LED branch. The LED monitors the supply. The bottom ground plane and ground vias provide return paths.

| SN74LS90 parameter | Datasheet value |
|---|---|
| Recommended VCC, free-air temperature | 4.75–5.25 V, 0–70 °C |
| Input thresholds | LOW ≤ 0.8 V, HIGH ≥ 2.0 V |
| Output levels | HIGH ≥ 2.7 V at 0.4 mA source, LOW ≤ 0.5 V at 8 mA sink |
| Minimum clock pulse widths | 15 ns at CKA, 30 ns at CKB |
| Reset timing | 30 ns minimum pulse width, 25 ns minimum inactive setup |
| Count frequency limits | CKA 32 MHz, CKB 16 MHz |
| Supply current | 9 mA typical, 15 mA max under the TI open-output test, excluding the breakout LED branch |

These are IC specifications under TI's stated conditions. PCB-level operating frequency has yet to be measured. Ripple outputs need time to settle before sampling. See pages 1, 3, and 8–11 of the [TI datasheet](https://www.ti.com/lit/ds/symlink/sn74ls90.pdf).

## Design evolution and manual work

The initial breakout used through-hole headers and decoupling, with count modes selected externally. Later revisions reordered the header contacts to simplify routing, shortened the decoupling path, and added a bottom ground plane. The project author's manual work added the BCD selector and power indicator, converted the capacitor, resistor, LED and selector to surface-mount implementations, routed signal and ground vias, resized the PCB, and addressed footprint and ERC/DRC findings. U1 and the two external headers remain through-hole.

This iteration showed how connector ordering affects routability, why a decoupling capacitor needs a short supply and return path, and why footprint assignments, copper layers, and schematic parity all need to be checked again after a package change.

## Files

- [KiCad](KiCad/) contains the editable project, schematic and PCB.
- [Documentation](Documentation/) contains the schematic exports and BOM.
- [Images](Images/) contains front and back board views and available 3D renders.
- [Validation](Validation/) contains the latest ERC and DRC reports.
- [Fabrication](Fabrication/) contains Gerbers, Excellon drills, and drill maps generated from this PCB.

## Validation

KiCad CLI 10.0.6 reported zero ERC errors and warnings and zero schematic-to-PCB parity findings. DRC reported one dangling front-copper GND segment (0.0566 mm) and one missing-connection error involving that segment and another GND track. Review the GND connection before ordering. The fabrication files capture the current design with that finding still present. See [ERC](Validation/ERC.rpt) and [DRC](Validation/DRC.rpt) for details.

Validation covers the KiCad design files. Fabrication, assembly, electrical bench testing, and measured timing are pending.


