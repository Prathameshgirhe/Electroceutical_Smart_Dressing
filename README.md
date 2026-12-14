<div align="center">

<img src="assets/banner.svg" alt="Electroceutical Smart Dressing: an animated red-light bandage" width="100%"/>

<br/>

[![Live 3D demo](https://img.shields.io/badge/LIVE-3D%20test%20bench-ff3b3b?style=for-the-badge&logo=threedotjs&logoColor=white)](https://Prathameshgirhe.github.io/Electroceutical_Smart_Dressing/assets/index.html)
[![Full report](https://img.shields.io/badge/READ-full%20report%20(PDF)-a31d36?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](docs/Electroceutical_Smart_Dressing_Report.pdf)
[![Slides](https://img.shields.io/badge/VIEW-6%20slides-5b3fa0?style=for-the-badge&logo=microsoftpowerpoint&logoColor=white)](docs/Electroceutical_Smart_Dressing_Slides.pdf)

![ESP32](https://img.shields.io/badge/MCU-ESP32-d4a52a?style=flat-square)
![Wavelength](https://img.shields.io/badge/light-630--660%20nm-ff3b3b?style=flat-square)
![Dose](https://img.shields.io/badge/dose-2--6%20J%2Fcm%C2%B2-1f8a78?style=flat-square)
![Thickness](https://img.shields.io/badge/target-%3C%200.5%20mm-5b3fa0?style=flat-square)
![Status](https://img.shields.io/badge/stage-bench%20prototype-d98e04?style=flat-square)

**An invisible, skin-like electronic bandage that delivers red-light photobiomodulation and monitors the wound while it works.**

`Prathamesh Vilas Girhe`  |  `Guide: Mr. Ganesh Phuley`  |  `Govt. College of Engineering and Research, Avasari (Kh), Pune`

<img src="assets/prototype-showcase.png" alt="Smart Wound Dressing prototype showcase: ESP32 breadboard with sensors, OLED, status LEDs and buzzer" width="100%"/>
<br/><sub>Illustrative AI-generated render of the prototype (not a photograph of the hardware).</sub>

</div>

---

## 🧭 Jump to

<div align="center">

[![idea](https://img.shields.io/badge/💡-The%20idea-e11d48?style=for-the-badge)](#-the-idea)
[![bench](https://img.shields.io/badge/🧊-Live%203D%20bench-7c3aed?style=for-the-badge)](#-live-3d-test-bench)
[![circuit](https://img.shields.io/badge/🔌-Circuit-2563eb?style=for-the-badge)](#-circuit-diagram)
[![logic](https://img.shields.io/badge/🧠-How%20it%20thinks-0f9d84?style=for-the-badge)](#-how-the-system-thinks)
[![proto](https://img.shields.io/badge/🛠️-Prototype-f59e0b?style=for-the-badge)](#-working-prototype)
[![numbers](https://img.shields.io/badge/📊-Feasibility-db2777?style=for-the-badge)](#-feasibility-numbers)
<br/>
[![proof](https://img.shields.io/badge/🔬-Proven%20or%20not-e11d48?style=for-the-badge)](#-what-is-proven-and-what-is-not)
[![report](https://img.shields.io/badge/📕-Full%20report-7c3aed?style=for-the-badge)](#-full-report)
[![road](https://img.shields.io/badge/🗺️-Roadmap-2563eb?style=for-the-badge)](#-roadmap)
[![run](https://img.shields.io/badge/🚀-Run%20it-0f9d84?style=for-the-badge)](#-run-it-yourself)
[![repo](https://img.shields.io/badge/📁-Repo%20map-f59e0b?style=for-the-badge)](#-repo-map)
[![refs](https://img.shields.io/badge/📚-References-db2777?style=for-the-badge)](#-key-references)

</div>

---

## 💡 The idea

When healing stalls, a wound becomes chronic. Diabetic foot ulcers, vascular disease, sustained pressure and old age all push wounds into that state, and today's tools leave a gap:

| ❌ Today | ✅ This project |
|---|---|
| 🩹 Passive dressings that only cover the wound | 🔴 Red light at 630-660 nm that wakes up the cells that rebuild tissue |
| 🏥 Light therapy that needs a clinic visit | 🏠 A thin patch worn at home |
| ⏱️ Dose set by the operator's stopwatch | 🎯 Dose set by the device: 4 J/cm² in 13.3 minutes at 5 mW/cm² |
| 🙈 No feedback about the wound | 🚦 Temperature, moisture and light sensing with a traffic-light status |

<div align="center">
<img src="assets/concept-infographic.png" alt="Concept infographic of the smart dressing on an arm with a phone app" width="88%"/>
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

A full 3D model of the breadboard prototype that runs in your browser. Drag a sun, a flame or a blood drop onto its sensor and the OLED, the ten LEDs and the buzzer react exactly like the hardware.

<div align="center">

### [🚀 Open the live 3D test bench](https://Prathameshgirhe.github.io/Electroceutical_Smart_Dressing/assets/index.html)

<img src="assets/3d-hardware-model.png" alt="3D model of the ESP32 smart wound dressing breadboard" width="92%"/>

</div>

> [!TIP]
> **What to try**
>
> 1. ☀️ Click **Sun on LDR** and the light reading climbs. Past the limits the status moves from GOOD to FAIR to SERIOUS.
> 2. 🔥 Click **Heat on thermistor** to raise the temperature toward the 38 °C cut-off.
> 3. 🩸 Click **Blood on sensor** and watch moisture rise as the stain spreads over the capacitive sensor.
> 4. 🔔 Turn **Buzzer sound** on, then trigger SERIOUS to hear the alarm.
> 5. 🎥 Use **Front view**, **Top view** and **LED side**, or drag empty space to orbit.
> 6. ⚙️ Open **Thresholds** and match the limits to your firmware.

<div align="center">
<img src="assets/status-cycle.svg" alt="Animated cycle of the display, LED bar and buzzer through GOOD, FAIR and SERIOUS" width="86%"/>
<br/><sub>The three device states, looping. Worst sensor wins.</sub>
</div>

<br/>

| 🎚️ Sensor | 🟡 Fair at | 🔴 Serious at |
|---|---|---|
| ☀️ Light (LDR) | 🟡 70 % | 🔴 90 % |
| 🌡️ Temperature (thermistor) | 🟡 35 °C | 🔴 38 °C |
| 💧 Moisture (capacitive) | 🟡 40 % | 🔴 80 % |

> [!NOTE]
> These are the simulator defaults and can be edited live. Set them to match your own code.

---

## 🔌 Circuit diagram

<div align="center">
<img src="assets/circuit.svg" alt="Animated circuit diagram: three analog sensors, ESP32, I2C OLED, ten LEDs and a buzzer" width="100%"/>
</div>

### 🧾 Bill of materials

| 🧩 Part | 🎯 Role | 🔗 Interface |
|---|---|---|
| 🧠 **ESP32 dev board** | Reads sensors, drives outputs, runs the status logic | 3.3 V logic, USB powered |
| ☀️ **LDR light module** | Light level on the dressing | 🟦 Analog (ADC) |
| 🌡️ **Thermistor** with resistor divider | Skin-temperature proxy | 🟦 Analog (ADC) |
| 💧 **Capacitive soil moisture sensor** V2.0.0 | Exudate saturation proxy | 🟦 Analog (ADC) |
| 🖥️ **0.96 in OLED** | Status, moisture bar, temperature, LDR | 🟪 I2C (SDA, SCL) |
| 🚦 **3 green, 2 yellow, 5 red LEDs** | Ten-step status bar, each with a series resistor | 🟧 GPIO outputs |
| 🔔 **Buzzer** | Alarm in the SERIOUS state | 🟧 GPIO via series resistor |
| 🪵 **Breadboard and jumpers** | Proof-of-concept wiring | n/a |

> [!IMPORTANT]
> GPIO pin numbers are not drawn because they depend on your sketch. Add your pin table here once you commit the firmware.

---

## 🧠 How the system thinks

### 🟢🟡🔴 Prototype logic (what the bench does today)

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Segoe UI, Arial','lineColor':'#7c3aed','fontSize':'15px','primaryColor':'#ede9fe','primaryBorderColor':'#7c3aed','primaryTextColor':'#1f1230'}}}%%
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

### 🏗️ Full dressing architecture (proposed in the report)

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

### 🔁 Treatment loop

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

### 🥞 Six-layer laminate, outside to skin

<div align="center">
<img src="assets/laminate.svg" alt="Six-layer laminate drawn as a coloured stack: top film, encapsulation, red emitter, sensors, control island, hydrogel pad" width="92%"/>
</div>

---

## 🛠️ Working prototype

**Prototype V1.0** is a breadboard proof of concept for the **sensing, display and alert branch** of the dressing, built around an ESP32. The [showcase image](assets/prototype-showcase.png) illustrates the layout.

### 🧩 What is on the board

| Block | Parts | What it does |
|---|---|---|
| 🧠 Control | ESP32 dev board, USB powered | Reads the sensors and runs the status logic |
| 📡 Sensing | LDR module, thermistor, capacitive moisture sensor | Light level, temperature and moisture readings |
| 🖥️ Display | 0.96 in I2C OLED | Shows status, moisture, temperature and LDR values |
| 🚦 Alerts | 3 green, 2 yellow, 5 red LEDs and a buzzer | Signals GOOD, FAIR or SERIOUS |

### ⚙️ How it works

1. The ESP32 reads all three sensors.
2. Each reading is compared with its thresholds, and the worst sensor sets the status.
3. The OLED and LED bar show the result, and the buzzer sounds in the SERIOUS state.

### 🚧 Not part of this prototype yet

The red-light therapy emitter, wireless link, phone app, battery power and skin-like laminate are proposed in the report. The board has not been tested on patients or wounds.

### 📋 Recorded states

The status escalates from GOOD to SERIOUS as moisture rises from 2 % to 84 %.

| | 🟢 Dry dressing | 🔴 Saturated dressing |
|---|---|---|
| 🚦 Status | 🟢 **GOOD** (green LEDs lit) | 🔴 **SERIOUS** (red LEDs lit) |
| 💧 Moisture | 2 % | 84 % |
| 🌡️ Temperature | 22.2 °C | 20.8 °C |
| ☀️ LDR | 83 % | 85 % |

<div align="center">
<img src="assets/slides/slide-4.png" alt="Slide showing the real breadboard in GOOD and SERIOUS states" width="86%"/>
</div>

---

## 📊 Feasibility numbers

The report is a literature-backed design study. Every number below is either quoted from published work or derived from stated assumptions.

> [!WARNING]
> **No new lab or clinical measurements were made.** All figures are design estimates.

<div align="center">
<img src="assets/feasibility-dashboard.svg" alt="Dashboard: dose time, light loss versus gap, battery runtime and where one session's energy goes" width="96%"/>
</div>

### ⏱️ Dose

`D = I × t`, so 4 J/cm² at 5 mW/cm² takes 800 s. Minutes needed per session:

| 💡 Irradiance | 🟢 2 J/cm² | 🔴 **4 J/cm²** (default) | 🟣 6 J/cm² |
|---|---|---|---|
| 🔅 2 mW/cm² | 16.7 min | 🟡 33.3 min | 🟠 50.0 min |
| 🔆 **5 mW/cm²** | 🟢 6.7 min | ⭐ **13.3 min** | 🟡 20.0 min |
| ☀️ 10 mW/cm² | 🟢 3.3 min | 🟢 6.7 min | 🟢 10.0 min |

### 🔍 Light loss grows fast with any gap

Conformability is an optical requirement, not just a comfort one.

| 📏 Gap | 💡 Light lost |
|---|---|
| 🟢 under 0.1 mm | 🟢 below 1 % |
| 🟡 1 mm | 🟡 7 % |
| 🔴 10 mm | 🔴 **56 %** |

### 🔋 Energy is the real engineering limit

At 18.2 mA/cm² and an assumed 5 V drive, the emitter draws **91 mW/cm²** for 5 mW/cm² of light (5.5 % wall-plug efficiency).

| 📐 Emission area | ⚡ Energy per session | 🔋 Runtime on 300 mAh | 🪫 Capacity for 7 days |
|---|---|---|---|
| 🟢 10 cm² | 0.20 Wh | 🟢 2.1 days | about 1010 mAh |
| ⭐ **15 cm² (baseline)** | **0.30 Wh** | 🟡 **1.4 days** | **about 1490 mAh** |
| 🔴 25 cm² | 0.51 Wh | 🔴 0.9 days | about 2450 mAh |

### 🎁 Other findings

| 🌡️ Heat | ♻️ Lifetime | 🌞 Harvesting |
|---|---|---|
| Skin surface stays near **31 °C** at 5 mW/cm² in published OLED patches. Limit set at **38 °C**. | About **1950 sessions** to 90 % output, close to three years at two sessions a day. | Body heat is **over 1000 times too weak** to drive the emitter. It could at most trickle-charge the sensing electronics. |

---

## 🔬 What is proven and what is not

Every feature in the report carries an evidence tier, so nothing is oversold.

<div align="center">
<img src="assets/evidence-tiers.svg" alt="Donut chart of 14 features: 3 established, 4 prototype-demonstrated, 7 proposed" width="92%"/>
</div>

> [!IMPORTANT]
> Animal data show a real but **moderate** effect from light alone (mice: 35 % to 47 % closure at day 14). A specific percentage reduction in healing time in humans cannot be claimed from existing evidence.

---

## 📕 Full report

<div align="center">

**[📥 Download the full report (PDF)](docs/Electroceutical_Smart_Dressing_Report.pdf)**  |  **[📥 Download the 6 slides (PDF)](docs/Electroceutical_Smart_Dressing_Slides.pdf)**

<img src="assets/report-cover-01.png" alt="Report cover page" width="34%"/>

<br/><br/>

<img src="assets/chapters.svg" alt="Six chapter cards: introduction, literature, system design, feasibility, results, conclusions" width="92%"/>

</div>

<details>
<summary><b>📖 Chapter-by-chapter summary of the full report</b></summary>

<br/>

> [!NOTE]
> **Abstract.** Chronic wounds carry a heavy clinical and economic burden, yet most dressings are passive. The report proposes an ultra-thin, skin-conformal electronic bandage combining a 630-660 nm red emitter, exudate-handling layers, temperature and moisture sensing, a low-power microcontroller with wireless link and a thin rechargeable battery, targeting under 0.5 mm. It is a design and feasibility study built on published OLED and LED patch data.

#### 🔴 Chapter 1, Introduction
Background on wound healing, the problem statement (passive dressings, clinic-bound phototherapy, dose uncertainty, no feedback, engineering constraints), the concept, aim and six objectives, scope and limitations, and the evidence-tier convention (E, P, F). "Invisible" is defined as thin, translucent when off, and free of bulky hardware.

#### 🌸 Chapter 2, Literature review
- 🩸 Four overlapping healing phases: haemostasis, inflammation, proliferation, remodelling.
- 🔴 PBM uses red (630-670 nm) or near-infrared (810-850 nm) light; the 700-780 nm band is weak because cytochrome c oxidase absorbs poorly there.
- 🔋 Mechanism: photons are absorbed by cytochrome c oxidase, relieving nitric-oxide inhibition and raising ATP, with transient ROS and NO signalling.
- 📈 Biphasic (Arndt-Schulz) dose response, with best fibroblast migration at 2-6 J/cm².
- 🏥 Clinical: a 2025 meta-analysis of 21 diabetic foot ulcer studies gave a standardised mean change of 1.79 (95 % CI 0.18-3.39) for PBM against 0.36 for electrical stimulation.
- 🩹 Four wearable studies reviewed: flexible OLED patch (0.82 g, 676 µm), 630 nm OLED with drug-releasing nanoparticles, stretchable phone-controlled LED patch, and a 660 nm LED fabric bandage.

#### 🟠 Chapter 3, System design and methodology
Six-step method, design inputs table, seven functional requirements, the six-layer laminate, OLED versus micro-LED comparison (baseline is a thin-film-encapsulated 630 nm OLED), encapsulation (unencapsulated devices fell below 50 % output in 10 h, encapsulated ones held 90 % for about 434 h), sensor layer, control island, closed-loop logic, traffic-light status meaning, three routes toward an invisible device, safety standards, and the optional electrical-stimulation module.

#### 🟢 Chapter 4, Feasibility and design analysis
Dose equations, optical coupling, emitter power (`P = J × V`), energy per session and battery runtime, the self-powered question, thermal analysis (about 94 % of electrical input becomes heat), lifetime (about 1953 sessions to LT90, nearly three years at two sessions a day), and a design-parameter summary.

#### 🔵 Chapter 5, Results and discussion
Principal findings, the 14-feature evidence map, size of the benefit in published data, comparison with conventional bandages and clinic lamps, technology readiness, an eight-item risk table (R1-R8) with mitigations and a likelihood-impact matrix, discussion of the original banner claims, and limitations.

#### 🟣 Chapter 6, Summary and conclusions
Seven conclusions: red-light PBM is an established adjunct basis; OLED and LED patches are technically credible; emitter energy demand, not electronics, is the main barrier; harvesting cannot power the emitter; optical coupling is critical; many features remain proposals; human benefit is plausible but unproven. Future work follows the roadmap below.

#### 📎 Appendices
Project banner (WOUND-SENSE), the full calculation worksheet, and the standards checklist (IEC 62471, ISO 10993-1, ISO 14971). 21 references in IEEE style.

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
<img src="assets/roadmap.svg" alt="Colour-coded development roadmap from bench prototype to first-in-human pilot, months 0 to 34" width="96%"/>
</div>

---

## 🚀 Run it yourself

### 💻 See the 3D bench locally

```bash
git clone https://github.com/YOUR-USERNAME/electroceutical-smart-dressing.git
cd electroceutical-smart-dressing/docs
python3 -m http.server 8000
# open http://localhost:8000
```

### 🌍 Publish it with GitHub Pages

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Segoe UI, Arial','lineColor':'#7c3aed','fontSize':'14px'}}}%%
flowchart LR
    A[1️⃣ Push repo<br/>to GitHub]:::a ==> B[2️⃣ Settings<br/>then Pages]:::b ==> C[3️⃣ main branch<br/>folder /docs]:::c ==> D[4️⃣ Wait a minute]:::d ==> E([🎉 Demo is live]):::e
    classDef a fill:#e11d48,stroke:#9f1239,stroke-width:3px,color:#fff;
    classDef b fill:#f59e0b,stroke:#b45309,stroke-width:3px,color:#1f1230;
    classDef c fill:#0f9d84,stroke:#065f4f,stroke-width:3px,color:#fff;
    classDef d fill:#2563eb,stroke:#1e3a8a,stroke-width:3px,color:#fff;
    classDef e fill:#7c3aed,stroke:#4c1d95,stroke-width:3px,color:#fff;
```

1. Push this repo to GitHub.
2. Go to **Settings, Pages**.
3. Set **Source** to *Deploy from a branch*, **Branch** to `main`, folder `/docs`.
4. After a minute your demo is live at `https://YOUR-USERNAME.github.io/electroceutical-smart-dressing/`.
5. Replace every `YOUR-USERNAME` in this README with your GitHub username.

> [!NOTE]
> The 3D page loads Three.js from a CDN, so viewers need an internet connection.

---

## 📁 Repo map

<div align="center">
<img src="assets/repo-map.svg" alt="Colour-coded map of the repository folders and files" width="92%"/>
</div>

---

## 📚 Key references

| # | 📖 Work | 🏛️ Venue | 📅 Year |
|---|---|---|---|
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

The full list of 21 references is in the [report](docs/Electroceutical_Smart_Dressing_Report.pdf).

---

## ⚠️ Safety note

> [!CAUTION]
> This is an academic design study and a bench demonstration. It is **not a medical device** and not medical advice. Whether light therapy suits a given wound must be decided by a qualified clinician. Any real device would need photobiological safety (IEC 62471), biocompatibility (ISO 10993) and risk-management (ISO 14971) work, then an ethics-approved clinical pilot.

---

<div align="center">

**Prathamesh Vilas Girhe** · PRN 72423567E · TE ENTC · Guide: Mr. Ganesh Phuley
Government College of Engineering and Research, Avasari (Kh), Pune · Savitribai Phule Pune University

⭐ If this idea helps you, leave a star.

</div>
