# KétoPlants — Crop Matching & Yield Optimisation
### Data Analysis from an AgriTech Startup

> **Company:** KétoPlants — keto-diet-compatible crop production  
> **Achievement:** 🥇 1st Place, MIT Asia Startup Competition  
> **Role:** Co-Founder & Operations Lead (2018–2022)  
> **Author:** Timofey Podkopayev

---

## Overview

KétoPlants matched low-carbohydrate crops (leafy greens, herbs, keto-friendly vegetables)
to optimal growing conditions, then used operational data to maximise yield per m² and
minimise cost per kg.

This notebook covers three core analyses that informed production decisions:

| Analysis | Question | Method |
|---|---|---|
| **Crop–Condition Matching** | Which crops perform best under which conditions? | K-Means clustering, condition heatmaps |
| **Yield Optimisation** | What variables most strongly predict output? | Random Forest feature importance |
| **Pricing & Cost Analysis** | Which crops are worth prioritising? | Gross margin analysis, prioritisation matrix |

---

## Key Findings

**Crop–Condition Matching**
- Optimal growing conditions: soil pH 6–6.5, temperature 24–28°C
- Three distinct condition clusters identified — "Optimal", "Moderate", "Suboptimal"
- Herbs commanded highest price per kg; leafy greens offered better volume scalability

**Yield Optimisation**
- Fertiliser grade was the single strongest controllable predictor of yield
- Temperature fit and soil nitrogen were the next most important environmental factors
- Premium fertiliser delivered yield uplift that justified the higher input cost

**Pricing & Cost**
- Herbs (basil, rosemary): high margin, moderate volume — best for unit economics
- Leafy greens (kale, arugula): high volume, moderate margin — best for scale
- Clear crop deprioritisation candidates identifiable from the revenue vs margin matrix

---

## Repository Structure

```
ketoplants-crop-analysis/
│
├── ketoplants_analysis.ipynb   ← Full analysis (start here)
├── requirements.txt
├── README.md
│
└── figures/                    ← Auto-generated when you run the notebook
    ├── fig1_yield_by_crop.png
    ├── fig2_condition_heatmap.png
    ├── fig3_clusters.png
    ├── fig4_feature_importance.png
    ├── fig5_fertiliser.png
    ├── fig6_prioritisation_matrix.png
    └── fig7_fertiliser_economics.png
```

---

## Reconstruction Note

The original KétoPlants operational data (2018–2022) is proprietary and no longer accessible.
This notebook uses **synthetic data** built to replicate the structure, scale, and analytical
questions of the original work. Variable distributions, crop economics, and findings are
directionally consistent with the decisions that shaped the startup's production strategy.

This is a common and honest approach for portfolio reconstruction — the methodology
and analytical thinking are real, even when the original data cannot be shared.

---

## Quickstart

```bash
git clone https://github.com/timofeypod/ketoplants-crop-analysis.git
cd ketoplants-crop-analysis
pip install -r requirements.txt
jupyter notebook ketoplants_analysis.ipynb
# Kernel → Restart & Run All
```

---

## Requirements

```
pandas >= 1.5
numpy >= 1.23
matplotlib >= 3.6
seaborn >= 0.12
scikit-learn >= 1.1
jupyter >= 1.0
```

---

## Context

KétoPlants was a data-driven AgriTech startup focused on producing crops optimised for
ketogenic diets — high in nutrients, very low in net carbohydrates. Operating out of Phuket,
Thailand, the startup used operational data to make growing and sourcing decisions.

The company won **1st Place at the MIT Asia Startup Competition**, competing against teams
from across Southeast Asia.

---

*Timofey Podkopayev · timofeypod@gmail.com · [github.com/timofeypod](https://github.com/timofeypod)*
