# 0–30 V / 0–3 A Linear Laboratory Power Supply (CV/CC) — Rev 1.1

![Hardware Rev](https://img.shields.io/badge/Hardware-Rev%201.1-blue)
![KiCad](https://img.shields.io/badge/KiCad-10.0-informational)
![LTspice](https://img.shields.io/badge/Simulation-LTspice-orange)
![DRC](https://img.shields.io/badge/ERC%20%2F%20DRC-0%20Errors-brightgreen)
![License](https://img.shields.io/badge/License-CERN--OHL--P--2.0-green)

A fully documented, bench-verified **0–30 V / 0–3 A** linear laboratory power supply with independent Constant Voltage (CV) and Constant Current (CC) regulation loops. Designed from first principles in **KiCad 10**, verified in **LTspice**, and validated against physical prototype measurements.

| 3D PCB Render (Rev 1.1) | Bench Test — CV Mode | Bench Test — CC Mode |
| :---: | :---: | :---: |
| ![3D PCB Render](media/pcb_3d_top_rev1_1.png) | ![Prototype CV](media/prototype_cv.png) | ![Prototype CC](media/prototype_cc.png) |

---

## Architecture & Key Specifications

* **Control Topology:** Dual low-offset error amplifiers (`OP07CP`) for CV (`U3`) and CC (`U2`) loops, coupled via an analog diode MIN-gate (`D9`).
* **Pass Stage:** Off-board `2N3055` (`Q3`, TO-3 on active-cooled heatsink) driven by `BD139-16` (`Q4`) in a Darlington configuration.
* **Voltage Reference:** Bootstrapped `U1` (`OP07CP`) + `BZX55C5V1` (`D8`) generating $V_{\text{ref}} = 10.2\text{ V}$.
* **Auxiliary Rails:**
  * `-5.1 V` charge pump (`C2`, `D5`, `D6`, `D7`) enabling true regulation down to `0.00 V`.
  * `+10 V` auxiliary rail via off-board `XL7015` buck module (`U6`) powering the `DSN-VC288` panel meter (`U5`).
* **PCB Stackup:** 2-layer FR-4 (`1.6 mm`, `1 oz` / `35 µm` Cu), IPC-2221 trace sizing (`2.5–3.0 mm` high-current paths), verified with **0 ERC / 0 DRC errors**.
* **Estimated Prototype Cost:** `291.45 PLN` (~`67.80 EUR`, full BOM including transformer, heatsink, meter, and PCB).

---

## Schematic Overview (Rev 1.1)

![Electrical Schematic Rev 1.1](media/schematic_rev1_1.png)

*(Full vector PDF available in [`docs/schematic_rev1_1.pdf`](docs/schematic_rev1_1.pdf).)*

---

## Verification Summary: Theory vs. LTspice vs. Bench

| Parameter | Analytical | LTspice (Rev 1.1) | Bench Prototype (DMM) | Notes |
| :--- | :---: | :---: | :---: | :--- |
| Secondary AC ($V_{\text{AC}}$, no-load) | `24.0 Vrms` | `25.6 Vrms` | `26.0 Vrms` | +8.3% no-load regulation |
| Unregulated Bus ($V_{C1}$, no-load) | `~35.0 V` | `34.5 V` | `34.43 V` | Safely below `44 V` OP07 max |
| Negative Rail ($V_{\text{EE}}$) | `-5.10 V` | `-5.10 V` | `-5.15 V` | `D7` Zener tolerance |
| Auxiliary Meter Rail ($V_{\text{AUX}}$) | `+10.00 V` | — | `+10.05 V` | External `XL7015` buck |
| Buffered Reference ($V_{\text{ref}}$) | `10.20 V` | `10.20 V` | `10.00 V` | Exact `2.00×` gain |
| Output Voltage Range ($V_{\min} - V_{\max}$) | `0.00–31.3 V` | `<0.01–31.2 V` | `0.003–30.88 V` | True zero via `-5.1 V` rail |
| Bus Under Load ($V_{C1}$ @ `1.72 A`) | `~29.8 V` | `29.46 V` avg | `30.64 V` | `2.48 Vpp` 100 Hz ripple |
| CV Output Ripple (@ `1.74 A`) | `< 1 mVpp` | `0.12 mVpp` | — | `~86 dB` PSRR |
| Load Transient (`0.1 A ↔ 1.6 A`) | Stable | `-190 / +210 mV` | — | Critically damped, no ringing |
| Shunt Drop ($V_{RS1}$ @ `1.00 A`) | `0.47 V` | `0.47 V` | `0.48 V` | Confirms `0.47 Ω / 5 W` shunt |
| `Q3` Short-Circuit Power ($P_{Q3}$) | `90.0 W` max | `80.52 W` avg | Derated `≤ 50 W` | `89.1 W` peak; active fan required |

---

## Hardware Errata (`Rev 1.0 → Rev 1.1`)

Defects identified during initial `Rev 1.0` bench bring-up were patched on the prototype and permanently fixed in `Rev 1.1`:

* **Thermal Overload on Aux Rail:** Removed overheating linear regulator `U4` (`L7812`) and added `J3`/`J4` headers for an off-board `XL7015` buck module (`+10 V`).
* **Reference Saturation (`U1`):** Corrected `R11` from `56 kΩ` to `10 kΩ` (`V_ref = 10.2 V`).
* **Control Loop Routing:** Removed unused `RV1`/`R16` and corrected traces around `U2`, `U3`, and negative charge-pump capacitor `C2`.
* **Thermal Mounting (`Q3`):** Replaced the on-board TO-3 footprint with a heavy-duty 3-pin `5.08 mm` ARK terminal (`CBE`) for external heatsink mounting.

---

## Repository Structure

```text
.
├── docs/
│   ├── schematic_rev1_1.pdf        # Full Rev 1.1 electrical schematic
│   ├── bom_and_calculations.pdf    # Complete BOM (291.45 PLN) & analytical design math
│   └── verification_report.pdf     # Theory vs. LTspice vs. bench measurements & errata
├── hardware/
│   ├── gerbers/                    # Manufacturing Gerbers & drill files (Rev 1.1)
│   ├── Zasilacz_laboratoryjny.kicad_pro
│   ├── Zasilacz_laboratoryjny.kicad_sch
│   ├── Zasilacz_laboratoryjny.kicad_pcb
│   └── psu_modules.kicad_sym       # Custom symbols (XL7015, DSN-VC288)
├── simulation/
│   ├── lab_psu_0_30v.asc           # LTspice Rev 1.1 simulation schematic
│   └── waveforms/                  # 4 test plots (CV ripple, CV->CC, transient, Q3 power)
├── media/                          # 3D PCB render, schematic & prototype photos (CV/CC)
├── .gitignore
├── LICENSE
└── README.md
```
## Documentation Links

* [Electrical Schematic (Rev 1.1)](docs/schematic_rev1_1.pdf)
* [Bill of Materials & Analytical Design Calculations](docs/bom_and_calculations.pdf)
* [Simulation & Hardware Verification Report](docs/verification_report.pdf)

---

## License

This hardware project is released under the **CERN Open Hardware Licence Version 2 – Permissive (CERN-OHL-P-2.0)** — see the [LICENSE](LICENSE) file for details.
