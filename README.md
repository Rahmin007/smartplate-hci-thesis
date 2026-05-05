# 🍽️ SmartPlate — Understanding Food Selection Behavior Using HCI-Driven Smart Menu Interfaces

> **B.Sc. Thesis | BRAC University | Department of Computer Science and Engineering | January 2026**
> 
> **Also published as an IEEE Access paper**

---

## 👥 Authors

| Name | Student ID |
|---|---|
| Rahmin Amer Zaman | 24341221 |
| Saiara Kabir | 21301200 |
| MD Sidratul Muntaha Khan | 21241020 |
| MD Rashadat Abdullah Rahman | 21301544 |

**Supervisor:** Dibyo Fabian Dofadar, Lecturer, CSE — BRAC University  
**Secondary Supervisor:** Md. Sabbir Ahmed, Lecturer, CSE — BRAC University  
**Co-Supervisor:** Dr. Md. Golam Rabiul Alam, Professor, CSE — BRAC University

---

## 📌 Abstract

Food waste in university cafeterias is a persistent sustainability challenge driven by the gap between customer food expectations and actual consumption. Conventional approaches focus on post-consumption monitoring, missing the most critical moment — the point of food selection.

This research applies **Human-Computer Interaction (HCI)** principles to investigate how smart menu systems can intervene at the decision point to reduce food waste. Using surveys with **50 respondents** and semi-structured interviews with **20 stakeholders** (students, faculty, cafeteria staff, and management), three menu paradigms were evaluated:

| Menu Type | Description |
|---|---|
| **Control (Traditional)** | Simple list — food names and prices only |
| **Info-Lite (Basic Smart)** | Adds calorie count and nutritional info |
| **Info-Rich (Advanced Smart)** | Adds food photos, waste metrics, sustainability icons, CO₂ data |

Thematic analysis revealed four root causes of food waste: **expectation-reality discrepancies**, **time-stressed decisions**, **social factors**, and **lack of portion control**. The Info-Rich smart menu showed the strongest behavioral outcomes, leading to the design of the **SmartPlate** prototype in Figma.

---

## 📊 Key Results

| Metric | Control Menu | Info-Lite Menu | Info-Rich Menu |
|---|---|---|---|
| Avg. Decision Time (sec) | 28 | 45 | 52 |
| Perceived Usefulness (1–5) | 2.1 | 3.8 | **4.5** |
| Waste Intention (1–5, lower = better) | 3.4 | 2.9 | **2.3** |
| Sustainable Choice Selection | 22% | 35% | **58%** |

- **73.2%** of respondents preferred the SmartPlate smart menu over the existing cafeteria menu
- **55%** said they would likely waste less food when using the Info-Rich smart menu
- **58.5%** strongly agreed that sustainability/dietary icons were helpful
- **51.2%** said food photos helped them make better decisions

---

## 🎨 SmartPlate Prototype

The **SmartPlate** prototype was built in **Figma** as a high-fidelity interactive mockup of a real-world digital ordering kiosk. It consists of **15 screens** across three functional layers:

### Ordering Layer
- **Welcome Screen** — sustainability priming with carbon labels and a single "Start Order" CTA
- **Today's Kitchen (Menu Browse)** — real cafeteria food photos with colour-coded waste badges (🟢 LOW / 🟡 MEDIUM / 🔴 HIGH) and live CO₂ labels
- **Item Detail Pages** — three-band layout: macronutrients → Portion Selector with waste averages → allergens and sourcing
- **Sustainability Alert Modal** — triggered automatically on high-waste portion selection; presents social proof, CO₂ impact, and a side-by-side portion comparison
- **Order Confirmation & Pickup Token** — reduces time anxiety; includes "Save as Regular" and CO₂ saved feedback

### Sustainability Layer
- **Sustainability Dashboard** — KPIs for carbon footprint, total waste saved, and eco-points; daily waste reduction trends chart
- **Eco Impact Journey** — personal carbon neutral goal, comparative framing vs. standard meals

### Engagement Layer
- **Rewards & Points** — gamified tiers (Bronze → Gold → Platinum) with redeemable discounts
- **Student Account & Profile** — Eco-Score, Trees Saved, Water Conserved; goal-gradient milestone tracker

### SmartPlate Menu — Environmental Data

| Dish | Price | KCAL | CO₂e | Waste Badge |
|---|---|---|---|---|
| Plain Khichuri | 30 Tk | 320 | 0.3 kg | 🟢 LOW (2%) |
| Mixed Fried Rice | 60 Tk | 520 | 0.6 kg | 🟢 LOW (5%) |
| Egg Bhuna | 30 Tk | 310 | 0.4 kg | 🟢 LOW (2%) |
| Polaw | 35 Tk | 350 | 0.4 kg | 🟢 LOW (2%) |
| Chinese Vegetable | 45 Tk | 180 | 0.2 kg | 🟢 LOW (2%) |
| Fried Chicken | 75 Tk | 680 | 1.2 kg | 🟡 MEDIUM (12%) |
| Chicken Curry | 80 Tk | 410 | 1.1 kg | 🔴 HIGH (20%) |

---

## 🧠 Theoretical Framework

This research draws on three primary theories:

- **Technology Acceptance Model (TAM)** — how students and staff perceive electronic menu interfaces in terms of ease of use and usefulness
- **Nudge Theory** — how visual cues (waste percentages, sustainability icons) promote sustainable decisions without restricting freedom of choice
- **Dual Process Theory** — fast (System 1) vs. deliberative (System 2) decision-making; most cafeteria decisions happen under System 1, so low-effort interface design is critical

Additional theories applied: Cognitive Dissonance Theory, Hedonic Consumption Theory, Social Norms Theory, Social Identity Theory, Cognitive Load Theory, Decision Fatigue, Libertarian Paternalism.

---

## 🔬 Methodology

```
Problem Identification
        ↓
Literature Review & Research Gap Analysis
        ↓
Design of 3 Menu Paradigms (Control / Info-Lite / Info-Rich)
        ↓
Prototype Development (Figma-based interactive mockups)
        ↓
Quantitative Data Collection (Google Forms survey, n=50)
        ↓
Qualitative Data Collection (Semi-structured interviews, n=20)
        ↓
Data Analysis (Descriptive statistics + Thematic analysis)
        ↓
Comparison of Menu Paradigms (Behavioral and perceptual impact)
        ↓
Implementation Framing (Resource-constrained cafeteria context)
```

**Participants:** Students, faculty members, cafeteria staff, and management at BRAC University  
**Qualitative Analysis:** Inductive thematic analysis (Braun & Clarke, 2006)  
**Ethics:** Informed consent obtained; participants anonymised as P01–P20

---

## 📋 Qualitative Themes

| Theme | Key Finding |
|---|---|
| **Expectation–Reality Mismatch** | Food was wasted when visual expectations weren't met — photos and accurate descriptions directly reduce this |
| **Social & Operational Friction** | Students reject food to conform to peer norms; cafeteria staff resist new systems during peak hours |
| **Decision Timing & Cognitive Pressure** | Students make instant choices under time pressure — brief, icon-based info outperforms text-heavy menus |
| **Information as Awareness & Control** | Waste statistics and portion control options made participants feel more environmentally responsible |

---

## 📁 Repository Structure

```
smartplate-hci-thesis/
│
├── README.md                          ← You are here
│
├── papers/
│   ├── T2430461_Final_Thesis_Report.pdf    ← Full thesis (80+ pages)
│   └── T2430461_IEEE_Report.pdf            ← IEEE Access paper version
│
├── prototype/
│   └── figma_link.md                  ← Link to Figma prototype
│
└── research/
    ├── survey_questions.md            ← Survey instrument
    └── interview_questions.md        ← Semi-structured interview guide
```

---

## 🔗 Links

- 📄 **Full Thesis:** See `papers/T2430461_Final_Thesis_Report.pdf`
- 📰 **IEEE Paper:** See `papers/T2430461_IEEE_Report.pdf`
- 🎨 **Figma Prototype:** [View SmartPlate on Figma](https://www.figma.com/design/lrSs7fiyzY62A5yHlfLyEk/smart-plate?node-id=0-1&t=U81NE7zz1ai5NvlT-1)

---

## 💡 Future Work

- Implement kitchen sensors for real-time waste tracking (replacing estimated values)
- Calculate accurate CO₂ and water footprints using locally sourced ingredient data from Bangladesh
- Make Carbon Neutral Goals dynamic based on individual monthly consumption
- Generate monthly impact reports (CO₂, water, food waste) with visual graphs
- Provide supply chain traceability through direct local farmer sourcing
- Track plastic usage and energy savings through compostable packaging metrics
- Develop a mobile companion app for pre-ordering and sustainability tracking

---

## 📖 Citation

If you use or reference this work, please cite:

```
R. A. Zaman, S. Kabir, M. S. M. Khan, and M. R. A. Rahman,
"Understanding Food Selection Behavior Using HCI-Driven Smart Menu Interfaces,"
B.Sc. Thesis, Dept. of Computer Science and Engineering, BRAC University,
Dhaka, Bangladesh, January 2026.
```

---

## 🏛️ Acknowledgements

The authors thank thesis supervisor **Dibyo Fabian Dofadar** and secondary supervisor **Md. Sabbir Ahmed** for their guidance throughout this research. Gratitude is also extended to co-supervisor **Dr. Md. Golam Rabiul Alam**, the Department of CSE at BRAC University, and all 70 study participants for their time and cooperation.

---

*© 2026 BRAC University. All rights reserved.*
