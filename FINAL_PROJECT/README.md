# Turbidity as a Leading Indicator of Multi-Contaminant Cascade Events in Fish Pond Water: A Threshold-Based Early Warning Analysis Using Python Pipelines

---

## 👤 Student Information

- **Name:** Zainier Emannuel E. Manombaga
- **Student ID:** TUPM-25-3683
- **Course/Section:** BSECE-1C
- **Professor:** Engr. Gilfred Allen Madrigal
- **School:** Technological University of the Philippines – Manila

---

## 🗂️ Project Title

**Turbidity as a Leading Indicator of Multi-Contaminant Cascade Events in Fish Pond Water: A Threshold-Based Early Warning Analysis Using Python Pipelines**

---

## 📁 Dataset Description

This dataset contains water quality parameters collected from fish pond monitoring stations, including:

- Temperature (`TEMP`)
- Dissolved Oxygen (`DO`)
- pH (`PH`)
- Ammonia (`AMMONIA(mg/l)`)
- Nitrate (`NITRATE(PPM)`)
- Turbidity (`TURBIDITY`)
- Manganese (`MANGANESE(mg/l)`)

The data is used to analyze how turbidity spikes serve as early indicators of multi-contaminant contamination events (cascade events) in aquaculture environments.

---

## ⚙️ Unique Filter Logic

To ensure a focused and meaningful analysis, the following filter and threshold logic was applied:

- **Primary Filter:** Turbidity ≥ **30 NTU** — flags records as high-turbidity / at-risk
- **Cascade Detection:** High-turbidity records with **≥ 2 co-occurring parameter violations**:
  - Dissolved Oxygen < **5.0 mg/L** (hypoxic threshold)
  - Ammonia > **1.0 mg/L** (toxic threshold)
  - pH < **6.5** or pH > **8.5** (out-of-range)
- **Dataset Split:**
  - Low-turbidity group → baseline / clean conditions
  - High-turbidity group → at-risk conditions
  - Cascade group → confirmed multi-contaminant events

Turbidity was selected as the primary leading indicator because it is a fast-responding sensor parameter that frequently rises before chemical contamination becomes measurable.

---

## 🎯 Purpose

This project investigates whether **turbidity can serve as an early warning signal** for multi-contaminant cascade events in fish pond water. By applying threshold-based filtering and statistical analysis through a modular Python pipeline, the study aims to:

- Detect cascade contamination events using turbidity as a trigger variable
- Quantify the correlation between turbidity and key water quality parameters (DO, Ammonia, pH, Nitrate)
- Provide a replicable, data-driven framework for real-time aquaculture water quality monitoring

---

## 🔧 Pipeline Overview

The analysis is implemented as a **5-module Python pipeline**:

| Module | Description |
|--------|-------------|
| `DataIngestion` | Loads CSV dataset; generates synthetic data if file is missing |
| `DataCleaning` | Normalizes column names, fixes data types, handles missing values, removes duplicates |
| `TurbidityAnalysis` | Applies turbidity filter, detects cascade events, runs statistics and correlation analysis |
| `Visualization` | Produces 4 static figures and 2 animated GIFs |
| `FishPondPipeline` | Orchestrates all modules end-to-end |

---

## 📊 Outputs

**Static Figures** (saved to `output_figures/`):
- `fig1_histogram.png` — Turbidity distribution: Clean vs. At-Risk
- `fig2_boxplot.png` — Parameter distributions by contamination status
- `fig3_scatter.png` — Turbidity vs. Dissolved Oxygen (cascade zone)
- `fig4_heatmap.png` — Pearson correlation heatmap

**Animated GIFs** (saved to `output_figures/`):
- `anim1_turbidity_timeseries.gif` — Turbidity signal over pond records
- `anim2_cascade_buildup.gif` — Cascade contamination build-up

---

---

## 🤖 AI Assistance

This project was developed with the assistance of AI tools to support coding, debugging, and documentation.

| Tool | Purpose |
|------|---------|
| Claude (Anthropic) | strictly in code implementation and error debugging only|

> **Note:** All research logic, filter thresholds, dataset selection, and analytical decisions were made by me. AI was used strictly as a development and writing assistant.

## 📌 Notes

- Original dataset columns: `station`, `Date`, `Time`, `NITRATE(PPM)`, `PH`, `AMMONIA(mg/l)`, `TEMP`, `DO`, `TURBIDITY`, `MANGANESE(mg/l)`, `label`
- Columns are automatically renamed during cleaning to standardized internal names
- Data processing and filtering are implemented using **Python** (`pandas`, `NumPy`, `SciPy`, `Matplotlib`, `Seaborn`)
- Run the notebook `turbidity_analysis.ipynb` in VS Code to reproduce all results

---

## 🚀 How to Run

```bash
# 1. Install dependencies
#   pip install pandas numpy matplotlib plotly scipy seaborn pillow

# 2. Place your dataset in the same folder as the notebook
#    (file: fish_pond_water.csv)

# 3. Open and run the notebook in VS Code
#    turbidity_analysis.ipynb
```
## 📋 Academic Integrity Declaration

I declare that this research was conducted by me. Artificial intelligence tools (Claude by Anthropic) were used to assist strictly in code implementation and error debugging only. The research design, dataset selection, analytical reasoning, and conclusions are my own work.