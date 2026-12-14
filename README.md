<div align="center">

<img src="assets/sd-banner.svg" alt="Electroceutical Smart Dressing: an animated red-light bandage" width="100%"/>

<br/>

### An invisible, skin-like electronic bandage that delivers red-light photobiomodulation and monitors the wound while it works.

<br/>

[![Live 3D bench](https://img.shields.io/badge/▶_LIVE-3D_test_bench-ff3b3b?style=for-the-badge)](https://Prathameshgirhe.github.io/Electroceutical_Smart_Dressing/assets/index.html)
[![Report](https://img.shields.io/badge/📕_READ-full_report_(PDF)-a31d36?style=for-the-badge)](docs/Electroceutical_Smart_Dressing_Report.pdf)
[![Slides](https://img.shields.io/badge/🖼️_VIEW-6_slides-5b3fa0?style=for-the-badge)](docs/Electroceutical_Smart_Dressing_Slides.pdf)

![MCU](https://img.shields.io/badge/MCU-ESP32-d4a52a?style=flat-square)
![Light](https://img.shields.io/badge/light-630--660_nm-ff3b3b?style=flat-square)
![Dose](https://img.shields.io/badge/dose-2--6_J%2Fcm²-1f8a78?style=flat-square)
![Thickness](https://img.shields.io/badge/target-<_0.5_mm-5b3fa0?style=flat-square)
![Stage](https://img.shields.io/badge/stage-bench_prototype-d98e04?style=flat-square)
![Type](https://img.shields.io/badge/type-academic_design_study-555?style=flat-square)

**Prathamesh Vilas Girhe** · Guide: **Mr. Ganesh Phuley**
Government College of Engineering and Research, Avasari (Kh), Pune · SPPU

</div>

---

## ⚡ At a glance

| 🔴 Therapy | 🚦 Sensing | 🧠 Brain | 🛠️ Status |
|:---:|:---:|:---:|:---:|
| Red light, **630-660 nm** | Light, temperature, moisture | ESP32 with worst-sensor-wins logic | Breadboard **V1.0** built; emitter, app and battery are proposals |
| **4 J/cm²** in **13.3 min** at 5 mW/cm² | Traffic-light status: GOOD / FAIR / SERIOUS | OLED + 10-LED bar + buzzer | Not tested on patients or wounds |

<div align="center">

| 🧭 Jump to | | | |
|:---:|:---:|:---:|:---:|
| [💡 Idea](#-the-idea) | [🧊 3D bench](#-live-3d-test-bench) | [🔌 Circuit](#-circuit) | [🧠 Logic](#-how-it-thinks) |
| [🛠️ Prototype](#%EF%B8%8F-prototype-v10) | [📊 Numbers](#-feasibility-numbers) | [🔬 Evidence](#-what-is-proven-and-what-is-not) | [📕 Report](#-full-report) |
| [🗺️ Roadmap](#%EF%B8%8F-roadmap) | [🚀 Run it](#-run-it-yourself) | [📁 Repo map](#-repo-map) | [📚 References](#-key-references) |

</div>

---

## 💡 The idea

Chronic wounds (diabetic foot ulcers, vascular disease, pressure injuries, old age) stall in the healing process. Today's tools leave a gap:

| ❌ Today | ✅ This project |
|---|---|
| 🩹 Passive dressings that only cover the wound | 🔴 Red light that wakes up the cells that rebuild tissue |
| 🏥 Light therapy that needs a clinic visit | 🏠 A thin patch worn at home |
| ⏱️ Dose set by an operator's stopwatch | 🎯 Dose set by the device |
| 🙈 No feedback about the wound | 🚦 Temperature, moisture and light sensing with status |

<div align="center">
<img src="assets/concept-infographic.png" alt="Concept of the smart dressing on an arm with a phone app" width="86%"/>
<br/><sub>Concept: red emitters in a skin-like laminate, sensing, wireless reporting and a phone app.</sub>
</div>

<br/>

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Segoe UI, Arial','lineColor':'#7c3aed','fontSize':'15px'}}}%%
flowchart LR
    A([🔴 Red photons<br/>630-660 nm]):::r ==> B[🔋 Cytochrome c oxidase<br/>in mitochondria]:::o
    B ==> C[⚡ More ATP<br/>ROS and NO signalling]:::p
    C ==> D([🌱 Cells grow and migrate<br/>wound closes]):::g
    classDef r fill:#e11d48,stroke:#9f1239,stroke-width:3px,color:#fff;
    classDef o fill:#f59e0b,stroke:#b45309,stroke-width:3px,color:#1f1230;
    classDef p fill:#7c3aed,stroke:#4c1d95,stroke-width:3px,color:#fff;
    classDef g fill:#10b981,stroke:#047857,stroke-width:3px,color:#fff;
```

---

## 🧊 Live 3D test bench

A full 3D model of the breadboard that runs in your browser. Drag a sun, a flame or a blood drop onto a sensor and the OLED, LEDs and buzzer react like the hardware.

<div align="center">

### [🚀 Open the live 3D test bench](https://Prathameshgirhe.github.io/Electroceutical_Smart_Dressing/assets/index.html)

<img src="assets/3d-hardware-model.png" alt="3D model of the ESP32 smart wound dressing breadboard" width="92%"/>

</div>

> [!TIP]
> **Try this in 30 seconds**
> 1. ☀️ **Sun on LDR**: light climbs, status moves GOOD → FAIR → SERIOUS.
> 2. 🔥 **Heat on thermistor**: push toward the 38 °C cut-off.
> 3. 🩸 **Blood on sensor**: watch moisture rise as the stain spreads.
> 4. 🔔 Turn **Buzzer sound** on and trigger SERIOUS.
> 5. 🎥 Switch **Front / Top / LED side** views, or drag to orbit.
> 6. ⚙️ Open **Thresholds** to match your firmware.

<div align="center">
<img src="assets/sd-status-cycle.svg" alt="Animated cycle of display, LED bar and buzzer through GOOD, FAIR and SERIOUS" width="86%"/>
</div>

| 🎚️ Sensor | 🟡 Fair at | 🔴 Serious at |
|---|:---:|:---:|
| ☀️ Light (LDR) | 70 % | 90 % |
| 🌡️ Temperature (thermistor) | 35 °C | 38 °C |
| 💧 Moisture (capacitive) | 40 % | 80 % |

> [!NOTE]
> These are simulator defaults and can be edited live. Set them to match your own code.

---

## 🔌 Circuit

<div align="center">
<img src="assets/sd-circuit.svg" alt="Circuit diagram: three analog sensors, ESP32, I2C OLED, ten LEDs and a buzzer" width="100%"/>
</div>

<details>
<summary><b>🧾 Bill of materials</b></summary>

<br/>

| 🧩 Part | 🎯 Role | 🔗 Interface |
|---|---|---|
| 🧠 **ESP32 dev board** | Reads sensors, drives outputs, runs status logic | 3.3 V logic, USB powered |
| ☀️ **LDR light module** | Light level on the dressing | Analog (ADC) |
| 🌡️ **Thermistor** + resistor divider | Skin-temperature proxy | Analog (ADC) |
| 💧 **Capacitive soil moisture sensor** V2.0.0 | Exudate saturation proxy | Analog (ADC) |
| 🖥️ **0.96 in OLED** | Status, moisture bar, temperature, LDR | I2C (SDA, SCL) |
| 🚦 **3 green, 2 yellow, 5 red LEDs** | Ten-step status bar, each with a series resistor | GPIO outputs |
| 🔔 **Buzzer** | Alarm in SERIOUS state | GPIO via series resistor |
| 🪵 **Breadboard and jumpers** | Proof-of-concept wiring | n/a |

> [!IMPORTANT]
> GPIO pin numbers are not drawn because they depend on your sketch. Add a pin table here once the firmware is committed.

</details>

---

## 🧠 How it thinks

<details open>
<summary><b>🟢🟡🔴 Prototype logic (what the bench does today)</b></summary>

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Segoe UI, Arial','lineColor':'#7c3aed','fontSize':'15px'}}}%%
stateDiagram-v2
    direction LR
    [*] --> Read
    Read: 📡 Read light, temperature, moisture
    Read --> Score: compare with thresholds
    Score --> GOOD: all below fair
    Score --> FAIR: any at fair
    Score --> SERIOUS: any at serious
    GOOD --> Read: 2 green LEDs
    FAIR --> Read: 3 LEDs
    SERIOUS --> Read: 10 LEDs + buzzer
    classDef good fill:#10b981,color:#fff,stroke:#047857,stroke-width:3px
    classDef fair fill:#f59e0b,color:#1f1230,stroke:#b45309,stroke-width:3px
    classDef bad fill:#e11d48,color:#fff,stroke:#9f1239,stroke-width:3px
    classDef read fill:#7c3aed,color:#fff,stroke:#4c1d95,stroke-width:3px
    class GOOD good
    class FAIR fair
    class SERIOUS bad
    class Read,Score read
```

</details>

<details>
<summary><b>🏗️ Full dressing architecture (proposed in the report)</b></summary>

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Segoe UI, Arial','lineColor':'#7c3aed','fontSize':'14px'}}}%%
flowchart TB
    subgraph PWR[🔋 Power]
      B[Li-poly battery] --> PM[Power management]
      N[NFC / Qi charging] --> PM
      H[Micro-harvester<br/>sensing only] -.-> PM
    end
    PM --> MCU[🧠 Microcontroller<br/>dose timer and logic]
    S[🌡️ Skin temperature<br/>and moisture sensors] --> MCU
    MCU --> DRV[⚡ Constant-current driver<br/>38 C cut-off]
    DRV --> LED[🔴 Red emitter<br/>630 / 660 nm]
    MCU --> BLE[📶 BLE radio] --> APP[📱 Phone app]
    MCU --> SL[🚦 Status LED<br/>green / amber / red]
    S -. over-temperature .-> DRV
    style PWR fill:#fff7ed,stroke:#f59e0b,stroke-width:2px,stroke-dasharray:5 5
    classDef e fill:#0f9d84,stroke:#065f4f,stroke-width:3px,color:#fff;
    classDef p fill:#f59e0b,stroke:#b45309,stroke-width:3px,color:#1f1230;
    classDef f fill:#7c3aed,stroke:#4c1d95,stroke-width:3px,color:#fff;
    class PM,MCU,BLE,SL,DRV e;
    class B,S,LED p;
    class H,APP,N f;
```

<div align="center">

![established](https://img.shields.io/badge/■-Established-0f9d84?style=for-the-badge)
![prototype](https://img.shields.io/badge/■-Prototype-f59e0b?style=for-the-badge)
![proposed](https://img.shields.io/badge/■-Proposed-7c3aed?style=for-the-badge)

</div>

</details>

<details>
<summary><b>🔁 Treatment loop</b></summary>

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Segoe UI, Arial','lineColor':'#7c3aed','fontSize':'15px'}}}%%
flowchart LR
    A[🧪 Self-test]:::v ==> B[📡 Read temp<br/>and moisture]:::v ==> C{🌡️ Safe?<br/>T below 38 C}:::a
    C == yes ==> D[🔴 Deliver 2-6 J/cm²]:::r ==> E[📶 Log and sync BLE]:::g ==> B
    C == no ==> F[⛔ Stop emission<br/>alert user]:::x
    classDef v fill:#7c3aed,stroke:#4c1d95,stroke-width:3px,color:#fff;
    classDef a fill:#f59e0b,stroke:#b45309,stroke-width:3px,color:#1f1230;
    classDef r fill:#e11d48,stroke:#9f1239,stroke-width:3px,color:#fff;
    classDef g fill:#10b981,stroke:#047857,stroke-width:3px,color:#fff;
    classDef x fill:#111827,stroke:#e11d48,stroke-width:3px,color:#fff;
```

</details>

---

## 🛠️ Prototype V1.0

<div align="center">
<img src="assets/prototype-showcase.png" alt="ESP32 breadboard with sensors, OLED, status LEDs and buzzer" width="100%"/>
<br/><sub>Illustrative AI-generated render (not a photograph of the hardware).</sub>
</div>

<br/>

A breadboard proof of concept for the **sensing, display and alert branch** of the dressing.

| Block | Parts | What it does |
|---|---|---|
| 🧠 Control | ESP32 dev board, USB powered | Reads sensors, runs status logic |
| 📡 Sensing | LDR module, thermistor, capacitive moisture sensor | Light, temperature and moisture |
| 🖥️ Display | 0.96 in I2C OLED | Status, moisture, temperature, LDR |
| 🚦 Alerts | 3 green, 2 yellow, 5 red LEDs, buzzer | Signals GOOD, FAIR or SERIOUS |

**How it works:** the ESP32 reads all three sensors, compares each with its thresholds, the worst sensor sets the status, and the OLED, LED bar and buzzer show it.

> [!CAUTION]
> **Not in this prototype yet:** the red-light emitter, wireless link, phone app, battery power and skin-like laminate. These are proposed in the report. Nothing here has been tested on patients or wounds.

### 📋 Recorded states

Status escalates from GOOD to SERIOUS as moisture rises from 2 % to 84 %.

| | 🟢 Dry dressing | 🔴 Saturated dressing |
|---|:---:|:---:|
| 🚦 Status | **GOOD** (green LEDs) | **SERIOUS** (red LEDs) |
| 💧 Moisture | 2 % | 80 % |
| 🌡️ Temperature | 22.2 °C | 40.8 °C |
| ☀️ LDR | 20 % | 85 % |

<div align="center">
<img src="assets/slides/slide-4.png" alt="Slide showing the real breadboard in GOOD and SERIOUS states" width="86%"/>
</div>

---

## 📊 Feasibility numbers

A literature-backed design study. Every number is quoted from published work or derived from stated assumptions.

> [!WARNING]
> **No new lab or clinical measurements were made.** All figures are design estimates.

<div align="center">
<img src="assets/sd-feasibility-dashboard.svg" alt="Dashboard: dose time, light loss versus gap, battery runtime and energy split" width="96%"/>
</div>

<details>
<summary><b>⏱️ Dose table</b> (D = I × t)</summary>

<br/>

Minutes needed per session:

| 💡 Irradiance | 2 J/cm² | **4 J/cm²** (default) | 6 J/cm² |
|---|:---:|:---:|:---:|
| 2 mW/cm² | 16.7 | 33.3 | 50.0 |
| **5 mW/cm²** | 6.7 | ⭐ **13.3** | 20.0 |
| 10 mW/cm² | 3.3 | 6.7 | 10.0 |

</details>

<details>
<summary><b>🔍 Light loss versus gap</b></summary>

<br/>

Conformability is an optical requirement, not just a comfort one.

| 📏 Gap | 💡 Light lost |
|---|:---:|
| under 0.1 mm | below 1 % |
| 1 mm | 7 % |
| 10 mm | **56 %** |

</details>

<details>
<summary><b>🔋 Energy: the real engineering limit</b></summary>

<br/>

At 18.2 mA/cm² and an assumed 5 V drive, the emitter draws **91 mW/cm²** for 5 mW/cm² of light (5.5 % wall-plug efficiency).

| 📐 Emission area | ⚡ Energy per session | 🔋 Runtime on 300 mAh | 🪫 Capacity for 7 days |
|---|:---:|:---:|:---:|
| 10 cm² | 0.20 Wh | 2.1 days | about 1010 mAh |
| ⭐ **15 cm² (baseline)** | **0.30 Wh** | **1.4 days** | **about 1490 mAh** |
| 25 cm² | 0.51 Wh | 0.9 days | about 2450 mAh |

</details>

<details>
<summary><b>🎁 Heat, lifetime and harvesting</b></summary>

<br/>

| 🌡️ Heat | ♻️ Lifetime | 🌞 Harvesting |
|---|---|---|
| Skin surface stays near **31 °C** at 5 mW/cm² in published OLED patches. Limit set at **38 °C**. | About **1950 sessions** to 90 % output, close to three years at two sessions a day. | Body heat is **over 1000 times too weak** to drive the emitter. At most it could trickle-charge the sensing electronics. |

</details>

---

## 🔬 What is proven and what is not

Every feature in the report carries an evidence tier, so nothing is oversold.

<div align="center">
<img src="assets/sd-evidence-tiers.svg" alt="Donut chart of 14 features: 3 established, 4 prototype-demonstrated, 7 proposed" width="92%"/>
</div>

> [!IMPORTANT]
> Animal data show a real but **moderate** effect from light alone (mice: 35 % to 47 % closure at day 14). A specific percentage reduction in healing time in humans cannot be claimed from existing evidence.

---

## 📕 Full report

<div align="center">

**[📥 Report (PDF)](docs/Electroceutical_Smart_Dressing_Report.pdf)** · **[📥 Slides (PDF)](docs/Electroceutical_Smart_Dressing_Slides.pdf)**

<img src="assets/report-cover-01.png" alt="Report cover page" width="34%"/>

<br/><br/>

<img src="assets/sd-chapters.svg" alt="Six chapter cards: introduction, literature, system design, feasibility, results, conclusions" width="92%"/>

</div>

<details>
<summary><b>📖 Chapter-by-chapter summary</b></summary>

<br/>

> [!NOTE]
> **Abstract.** Chronic wounds carry a heavy clinical and economic burden, yet most dressings are passive. The report proposes an ultra-thin, skin-conformal electronic bandage combining a 630-660 nm red emitter, exudate-handling layers, temperature and moisture sensing, a low-power microcontroller with wireless link and a thin rechargeable battery, targeting under 0.5 mm. It is a design and feasibility study built on published OLED and LED patch data.

**🔴 1. Introduction.** Wound-healing background, problem statement (passive dressings, clinic-bound phototherapy, dose uncertainty, no feedback, engineering limits), concept, aim, six objectives, scope, and the evidence-tier convention (E, P, F). "Invisible" means thin, translucent when off, and free of bulky hardware.

**🌸 2. Literature review.**
- Four overlapping healing phases: haemostasis, inflammation, proliferation, remodelling.
- PBM uses red (630-670 nm) or near-infrared (810-850 nm) light; 700-780 nm is weak because cytochrome c oxidase absorbs poorly there.
- Mechanism: photons absorbed by cytochrome c oxidase relieve nitric-oxide inhibition and raise ATP, with transient ROS and NO signalling.
- Biphasic (Arndt-Schulz) dose response, best fibroblast migration at 2-6 J/cm².
- A 2025 meta-analysis of 21 diabetic foot ulcer studies gave a standardised mean change of 1.79 (95 % CI 0.18-3.39) for PBM against 0.36 for electrical stimulation.
- Four wearable studies reviewed: flexible OLED patch (0.82 g, 676 µm), 630 nm OLED with drug-releasing nanoparticles, stretchable phone-controlled LED patch, 660 nm LED fabric bandage.

**🟠 3. System design and methodology.** Six-step method, design inputs, seven functional requirements, six-layer laminate, OLED versus micro-LED (baseline: thin-film-encapsulated 630 nm OLED), encapsulation (unencapsulated devices fell below 50 % output in 10 h; encapsulated held 90 % for about 434 h), sensor layer, control island, closed-loop logic, traffic-light status, three routes toward an invisible device, safety standards, optional electrical-stimulation module.

**🟢 4. Feasibility and design analysis.** Dose equations, optical coupling, emitter power (`P = J × V`), energy per session and runtime, the self-powered question, thermal analysis (about 94 % of electrical input becomes heat), lifetime (about 1953 sessions to LT90), design-parameter summary.

**🔵 5. Results and discussion.** Principal findings, 14-feature evidence map, size of the benefit in published data, comparison with conventional bandages and clinic lamps, technology readiness, eight-item risk table (R1-R8) with mitigations, discussion of the original banner claims, limitations.

**🟣 6. Summary and conclusions.** Seven conclusions: red-light PBM is an established adjunct basis; OLED and LED patches are technically credible; emitter energy demand is the main barrier; harvesting cannot power the emitter; optical coupling is critical; many features remain proposals; human benefit is plausible but unproven.

**📎 Appendices.** Project banner (WOUND-SENSE), full calculation worksheet, standards checklist (IEC 62471, ISO 10993-1, ISO 14971). 21 references in IEEE style.

</details>

<details>
<summary><b>🖼️ Slide gallery</b></summary>

<br/>

<p align="center">
<img src="assets/slides/slide-1.png" width="48%"/> <img src="assets/slides/slide-2.png" width="48%"/>
<img src="assets/slides/slide-3.png" width="48%"/> <img src="assets/slides/slide-4.png" width="48%"/>
<img src="assets/slides/slide-5.png" width="48%"/> <img src="assets/slides/slide-6.png" width="48%"/>
</p>

</details>

---

## 🗺️ Roadmap

<div align="center">
<img src="assets/sd-roadmap.svg" alt="Development roadmap from bench prototype to first-in-human pilot, months 0 to 34" width="96%"/>
</div>

---

## 🚀 Run it yourself

<details open>
<summary><b>💻 Locally</b></summary>

```bash
git clone https://github.com/Prathameshgirhe/Electroceutical_Smart_Dressing.git
cd Electroceutical_Smart_Dressing
python3 -m http.server 8000
# open http://localhost:8000/assets/index.html
```

</details>

<details>
<summary><b>🌍 Publish with GitHub Pages</b></summary>

1. Push the repo to GitHub.
2. **Settings → Pages**.
3. **Source:** *Deploy from a branch*, **Branch:** `main`, folder `/ (root)`.
4. After a minute the demo is live at `https://<your-username>.github.io/<repo-name>/assets/index.html`.

> [!NOTE]
> The 3D page loads Three.js from a CDN, so viewers need an internet connection.

</details>

---

## 📁 Repo map

<div align="center">
<img src="assets/sd-repo-map.svg" alt="Map of the repository folders and files" width="92%"/>
</div>

---

## 📚 Key references

<details>
<summary><b>Show 10 key papers</b> (full list of 21 is in the report)</summary>

<br/>

| # | 📖 Work | 🏛️ Venue | 📅 Year |
|:---:|---|---|:---:|
| 1 | **Mester** et al., effect of laser rays on wound healing | *Am. J. Surg.* | 1971 |
| 2 | **Karu**, mitochondrial signalling activated by red and near-IR radiation | *Photochem. Photobiol.* | 2008 |
| 3 | **de Freitas and Hamblin**, proposed mechanisms of photobiomodulation | *IEEE JSTQE* | 2016 |
| 4 | **Huang** et al., biphasic dose response in low level light therapy | *Dose-Response* | 2009 |
| 5 | **Owliaee** et al., PBM versus electrical stimulation in diabetic foot ulcer, meta-analysis | Systematic review | 2025 |
| 6 | **Yeon** et al., self-regulating wearable OLED patch with PBM-triggered drug delivery | *Mater. Horiz.* | 2026 |
| 7 | **Jeon** et al., wearable PBM patch using a flexible red OLED | *Adv. Mater. Technol.* | 2018 |
| 8 | **Li** et al., stretchable dual-wavelength LED device for chronic infected wounds | *Nat. Commun.* | 2024 |
| 9 | **Zhang** et al., self-oxygenated wearable light-emitting bandage | *Adv. Photon. Nexus* | 2025 |
| 10 | **Kim** et al., epidermal electronics | *Science* | 2011 |

</details>

---

> [!CAUTION]
> **Safety note.** This is an academic design study and a bench demonstration. It is **not a medical device** and not medical advice. Whether light therapy suits a given wound must be decided by a qualified clinician. A real device would need photobiological safety (IEC 62471), biocompatibility (ISO 10993) and risk-management (ISO 14971) work, then an ethics-approved clinical pilot.

<div align="center">

**Prathamesh Vilas Girhe** · PRN 72423567E · TE ENTC · Guide: Mr. Ganesh Phuley
Government College of Engineering and Research, Avasari (Kh), Pune · Savitribai Phule Pune University

⭐ If this idea helps you, leave a star.

</div>
