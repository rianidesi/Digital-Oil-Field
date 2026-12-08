# 🛢️ Digital Oil Field

**Python-powered automation for production engineering — from automatic well model generation to real-time surveillance monitoring.**

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![PIPESIM](https://img.shields.io/badge/PIPESIM-Python%20Toolkit-orange)
![Status](https://img.shields.io/badge/status-active%20development-brightgreen)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

---

## 📌 Overview

**Digital Oil Field** is a collection of Python tools and workflows that turn repetitive production engineering tasks into automated, reproducible and data-driven processes.

The repository brings together three pillars of a modern digital oil field:

1. **Well Modeling Automation**: generate, calibrate and run well models in bulk instead of one by one.
2. **Surveillance & Monitoring**: automated diagnostic plots and KPIs that flag underperforming wells early.
3. **Digital Twin & Dashboards**: connect models, field data and visualization into one decision-support loop.

The goal is simple: **spend less time on manual work and more time on engineering decisions.**

---

## 👤 About Me

I'm a **Production Simulation Engineer (Petroleum Engineer)** focused on **artificial lift optimization**, especially **ESP pump efficiency**.

My daily work includes:

- Building and calibrating well models in **PIPESIM**
- Automating batch simulations with **Python**
- Developing **digital twin** workflows and production **dashboards**
- Identifying production potential and optimization opportunities across fields

This portfolio shows how I apply programming to real production engineering problems.

---

## 🧩 Modules

### 1. ⚙️ Automatic Well Model Generation
Build well models straight from well data instead of setting each one up by hand.

- Auto-generate PIPESIM well models from tabular data (completion, deviation survey, tubing, ESP data)
- Batch model creation for hundreds of wells
- Automated well test matching and calibration (PI, water cut, GOR, pump wear factor)
- Batch simulation runner: nodal analysis, sensitivity and what-if scenarios
- QC reports for model matching (measured vs simulated rate & pressure)

### 2. 📈 Surveillance & Monitoring Automation
Diagnostic plots and alerts produced automatically from production and injection data.

| Tool | Purpose |
|------|---------|
| **Hall Plot** | Injector performance diagnostics: plugging, fracturing, channeling |
| **Modified Hall / Derivative** | Early detection of changes in injectivity |
| **VRR Monitoring** | Voidage replacement ratio per pattern / area |
| **ESP Performance Monitoring** | Operating point vs pump curve, efficiency, up/downthrust detection |
| **Decline Curve Analysis** | Arps decline fitting and production forecast |
| **Well Test Trend Analysis** | Rate, water cut and fluid level trends with anomaly flags |
| **Production Potential Screening** | Low potential / oil gain opportunity identification |

### 3. 🖥️ Digital Twin & Dashboards
- Link calibrated well models with live or periodic field data
- Interactive dashboards (Power BI / Streamlit / Plotly)
- Automated reporting for management and field teams

---

## 🗂️ Repository Structure

```
digital-oil-field/
├── well_model_automation/     # Auto-generate & calibrate well models
├── batch_simulation/          # Batch runs, sensitivities, scenarios
├── surveillance/
│   ├── hall_plot/             # Injector diagnostics
│   ├── esp_monitoring/        # ESP performance & efficiency
│   ├── decline_curve/         # DCA & forecasting
│   └── vrr/                   # Voidage replacement ratio
├── dashboards/                # Visualization & reporting
├── utils/                     # Shared helpers (data I/O, unit conversion, QC)
├── data/sample/               # Synthetic / anonymized sample data
├── notebooks/                 # Example workflows & tutorials
└── README.md
```

---

## 🛠️ Tech Stack

- **Language:** Python 3.10+
- **Simulation:** PIPESIM & PIPESIM Python Toolkit
- **Data:** pandas, NumPy, SciPy, SQL Server
- **Visualization:** Matplotlib, Plotly, Streamlit, Power BI
- **Others:** Jupyter, openpyxl, scheduled task automation

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/<your-username>/digital-oil-field.git
cd digital-oil-field

# Create environment & install dependencies
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Each module has its own README with usage examples. The best place to start is the notebooks in `notebooks/`.

> ⚠️ Modules that use PIPESIM need a valid PIPESIM license and the Python Toolkit installed.

---

## 🔒 Data Disclaimer

All data in this repository is **synthetic or fully anonymized**. No confidential company data, field names or real well information is included. The code shows methods and workflows, not proprietary results.

---

## 🗺️ Roadmap

- [x] Batch well model generation
- [x] Hall plot automation
- [ ] ESP health index & failure early warning
- [ ] Machine learning for production forecasting
- [ ] Automated daily surveillance report (email / dashboard)
- [ ] Integrated digital twin demo with sample field

---

## 🤝 Contact

- **LinkedIn:** [your-linkedin](https://linkedin.com/in/your-profile)
- **Email:** your.email@example.com

If you find this useful, feel free to ⭐ the repo or open an issue for discussion!

---

<p align="center"><i>"Automate the routine, focus on the engineering."</i></p>
