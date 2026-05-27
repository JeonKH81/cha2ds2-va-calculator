# CHA₂DS₂-VA Calculator

Single-file HTML calculator for stroke risk stratification in atrial fibrillation (AF), implementing the simplified **CHA₂DS₂-VA score** per the **2024 ESC AF Guidelines**.

**Live demo**: https://jeonkh81.github.io/cha2ds2-va-calculator/

---

## About the score

CHA₂DS₂-VA is the 2024 ESC update of CHA₂DS₂-VASc that **removes the Sex category (Sc)**. Female sex is now considered a *risk modifier* rather than an *independent risk factor*, simplifying clinical decision-making.

| Criterion | Points |
|---|---:|
| **C** — Congestive heart failure / LV dysfunction (incl. HFpEF/HFmrEF) | 1 |
| **H** — Hypertension (BP > 140/90 mmHg or on therapy) | 1 |
| **A** — Age ≥ 75 | **2** |
| **D** — Diabetes mellitus | 1 |
| **S** — Stroke / TIA / Thromboembolism (history) | **2** |
| **V** — Vascular disease (prior MI, PAD, or aortic plaque) | 1 |
| **A** — Age 65–74 | 1 |
| **Maximum** | **7** |

## Recommendation (2024 ESC)

| Score | Risk | Recommendation |
|:---:|---|---|
| **0** | Very low | OAC not recommended |
| **1** | Low-to-moderate | Consider OAC (Class IIa) |
| **≥ 2** | Elevated | OAC recommended (Class I) — DOAC preferred over VKA |

## Features

- **Zero dependencies** — single HTML file, runs offline
- Real-time score calculation with color-coded risk tier
- Automatic dark mode (`prefers-color-scheme`)
- Korean UI with Pretendard / Noto Sans KR font stack
- Mobile-responsive layout

## Usage

Open `index.html` in any modern browser, or use the live demo above.
For local hosting: `python3 -m http.server` and open `http://localhost:8000`.

## Clinical notes

- **AHA / ACC / HRS (2023)** still use CHA₂DS₂-VASc. Apply the score consistent with your local guideline.
- Always consider **HAS-BLED** (bleeding risk), renal function (CrCl/eGFR), and biomarkers (hs-cTnT, NT-proBNP) alongside the score for shared decision-making.
- Stroke risk scores have only **modest** discriminative ability (c-statistic ≈ 0.6). Use clinical judgment; the **ABC-Stroke score** (biomarker-based) may improve risk reclassification in the intermediate range.
- Reassess periodically — risk factors and score evolve over time.

## Disclaimer

This tool is for **educational and clinical decision-support purposes only**. It does not replace clinical judgment, current guideline review, or individualized patient assessment. The author assumes no liability for clinical decisions made using this tool.

## Reference

Van Gelder IC, Rienstra M, Bunting KV, et al. **2024 ESC Guidelines for the management of atrial fibrillation developed in collaboration with the European Association for Cardio-Thoracic Surgery (EACTS).** *European Heart Journal*, 2024.
