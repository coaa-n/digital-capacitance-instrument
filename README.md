# Digital Capacitance Measurement Instrument

**Analog Circuit Design · Signal Conditioning · PCB Engineering**

Academic team project | Faculty of Technical Sciences, University of Novi Sad

![KiCad](https://img.shields.io/badge/KiCad-9.0-314CB0) ![ADC](https://img.shields.io/badge/ADC-MAX1498-555555) ![PCB](https://img.shields.io/badge/PCB-2%20layers-228B22) ![Range](https://img.shields.io/badge/Design%20range-200%20uF-3776AB)

A portable, battery-powered digital instrument designed to measure capacitance up to **200 µF**. The design converts an unknown capacitance into a pulse width, averages the resulting signal into a DC voltage and uses a MAX1498 ADC to drive four seven-segment LED digits. An independent comparator circuit provides an audible overrange warning.

The project covers circuit design, component selection, power conversion, PCB layout, mechanical integration and technical documentation in KiCad. The repository contains editable designs for both the main measurement board and the separate display board.

<p align="center">
  <img src="assets/images/enclosure-closed.png" alt="Concept visualization of the closed capacitance meter with four LED digits" width="680">
</p>
<p align="center"><em>Enclosure concept visualization — not a photograph of a fabricated instrument.</em></p>

**Project files:** [English technical report](docs/project-documentation-en.docx) · [KiCad main project](kicad/projekat3.kicad_pro) · [Display board project](kicad/lcd/lcd.kicad_pro) · [BOM](kicad/projekat3.csv)

## Design overview

| Parameter | Design specification |
|---|---|
| Measurement range | Up to 200 µF (design target) |
| Measurement method | Capacitance-to-pulse-width conversion and RC averaging |
| Timing circuit | Two NE555D timers |
| A/D conversion | MAX1498ECJ+ with integrated display driver |
| Display | Four HDSP-A153 seven-segment LED digits |
| Overrange detection | TLV3701 comparator and transistor-driven buzzer |
| Power supply | 18650 battery and MT3608 boost converter |
| PCB architecture | Two-layer main board and separate display board |
| Board interconnection | 14-pin FFC interface |
| Enclosure | Approximately 80 × 60 × 30 mm |
| Design software | KiCad 9.0 |

The original assignment specified an LCD; the documented implementation uses four LED digits to match the MAX1498 display interface. Specifications are design targets and calculations, not independently verified measurement results.

## System architecture

```mermaid
flowchart LR
    C[Unknown capacitor Cx] --> M[NE555 monostable]
    T[NE555 astable] --> M
    M --> F[RC averaging filter]
    F --> A[MAX1498 ADC]
    A --> D[Four LED digits]
    F --> K[TLV3701 comparator]
    R[Adjustable threshold] --> K
    K --> B[Buzzer driver]
    P[18650 battery] --> S[MT3608 boost converter]
    S -.-> T
    S -.-> M
    S -.-> A
    S -.-> K
```

The measurement path is independent of firmware: timing, signal conditioning, conversion, display driving and overrange detection are implemented using dedicated electronic circuits rather than a microcontroller.

## How it works

### 1. Timing reference — astable NE555

The first NE555 (U6) operates as an astable multivibrator. It generates periodic timing pulses that initiate measurement cycles in the monostable stage. The nominal period is determined by R4 = 47 kΩ, R5 = 68 kΩ and C4 = 10 µF:

$$
T_{\mathrm{astable}} = 0.693(R_4 + 2R_5)C_4 \approx 1.27\,\mathrm{s}
$$

<p align="center"><img src="assets/images/astable-timer.png" alt="NE555 astable timing circuit" width="327"></p>

### 2. Capacitance-to-pulse-width conversion — monostable NE555

The second timer (U7) is configured as a monostable multivibrator. Its output pulse duration depends on the unknown capacitor Cx connected at the measurement input. With R6 = 2.7 kΩ, the nominal relationship used in the design calculations is:

$$
T_{\mathrm{mono}} = 1.1 R_6 C_x
$$

At the upper design limit of 200 µF, the calculated pulse width is 0.594 s, shorter than the nominal 1.27 s measurement period. The unknown capacitance is thus represented by the duration of the output pulse.

<p align="center"><img src="assets/images/monostable-timer.png" alt="NE555 monostable and measurement input circuit" width="495"></p>

The measurement input also includes a series resistor, a TVS diode and Schottky clamping diodes. These are intended protection measures, not a validated high-voltage safety rating. Only safely discharged capacitors should be connected to the instrument.

### 3. Signal conditioning — RC low-pass filter

R7 = 47 kΩ and C8 = 100 µF form a low-pass filter with a nominal time constant of 4.7 s. The filter averages the rectangular waveform into a DC measurement voltage. Under the idealized steady-state assumption of one pulse per timing period and a 5 V pulse amplitude:

$$
\tau = R_7 C_8 = 4.7\,\mathrm{s}
$$

$$
V_{\mathrm{measured}} \approx V_H\frac{T_{\mathrm{mono}}}{T_{\mathrm{astable}}}
$$

The calculated voltage at 200 µF is approximately 2.34 V. Actual scaling, ripple and settling time depend on component tolerances, output voltage levels and circuit loading, and require verification on hardware.

<p align="center"><img src="assets/images/rc-filter.png" alt="RC averaging and signal conditioning filter" width="361"></p>

### 4. Analog-to-digital conversion and LED display

The conditioned analog voltage is routed to the differential input of the MAX1498ECJ+. Its integrated conversion, decoding and display-driving functions provide the basis for a digital readout without a separate microcontroller. External reference and decoupling capacitors support the ADC circuit; R9 sets the nominal LED segment current.

<p align="center"><img src="assets/images/max1498-adc.png" alt="MAX1498 analog-to-digital conversion circuit" width="527"></p>

The display uses four HDSP-A153 common-cathode seven-segment LED digits. The segment lines and digit-select lines are routed through an FFC connection to the dedicated display PCB. The intended readout scaling and decimal-point configuration must be checked during calibration.

<p align="center"><img src="assets/images/led-display-schematic.png" alt="Four seven-segment LED display circuit" width="690"></p>

### 5. Audible overrange indication

The TLV3701 comparator monitors the measurement voltage and compares it against an adjustable threshold set by RV1 (5 kΩ). The design calculation sets the nominal threshold near 2.34 V for the 200 µF limit.

When the measurement voltage exceeds the threshold, the comparator is intended to activate the BC847 transistor driver and the SMI-1324 electromagnetic buzzer. D3 provides flyback protection for the inductive load. This provides an audible warning in addition to the visual display.

<p align="center"><img src="assets/images/overrange-alarm.png" alt="TLV3701 comparator and BC847 buzzer driver schematic" width="690"></p>

### 6. Battery supply and DC-DC conversion

The instrument is designed around a battery-powered MT3608 step-up converter. The feedback network (R1 = 43 kΩ, R2 = 5.6 kΩ) sets a nominal output close to 5.2 V:

$$
V_{\mathrm{out}} = 0.6\left(1+\frac{R_1}{R_2}\right) \approx 5.2\,\mathrm{V}
$$

The power circuit includes an IRLML6402 P-channel MOSFET for reverse-polarity protection, a TVS diode for transient protection, a Schottky rectifier and input/output filtering capacitors. Battery operating limits and actual converter performance must be verified before practical use.

<p align="center"><img src="assets/images/power-supply.png" alt="MT3608 boost converter and battery protection schematic" width="740"></p>

## PCB design

The hardware is divided into two boards to allow the display to be positioned directly behind the enclosure's front panel. The main board contains the measurement electronics, power converter, protection circuits and audible warning circuit. The display board is connected to it through an FFC interface.

### Main measurement PCB

The main PCB uses two copper layers with SMD components on the top side, signal and power routing, and a bottom-layer GND copper pour. The design report describes power trace widths of 50 mil, reduced locally to 20 or 10 mil where routing space is limited. Mounting holes and the board outline accommodate the enclosure and input connectors.

<p align="center"><img src="assets/images/main-pcb-layout.png" alt="Main board routing and copper pour in KiCad" width="620"></p>

| Front — assembled 3D design | Rear — 3D design |
|:---:|:---:|
| <img src="assets/images/main-pcb-front.jpg" alt="Main PCB front 3D rendering" width="420"> | <img src="assets/images/main-pcb-back.png" alt="Main PCB rear 3D rendering" width="420"> |

[Main PCB layout](kicad/projekat3.kicad_pcb) · [Main schematic](kicad/projekat3.kicad_sch)

### Separate LED display PCB

The display PCB holds four seven-segment LED digits and a 14-pin FFC connector. Separating the display from the main PCB addresses component-height and front-panel alignment constraints described in the project report.

| PCB routing | Front 3D rendering |
|:---:|:---:|
| <img src="assets/images/display-pcb-layout.png" alt="Display PCB routing" width="420"> | <img src="assets/images/display-pcb-front.png" alt="Display PCB with four LED digits" width="420"> |

[Display PCB layout](kicad/lcd/lcd.kicad_pcb) · [Display schematic](kicad/lcd/lcd.kicad_sch)

## Mechanical integration

The enclosure design provides space for the main PCB, battery holder, display board, power switch, buzzer and measurement terminals. The separate display board is positioned at the front panel, while the main electronics sit inside the enclosure.

| Closed enclosure | Open enclosure |
|:---:|:---:|
| <img src="assets/images/enclosure-closed.png" alt="Closed enclosure concept with four digits" width="420"> | <img src="assets/images/enclosure-open.png" alt="Open enclosure concept showing the internal electronics" width="420"> |

*Illustrative enclosure concept renderings, updated to show four LED digits. They are not fabrication evidence or dimensionally verified mechanical CAD models.*

<details>
<summary><strong>Enclosure dimension drawings</strong></summary>

| Front panel | Side panel |
|:---:|:---:|
| <img src="assets/images/enclosure-front-drawing.png" alt="Front panel dimension drawing" width="420"> | <img src="assets/images/enclosure-side-drawing.png" alt="Side panel dimension drawing" width="420"> |

<p align="center"><img src="assets/images/enclosure-lid-drawing.png" alt="Enclosure lid dimension drawing" width="480"></p>

</details>

## Key components

| Component | Function |
|---|---|
| NE555D × 2 | Timing reference and capacitance-dependent pulse generation |
| MAX1498ECJ+ | ADC, decoding and LED display drive |
| HDSP-A153 × 4 | Seven-segment LED readout |
| TLV3701QDBVRQ1 | Adjustable overrange comparison |
| BC847 and SMI-1324 | Buzzer switching and audible indication |
| MT3608 | Step-up DC-DC conversion |
| IRLML6402 | Reverse-polarity protection |
| TVS and Schottky diodes | Intended transient and input clamping protection |
| 14-pin FFC connectors | Main-to-display board interconnection |

The report includes a 35-line bill of materials with component references, manufacturer part numbers and an original estimated total of €65.87. The estimate is historical, not a current purchasing quote or a complete manufacturing cost. See the technical report and [original KiCad BOM export](kicad/projekat3.csv) for the full component list and reconcile them before ordering.

## Technical documentation

| Document | Contents |
|---|---|
| [English project documentation (.docx)](docs/project-documentation-en.docx) | Complete technical report, circuit calculations, schematics, PCB views, enclosure drawings and BOM |
| [Original Serbian documentation (.docx)](docs/project-documentation-sr.docx) | Original academic project report |
| [Original BOM export (.csv)](kicad/projekat3.csv) | Component values, references and footprint information |
| [Reference PCB exports](reference-exports/) | Earlier PCB renderings, layer PDFs and Gerber files |

The English report is the primary reading version. Some labels inside the original schematic images remain in Serbian.

## Repository structure

```text
Digital-Capacitance-Instrument/
├── kicad/
│   ├── projekat3.kicad_pro         # Main KiCad project
│   ├── projekat3.kicad_sch         # Main schematic
│   ├── projekat3.kicad_pcb         # Main PCB
│   ├── DCDC.kicad_sch              # Power supply
│   ├── over_range_warning.kicad_sch
│   ├── lcd.kicad_sch               # Original sheet name
│   ├── untitled.kicad_sch          # Additional schematic sheet
│   ├── Simboli.kicad_sym           # Symbol library
│   ├── projekat3.csv              # Original BOM export
│   └── lcd/                       # Separate LED display project
│       ├── lcd.kicad_pro
│       ├── lcd.kicad_sch
│       └── lcd.kicad_pcb
├── assets/images/                 # Schematics, layouts and renderings
├── docs/
│   ├── project-documentation-en.docx
│   └── project-documentation-sr.docx
├── reference-exports/              # Earlier design revision exports
│   ├── Glavni_PDF.pdf
│   ├── PCB_3D_slike/
│   ├── PCB_gbr/
│   └── PCB_pdf_lejeri/
├── .gitignore
└── README.md
```

## Opening the project in KiCad

1. Install KiCad 9.0 with its standard symbol, footprint and 3D model libraries.
2. Clone or download this repository.
3. Open `kicad/projekat3.kicad_pro` to inspect the main schematic and PCB layout.
4. Open `kicad/lcd/lcd.kicad_pro` to inspect the separate LED display PCB.
5. Resolve any missing custom library or model references before updating components or exporting manufacturing files.

The project contains embedded symbols and footprints, but some custom library mappings and supplier 3D models are not included in this portfolio package. These may need to be restored from their original providers, subject to applicable permissions. The directory and file names containing `lcd` are retained from the original KiCad project even though the final display technology is LED.

## Engineering skills demonstrated

- Analog circuit design and capacitance measurement principles.
- NE555 timing circuits, RC signal conditioning and ADC interfacing.
- Comparator-based threshold detection and transistor switching.
- Battery-powered DC-DC conversion and circuit protection concepts.
- KiCad schematic capture, component selection, PCB routing and 3D visualization.
- Multi-board integration, enclosure layout and technical drawing preparation.
- BOM preparation, design documentation and version-controlled engineering files.

## Design status and validation

This is an academic hardware design, not a certified or experimentally validated commercial instrument. The available project files do not establish physical fabrication, measured accuracy, calibration, successful ERC/DRC checks or electrical safety compliance.

Before fabrication or practical use:

- Reconcile R6: the design calculations and KiCad value specify **2.7 kΩ**, while the report BOM and the associated footprint library name reference **3.6 kΩ**.
- Verify the complete timing waveform, measurement scaling, MAX1498 input conditions, display configuration and overrange threshold.
- Check power supply limits, protection component selection, battery safety and PCB design rules.
- Run ERC and DRC on both boards and generate new manufacturing exports from the reviewed revision.
- Verify the measurement response with known, safely discharged capacitors. Do not connect energized or charged capacitors; the input protection is not a verified high-voltage safety rating.

The files in `reference-exports/` correspond to an earlier integrated-board revision. They are retained as design references and must not be treated as fabrication-ready files for the final two-board design. Some library references also require manual resolution before the editable projects can be considered fully portable.

## Authors

This project was developed as a collaborative academic engineering project.

- [Aleksandar Nikolić](https://github.com/coaa-n)
- [Rade Jevtović](https://github.com/Rade0050)

**Mentor:** Marjan Urekar

Faculty of Technical Sciences, University of Novi Sad

Design of Industrial Devices and Measurement Systems 1  
Faculty of Technical Sciences, University of Novi Sad  
Mentor: Marjan Urekar · September 2026

## Related projects

- [IoT Monitor](https://github.com/coaa-n/iot-monitor) — embedded IoT development, ESP32 sensor nodes, desktop and Android applications.
- [IoT Module Testing](https://github.com/coaa-n/iot-module-testing) — UART and AT command testing, Python automation and MQTT validation.
