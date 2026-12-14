# Electroceutical_Smart_Dressing
<div align="center">

<img src="assets/banner.svg" alt="Electroceutical Smart Dressing: an animated red-light bandage" width="100%"/>

<br/>

[![Live 3D demo](https://img.shields.io/badge/LIVE-3D%20test%20bench-ff3b3b?style=for-the-badge&logo=threedotjs&logoColor=white)](https://Prathameshgirhe.github.io/Electroceutical-Smart-Dressing/)
[![Full report](https://img.shields.io/badge/READ-full%20report%20(PDF)-a31d36?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](docs/Electroceutical_Smart_Dressing_Report.pdf)
[![Slides](https://img.shields.io/badge/VIEW-6%20slides-5b3fa0?style=for-the-badge&logo=microsoftpowerpoint&logoColor=white)](docs/Electroceutical_Smart_Dressing_Slides.pdf)

![ESP32](https://img.shields.io/badge/MCU-ESP32-d4a52a?style=flat-square)
![Wavelength](https://img.shields.io/badge/light-630--660%20nm-ff3b3b?style=flat-square)
![Dose](https://img.shields.io/badge/dose-2--6%20J%2Fcm%C2%B2-1f8a78?style=flat-square)
![Thickness](https://img.shields.io/badge/target-%3C%200.5%20mm-5b3fa0?style=flat-square)
![Status](https://img.shields.io/badge/stage-bench%20prototype-d98e04?style=flat-square)

**An invisible, skin-like electronic bandage that delivers red-light photobiomodulation and monitors the wound while it works.**

`Prathamesh Vilas Girhe`  |  `Guide: Mr. Ganesh Phuley`  |  `Govt. College of Engineering and Research, Avasari (Kh), Pune`

</div>

---

## Jump to

| | | |
|---|---|---|
| [The idea](#the-idea) | [Live 3D test bench](#live-3d-test-bench) | [Circuit diagram](#circuit-diagram) |
| [How the system thinks](#how-the-system-thinks) | [Working prototype](#working-prototype) | [Feasibility numbers](#feasibility-numbers) |
| [What is proven and what is not](#what-is-proven-and-what-is-not) | [Full report](#full-report) | [Roadmap](#roadmap) |
| [Run it yourself](#run-it-yourself) | [Repo map](#repo-map) | [References](#key-references) |

---

## The idea

When healing stalls, a wound becomes chronic. Diabetic foot ulcers, vascular disease, sustained pressure and old age all push wounds into that state, and today's tools leave a gap:

| Today | This project |
|---|---|
| Passive dressings that only cover the wound | Red light at 630-660 nm that wakes up the cells that rebuild tissue |
| Light therapy that needs a clinic visit | A thin patch worn at home |
| Dose set by the operator's stopwatch | Dose set by the device: 4 J/cm² in 13.3 minutes at 5 mW/cm² |
| No feedback about the wound | Temperature, moisture and light sensing with a traffic-light status |

<div align="center">
<img src="assets/concept-infographic.png" alt="Concept infographic of the smart dressing on an arm with a phone app" width="88%"/>
<br/><sub>Concept: red emitters in a skin-like laminate, sensing, wireless reporting and a phone app.</sub>
</div>

<br/>

```mermaid
flowchart LR
    A([Red photons<br/>630-660 nm]):::r --> B[Cytochrome c oxidase<br/>in mitochondria]:::r
    B --> C[More ATP<br/>ROS and NO signalling]:::r
    C --> D([Cells grow, migrate<br/>wound closes]):::g
    classDef r fill:#fde8ea,stroke:#a31d36,color:#3b0c1a;
    classDef g fill:#dff3ee,stroke:#1f8a78,color:#0e3b33;
```

---

## Live 3D test bench

A full 3D model of the breadboard prototype that runs in your browser. Drag a sun, a flame or a blood drop onto its sensor and the OLED, the ten LEDs and the buzzer react exactly like the hardware.

<div align="center">

### [Open the live 3D test bench](https://YOUR-USERNAME.github.io/electroceutical-smart-dressing/)

<img src="assets/3d-hardware-model.png" alt="3D model of the ESP32 smart wound dressing breadboard" width="92%"/>

</div>

**What to try**

1. Click **Sun on LDR** and the light reading climbs. Past the limits the status moves from GOOD to FAIR to SERIOUS.
2. Click **Heat on thermistor** to raise the temperature toward the 38 °C cut-off.
3. Click **Blood on sensor** and watch moisture rise as the stain spreads over the capacitive sensor.
4. Turn **Buzzer sound** on, then trigger SERIOUS to hear the alarm.
5. Use **Front view**, **Top view** and **LED side**, or drag empty space to orbit.
6. Open **Thresholds** and match the limits to your firmware.

<div align="center">
<img src="assets/status-cycle.svg" alt="Animated cycle of the display, LED bar and buzzer through GOOD, FAIR and SERIOUS" width="86%"/>
<br/><sub>The three device states, looping. Worst sensor wins.</sub>
</div>

| Sensor | Fair at | Serious at |
|---|---|---|
| Light (LDR) | 70 % | 90 % |
| Temperature (thermistor) | 35 °C | 38 °C |
| Moisture (capacitive) | 40 % | 80 % |

> These are the simulator defaults and can be edited live. Set them to match your own code.

---

## Circuit diagram

<div align="center">
<img src="assets/circuit.svg" alt="Animated circuit diagram: three analog sensors, ESP32, I2C OLED, ten LEDs and a buzzer" width="100%"/>
</div>

### Bill of materials

| Part | Role | Interface |
|---|---|---|
| ESP32 dev board | Reads sensors, drives outputs, runs the status logic | 3.3 V logic, USB powered |
| LDR light module | Light level on the dressing | Analog (ADC) |
| Thermistor with resistor divider | Skin-temperature proxy | Analog (ADC) |
| Capacitive soil moisture sensor V2.0.0 | Exudate saturation proxy | Analog (ADC) |
| 0.96 in OLED | Status, moisture bar, temperature, LDR | I2C (SDA, SCL) |
| 3 green, 2 yellow, 5 red LEDs | Ten-step status bar, each with a series resistor | GPIO outputs |
| Buzzer | Alarm in the SERIOUS state | GPIO via series resistor |
| Breadboard and jumpers | Proof-of-concept wiring | n/a |

> GPIO pin numbers are not drawn because they depend on your sketch. Add your pin table here once you commit the firmware.

---

## How the system thinks

### Prototype logic (what the bench does today)

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Read
    Read: Read light, temperature, moisture
    Read --> Score: compare with thresholds
    Score --> GOOD: all below fair
    Score --> FAIR: any at fair
    Score --> SERIOUS: any at serious
    GOOD --> Read: 2 green LEDs
    FAIR --> Read: 3 LEDs
    SERIOUS --> Read: 10 LEDs + buzzer
```

### Full dressing architecture (proposed in the report)

```mermaid
flowchart TB
    subgraph PWR[Power]
      B[Li-poly battery] --> PM[Power management]
      N[NFC / Qi charging] --> PM
      H[Micro-harvester<br/>sensing only] -.-> PM
    end
    PM --> MCU[Microcontroller<br/>dose timer and logic]
    S[Skin temperature<br/>and moisture sensors] --> MCU
    MCU --> DRV[Constant-current driver<br/>38 C cut-off]
    DRV --> LED[Red emitter<br/>630 / 660 nm]
    MCU --> BLE[BLE radio] --> APP[Phone app]
    MCU --> SL[Status LED<br/>green / amber / red]
    S -. over-temperature .-> DRV
    classDef e fill:#dff3ee,stroke:#1f8a78;
    classDef p fill:#fff1d6,stroke:#d98e04;
    classDef f fill:#ece6f7,stroke:#5b3fa0;
    class PM,MCU,BLE,SL,DRV e;
    class B,S,LED p;
    class H,APP,N f;
```

<sub>Colour = evidence tier: teal established, amber prototype, purple proposed.</sub>

### Treatment loop

```mermaid
flowchart LR
    A[Self-test] --> B[Read temp<br/>and moisture] --> C{Safe?<br/>T below 38 C}
    C -- yes --> D[Deliver 2-6 J/cm²] --> E[Log and sync BLE] --> B
    C -- no --> F[Stop emission<br/>alert user]
```

### Six-layer laminate, skin outward

| Layer | Tier |
|---|---|
| Transparent breathable top film | Established |
| Thin-film encapsulation (Al₂O₃ / ZnO + polymer) | Prototype |
| Red emitter, OLED or micro-LED | Prototype |
| Sensor and interconnect layer | Prototype |
| Control and power island | Proposed |
| Hydrogel skin pad with hypoallergenic adhesive | Established |

---

## Working prototype

The breadboard proves the **sensing, display and alert branch** of the dressing. The status escalates from GOOD to SERIOUS as moisture rises from 2 % to 84 %.

| | Dry dressing | Saturated dressing |
|---|---|---|
| Status | **GOOD** (green LEDs lit) | **SERIOUS** (red LEDs lit) |
| Moisture | 2 % | 84 % |
| Temperature | 22.2 °C | 20.8 °C |
| LDR | 83 % | 85 % |

<div align="center">
<img src="assets/slides/slide-4.png" alt="Slide showing the real breadboard in GOOD and SERIOUS states" width="86%"/>
</div>

---

## Feasibility numbers

The report is a literature-backed design study. Every number below is either quoted from published work or derived from stated assumptions. **No new lab or clinical measurements were made.**

**Dose.** `D = I × t`, so 4 J/cm² at 5 mW/cm² takes 800 s.

| Irradiance | 2 J/cm² | 4 J/cm² | 6 J/cm² |
|---|---|---|---|
| 2 mW/cm² | 16.7 min | 33.3 min | 50.0 min |
| 5 mW/cm² | 6.7 min | **13.3 min** | 20.0 min |
| 10 mW/cm² | 3.3 min | 6.7 min | 10.0 min |

**Light loss grows fast with any gap between emitter and skin**, so conformability is an optical requirement.

| Gap | Light lost |
|---|---|
| under 0.1 mm | below 1 % |
| 1 mm | 7 % |
| 10 mm | 56 % |

**Energy is the real engineering limit.** At 18.2 mA/cm² and an assumed 5 V drive, the emitter draws 91 mW/cm² for 5 mW/cm² of light (5.5 % wall-plug efficiency).

| Emission area | Energy per session | Runtime on 300 mAh | Capacity for 7 days |
|---|---|---|---|
| 10 cm² | 0.20 Wh | 2.1 days | about 1010 mAh |
| 15 cm² (baseline) | 0.30 Wh | 1.4 days | about 1490 mAh |
| 25 cm² | 0.51 Wh | 0.9 days | about 2450 mAh |

```mermaid
pie showData title Where one 13.3-minute session goes (15 cm², about 1.23 kJ)
    "Emitter waste heat" : 84
    "Driver and regulator loss" : 10
    "Light delivered to skin" : 5
    "MCU, BLE, sensors" : 1
```

Other findings: skin surface stays near **31 °C** at 5 mW/cm² in published OLED patches (limit set at 38 °C), emitter lifetime is about **1950 sessions** to 90 % output, and **body-heat harvesting is more than three orders of magnitude too weak** to drive the emitter. It could at most trickle-charge the sensing electronics.

---

## What is proven and what is not

Every feature in the report carries an evidence tier, so nothing is oversold.

```mermaid
pie showData title 14 features by evidence tier
    "Established" : 3
    "Prototype-demonstrated" : 4
    "Proposed" : 7
```

| Tier | Examples |
|---|---|
| **Established** | Red light acts on mitochondria; the dose response is biphasic and needs control; PBM shows encouraging but heterogeneous benefit in diabetic foot ulcers |
| **Prototype** | Flexible red OLED at 5 mW/cm² and about 31 °C; wearable red-light bandages speed healing in animals; phone-controlled home phototherapy |
| **Proposed** | Transparent "invisible" emitter, closed-loop dose adaptation, slim multi-day power module, cloud analytics, optional electrical stimulation, shorter healing than standard bandages in humans |

> Animal data show a real but **moderate** effect from light alone (mice: 35 % to 47 % closure at day 14). A specific percentage reduction in healing time in humans cannot be claimed from existing evidence.

---

## Full report

<div align="center">

**[Download the full report (PDF)](docs/Electroceutical_Smart_Dressing_Report.pdf)**  |  **[Download the 6 slides (PDF)](docs/Electroceutical_Smart_Dressing_Slides.pdf)**

<img src="assets/report-cover-01.png" alt="Report cover page" width="34%"/>

</div>

<details>
<summary><b>Chapter-by-chapter summary of the full report</b></summary>

<br/>

**Abstract.** Chronic wounds carry a heavy clinical and economic burden, yet most dressings are passive. The report proposes an ultra-thin, skin-conformal electronic bandage combining a 630-660 nm red emitter, exudate-handling layers, temperature and moisture sensing, a low-power microcontroller with wireless link and a thin rechargeable battery, targeting under 0.5 mm. It is a design and feasibility study built on published OLED and LED patch data.

**Chapter 1, Introduction.** Background on wound healing, the problem statement (passive dressings, clinic-bound phototherapy, dose uncertainty, no feedback, engineering constraints), the concept, aim and six objectives, scope and limitations, and the evidence-tier convention (E, P, F). "Invisible" is defined as thin, translucent when off, and free of bulky hardware.

**Chapter 2, Literature review.**
- Four overlapping healing phases: haemostasis, inflammation, proliferation, remodelling.
- PBM uses red (630-670 nm) or near-infrared (810-850 nm) light; the 700-780 nm band is weak because cytochrome c oxidase absorbs poorly there.
- Mechanism: photons are absorbed by cytochrome c oxidase, relieving nitric-oxide inhibition and raising ATP, with transient ROS and NO signalling.
- Biphasic (Arndt-Schulz) dose response, with best fibroblast migration at 2-6 J/cm².
- Clinical: a 2025 meta-analysis of 21 diabetic foot ulcer studies gave a standardised mean change of 1.79 (95 % CI 0.18-3.39) for PBM against 0.36 for electrical stimulation.
- Four wearable studies reviewed: flexible OLED patch (0.82 g, 676 µm), 630 nm OLED with drug-releasing nanoparticles, stretchable phone-controlled LED patch, and a 660 nm LED fabric bandage.

**Chapter 3, System design and methodology.** Six-step method, design inputs table, seven functional requirements, the six-layer laminate, OLED versus micro-LED comparison (baseline is a thin-film-encapsulated 630 nm OLED), encapsulation (unencapsulated devices fell below 50 % output in 10 h, encapsulated ones held 90 % for about 434 h), sensor layer, control island, closed-loop logic, traffic-light status meaning, three routes toward an invisible device, safety standards, and the optional electrical-stimulation module.

**Chapter 4, Feasibility and design analysis.** Dose equations, optical coupling, emitter power (`P = J × V`), energy per session and battery runtime, the self-powered question, thermal analysis (about 94 % of electrical input becomes heat), lifetime (about 1953 sessions to LT90, nearly three years at two sessions a day), and a design-parameter summary.

**Chapter 5, Results and discussion.** Principal findings, the 14-feature evidence map, size of the benefit in published data, comparison with conventional bandages and clinic lamps, technology readiness, an eight-item risk table (R1-R8) with mitigations and a likelihood-impact matrix, discussion of the original banner claims, and limitations.

**Chapter 6, Summary and conclusions.** Seven conclusions: red-light PBM is an established adjunct basis; OLED and LED patches are technically credible; emitter energy demand, not electronics, is the main barrier; harvesting cannot power the emitter; optical coupling is critical; many features remain proposals; human benefit is plausible but unproven. Future work follows the roadmap below.

**Appendices.** Project banner (WOUND-SENSE), the full calculation worksheet, and the standards checklist (IEC 62471, ISO 10993-1, ISO 14971). 21 references in IEEE style.

</details>

<details>
<summary><b>Slide gallery</b></summary>

<br/>

<p align="center">
<img src="assets/slides/slide-1.png" width="48%"/> <img src="assets/slides/slide-2.png" width="48%"/>
<img src="assets/slides/slide-3.png" width="48%"/> <img src="assets/slides/slide-4.png" width="48%"/>
<img src="assets/slides/slide-5.png" width="48%"/> <img src="assets/slides/slide-6.png" width="48%"/>
</p>

</details>

---

## Roadmap

```mermaid
gantt
    title Indicative development plan (months from project start)
    dateFormat  X
    axisFormat  %s
    section Build and verify
    Bench prototype and optics        :done, 0, 6
    Thermal, bending, water tests     :4, 10
    section Biology
    In-vitro fibroblast and keratinocyte assays :6, 12
    Animal wound model, dose finding  :10, 18
    section Integration
    Sensor and firmware integration   :8, 16
    section Safety and research
    Safety file (IEC 62471, ISO 10993, ISO 14971) :12, 24
    Transparent-emitter research      :12, 28
    First-in-human pilot (ethics approved) :22, 34
```

---

## Run it yourself

**See the 3D bench locally**

```bash
git clone https://github.com/YOUR-USERNAME/electroceutical-smart-dressing.git
cd electroceutical-smart-dressing/docs
python3 -m http.server 8000
# open http://localhost:8000
```

**Publish it with GitHub Pages**

1. Push this repo to GitHub.
2. Go to **Settings, Pages**.
3. Set **Source** to *Deploy from a branch*, **Branch** to `main`, folder `/docs`.
4. After a minute your demo is live at `https://YOUR-USERNAME.github.io/electroceutical-smart-dressing/`.
5. Replace every `YOUR-USERNAME` in this README with your GitHub username.

The 3D page loads Three.js from a CDN, so viewers need an internet connection.

---

## Repo map

```text
electroceutical-smart-dressing/
├── README.md
├── assets/
│   ├── banner.svg                  animated header
│   ├── circuit.svg                 animated circuit diagram
│   ├── status-cycle.svg            animated GOOD / FAIR / SERIOUS loop
│   ├── 3d-hardware-model.png       breadboard render
│   ├── concept-infographic.png     concept art
│   ├── report-cover-01.png
│   └── slides/slide-1..6.png
└── docs/                           served by GitHub Pages
    ├── index.html                  live 3D test bench
    ├── Electroceutical_Smart_Dressing_Report.pdf
    └── Electroceutical_Smart_Dressing_Slides.pdf
```

---

## Key references

1. Mester et al., effect of laser rays on wound healing, *Am. J. Surg.*, 1971.
2. Karu, mitochondrial signalling activated by red and near-IR radiation, *Photochem. Photobiol.*, 2008.
3. de Freitas and Hamblin, proposed mechanisms of photobiomodulation, *IEEE JSTQE*, 2016.
4. Huang et al., biphasic dose response in low level light therapy, *Dose-Response*, 2009.
5. Owliaee et al., PBM versus electrical stimulation in diabetic foot ulcer, systematic review and meta-analysis, 2025.
6. Yeon et al., self-regulating wearable OLED patch with PBM-triggered drug delivery, *Mater. Horiz.*, 2026.
7. Jeon et al., wearable PBM patch using a flexible red OLED, *Adv. Mater. Technol.*, 2018.
8. Li et al., wearable stretchable dual-wavelength LED device for chronic infected wounds, *Nat. Commun.*, 2024.
9. Zhang et al., self-oxygenated wearable light-emitting bandage, *Adv. Photon. Nexus*, 2025.
10. Kim et al., epidermal electronics, *Science*, 2011.

The full list of 21 references is in the [report](docs/Electroceutical_Smart_Dressing_Report.pdf).

---

## Safety note

This is an academic design study and a bench demonstration. It is **not a medical device** and not medical advice. Whether light therapy suits a given wound must be decided by a qualified clinician. Any real device would need photobiological safety (IEC 62471), biocompatibility (ISO 10993) and risk-management (ISO 14971) work, then an ethics-approved clinical pilot.

---

<div align="center">

**Prathamesh Vilas Girhe** · PRN 72423567E · TE ENTC · Guide: Mr. Ganesh Phuley
Government College of Engineering and Research, Avasari (Kh), Pune · Savitribai Phule Pune University

If this idea helps you, leave a star.

</div>
