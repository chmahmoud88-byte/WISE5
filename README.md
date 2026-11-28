# WISE5 Greenness Index Tool

## 🔬 Overview
WISE5 is a web-based greenness index tool developed for liquid chromatographic analytical methods.

The tool combines operational conditions, analytical performance, solvent and reagent hazard, resource consumption, and method complexity into a single weighted WISE5 score (0–1).

WISE5 is an operational and chemical greenness index. It is **not** a life-cycle sustainability assessment: direct energy use, sample preparation, total waste, solvent production/disposal and life-cycle impacts are not included.

WISE5 provides both a numerical evaluation and a circular visualization to support the development and comparison of greener chromatographic methods.

---

## 🚀 Features

- ✅ Weighted scoring model (WISE5 score, 0–1)
- ✅ Circular visualization of the eight scoring categories
- ✅ Real-time calculation
- ✅ Green analytical chemistry evaluation
- ✅ Comparative assessment of chromatographic methods
- ✅ Interactive web interface
- ✅ GHS/NFPA-informed solvent greenness scoring
- ✅ Reagent/additive-based hazard profile scoring
- ✅ Parameter-level evaluation breakdown table
- ✅ Export results as high-resolution PNG
- ✅ Export results as a one-page PDF report
- ✅ No installation required (runs directly in the browser)

---

## 🧪 Parameters Included

### Operational Parameters
- Flow rate
- Analysis time
- Temperature

### Analytical Performance
- Resolution (Rs)

### Solvent & Environmental Parameters
- Solvent type (scored per solvent — see **Solvent Greenness Scoring** below)
- Organic solvent percentage
- Solvent consumption (derived from flow rate × analysis time)
- Hazard profile (scored per reagent/additive — see **Hazard Profile Scoring** below)

### Method Characteristics
- Instrument type (HPLC / UPLC)
- Number of analytes

These ten parameters (nine inputs plus the derived solvent consumption) are normalized and combined into eight weighted scoring categories (Operational Efficiency, Analytical Performance, Solvent Type, Composition, Consumption, Hazard Profile, Instrument Efficiency, Method Complexity) to compute the final WISE5 score.

---

## 🧴 Solvent Greenness Scoring

Solvent-specific scores (*P*₍solv₎) are informed by GHS hazard classification ([UN GHS, 11th revised edition](https://unece.org/transport/standards/transport/dangerous-goods/ghs-rev11-2025)) and NFPA 704 ratings ([NFPA 704, 2027 Edition](https://www.nfpa.org/codes-and-standards/nfpa-704-standard-development/704)), together with solvent-specific environmental and toxicological considerations (biodegradability, VOC status, persistence). Scores are expert-assigned tier scores; they are not derived from a single fixed formula. The rules that define each tier are given in Table 4a of the manuscript.

| Solvent | Score |
|---|---|
| Water | 1.00 |
| Buffer | 0.95 |
| Ethanol | 0.90 |
| Isopropanol | 0.80 |
| Ethyl acetate | 0.80 |
| Acetone | 0.80 |
| Methanol | 0.70 |
| Acetonitrile | 0.40 |
| Tetrahydrofuran (THF) | 0.30 |
| Dichloromethane (DCM) | 0.10 |
| Chloroform | 0.10 |
| Toluene | 0.10 |
| n-Hexane | 0.10 |
| Custom | user-defined (0.00–1.00) |

The score of acetonitrile (0.40) below methanol (0.70) is a judgment about factors that the GHS category does not capture (VOC emissions, energy-intensive production, toxic combustion products). Users who weigh these factors differently can enter a custom value.

---

## ☣️ Hazard Profile Scoring

The hazard profile is scored once per method, using the single highest-hazard reagent or additive present (the one with the lowest score in the table below), for example buffers, acids, bases, oxidizers or titrants. Mobile-phase organic solvents are not scored here because they are scored under Solvent Type. Scores refer to the pure reagent; the concentration at which it is used is not considered. Formic acid and TFA (corrosive acids, GHS Skin Corr. 1A) are scored in the HCl / H₂SO₄ tier, and triethylamine (volatile corrosive flammable base with acute toxicity) in the ammonia tier, by the closest-GHS-classification rule. Any other reagent that is not listed can be entered as a custom value.

| Reagent / Additive | Score |
|---|---|
| None | 1.00 |
| Water / Buffer | 0.95 |
| Weak acid/base | 0.90 |
| Acetic acid | 0.85 |
| HCl / H₂SO₄ / formic acid / trifluoroacetic acid (TFA) | 0.80 |
| H₃PO₄ | 0.75 |
| NaOH / KOH | 0.70 |
| Ammonia / triethylamine | 0.65 |
| Reducing agents | 0.60 |
| H₂O₂ | 0.50 |
| Organic oxidants | 0.45 |
| Metal catalysts | 0.40 |
| Strong oxidizers | 0.35 |
| Toxic reagents | 0.30 |
| Custom | user-defined (0.00–1.00) |

---
Screenshot of the tool for the default case (see Supplementary Figure S1 of the manuscript):

![WISE5 tool output for the default case: WISE5 = 0.97 (0.9695 to four decimals)](screenshots/Figure_S1_tool_default_case.png)

The default case is ethanol, 0.5 mL/min, 5 min, 30 °C, Rs = 2.0, 30% organic, UPLC, 2 analytes and no hazardous reagent. See also the [input form](screenshots/tool_inputs_default_case.png) and the [parameter breakdown with the inputs list](screenshots/tool_breakdown_default_case.png).

## ⚠️ Scope and Limitations

- WISE5 is an operational and chemical greenness index, not a life-cycle assessment and not a measure of overall sustainability.
- Flow rate and analysis time contribute to two categories (Operational Efficiency, and Consumption through their product). This is a deliberate design choice and it affects rankings (manuscript Section 3.10).
- Normalisation is threshold-based, so scores change in discrete steps. Operational Efficiency is rounded to two decimals, as in Table S3 of the manuscript.
- The calculation is deterministic: identical inputs give identical scores. Different users may choose different inputs for the same method (for example the hazard tier of an unlisted reagent, or the organic percentage of a gradient), so **report the inputs together with the score**. The PDF report lists the inputs used.
- Scores are displayed to two decimals; the 4-decimal score is shown below the breakdown table.
- Weights, solvent scores and hazard scores are expert-assigned and have not been calibrated or validated against measured environmental data.

---

## 📝 Entering Inputs From a Published Paper

Apply these rules to every method so that different users get the same inputs (the pilot showed that the hazard reagent and gradient conditions are where users differ):

- **Hazard reagent:** use the highest-hazard reagent or additive in the routine procedure: mobile phase, buffers, pH adjusters and diluents (sample-preparation reagents are outside the scope of WISE5 and are not scored). Do **not** count reagents used only for forced-degradation (stress) studies or for preparing reference standards. If the reagent is not listed, use the closest tier (for example, perchloric acid is scored as *Strong oxidizers*) or a Custom value, and report which.
- **Organic percentage in a gradient:** enter the maximum organic percentage reached.
- **Resolution (Rs):** enter the smallest value reported for the analyte pairs. If the paper reports none (for example, a single analyte), enter a value below 2 so that the lowest class (0.70) is used, and state this.
- **Contradictions inside a paper:** use the operating conditions tabulated for the method in the paper (for [31]: 0.8 mL/min, 50 °C, 20 min; the Results give 1.0 mL/min and 30 °C), and note the alternative.
- **Always report the inputs together with the score** (the tool's PDF lists them).

---

## 📊 Output

- WISE5 score (0–1 scale)
- Circular chart of the eight scoring categories
- Greenness class:
  - 🟢 Excellent
  - 🟡 Good
  - 🟠 Moderate
  - 🔴 Poor
- Individual parameter contribution analysis
- Downloadable PNG chart and PDF summary report

---

## 📈 Scoring Model

WISE5 uses a weighted evaluation framework:

```text
WISE5 = Σ (Wi × Pi)
```

Where:

- Wi = scoring category weight
- Pi = normalized category score (0–1)

### Category Weights

| Scoring Category | Weight (Wi) |
|---|---|
| Operational Efficiency | 0.15 |
| Analytical Performance | 0.10 |
| Solvent Type | 0.20 |
| Composition | 0.15 |
| Consumption | 0.10 |
| Hazard Profile | 0.15 |
| Instrument Efficiency | 0.05 |
| Method Complexity | 0.10 |

Weighting factors were assigned by author judgment, informed by the relative emphasis placed on solvent- and hazard-related impact in established green analytical chemistry metrics (Eco-Scale, GAPI, AGREE), rather than derived through formal expert elicitation or a structured multicriteria decision method. They have not been empirically calibrated. A weight-sensitivity and rank-stability analysis on seven published methods is reported in the manuscript (Section 3.10) and can be reproduced with `wise5_weight_sensitivity.py`.

### Score Interpretation

| Score | Greenness class |
|---------|---------|
| ≥ 0.80 | Excellent |
| ≥ 0.60 and < 0.80 | Good |
| ≥ 0.40 and < 0.60 | Moderate |
| < 0.40 | Poor |

The classes are proposed interpretive ranges for comparing methods. Agreement of WISE5 with other greenness tools (AGREE, MoGAPI, AMGS) shows consistency with those tools, not environmental accuracy.

---

## 🌐 Live Tool

👉 https://chmahmoud88-byte.github.io/WISE5/

---

## 💻 Code and Analysis Script

- `index.html` — the WISE5 web tool (all calculations run in the browser).
- `wise5_weight_sensitivity.py` — Python script for the weight-sensitivity and rank-stability analysis (fixed random seed). Install the requirements with `pip install -r requirements.txt` and run `python wise5_weight_sensitivity.py`; it rebuilds the category scores of the seven methods from their raw inputs, checks them against Table S9, and rewrites `wise5_sensitivity_results.json` (Tables S7–S9).
- `gen.py` — regenerates Table S1 and Figure 4 (single-input responsiveness of the WISE5 score, using the tool's scoring rules). Run `python gen.py`.
- `requirements.txt` — Python dependencies (numpy, scipy, openpyxl, matplotlib).
- `LICENSE` — MIT licence.
- `screenshots/` — tool screenshots for the default case (Supplementary Figure S1).
- `wise5_sensitivity_results.json` — output of the script.

---

## 📦 DOI (Citable Version)

WISE5 is archived and assigned a DOI via Zenodo:

👉 https://doi.org/10.5281/zenodo.24559156

---

## 📖 Citation

If you use WISE5 in academic research, please cite:

```text
Mohamed MA, Alminderej FM, Binsaleh AY, Saleh SM, Nassar HF.

A multi-parameter operational and chemical greenness index (WISE5)
for liquid chromatographic methods.
```

(Final publication details will be added after acceptance.)

---

## 📚 Scientific Background

WISE5 was developed to support:

- Green Analytical Chemistry (GAC)
- Greener chromatographic method development
- Comparison of the operational and chemical greenness of methods
- Method optimization

---

## 👨‍🔬 Author

Mahmoud A. Mohamed

📧 ch.mahmoud88@gmail.com

📧 mmabdelfatah@hikma.com

---

## ✅ Project Status

- Online tool available
- Scoring framework implemented
- Circular visualization active
- PNG & PDF export available
- Journal manuscript under revision
