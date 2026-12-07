<img src="https://yousef-sham5.github.io/assets/img/logo.svg" width="72" height="72" alt="Yousef Shamsaldeen logo">

# Yousef Shamsaldeen

**Chemical engineering undergrad (3rd year) in Kuwait.** I work where process engineering meets messy data: distillation simulation in DWSIM and Python, industrial air quality analysis in R, data validation for a published photocatalysis study, and process safety training on the side.

`American University of the Middle East` · `Honors & Dean's List (4/4 semesters)` · `Open to summer 2027 internships`

---

## 🧪 Projects

### [THF-Water Solvent Recovery](https://github.com/Yousef-sham5/thf-solvent-recovery)
*Complete · Nov 2026*

THF and water form an azeotrope, so a single column can't produce pure THF. Pressure moves the azeotrope, so I mapped what one column can do at each pressure and then built the two-column fix.

- **Checked the thermo model first.** I tested three DWSIM models against a published azeotrope. Wilson came within 1%, and UNIQUAC predicted a liquid split that real THF-water doesn't have, so I ruled it out.
- **Ran 162 column simulations from Python** (9 pressures × 9 reflux ratios × 2 stage counts). Every run went into SQLite, failures included, with a THF balance check. The sweep matches my manual DWSIM runs to every displayed digit.
- **Used SQL to find the lowest-energy setup:** 2 bar, 25 stages, reflux 0.75 reaches the purity ceiling at 2831 kW. That's 6.1% below atmospheric pressure and 10.3% below 8 bar.
- **Built the pressure-swing flowsheet** (1.1 and 7.9 bar, open loop) with both products above 99.9 mol%.

**Stack:** `DWSIM` · `Python` · `SQLite`

### [Houston vs. DFW Industrial Air Quality](https://github.com/Yousef-sham5/houston-dfw-air-quality)
*Complete · Nov 2026*

How does the air next to Houston's Ship Channel refineries compare with the rest of the city and with DFW?

- **Screened 5.56M EPA records** (2021 to 2025) against NAAQS.
- **Compared the Ship Channel refinery corridor** with nearby Houston sites and DFW.
- **Ship Channel NO₂ runs higher and ozone lower all day.** Adding NO₂ back closes 52% of that ozone gap.

**Stack:** `R (dplyr, ggplot2)` · `R Markdown` · `Git`

### [Photocatalytic Dye Degradation Study](https://link.springer.com/article/10.1007/s11356-026-38209-6)
*Research Assistant · Published in Environmental Science and Pollution Research (2026)*

- **Validated the experimental data** for a study on green Ag/TiO₂ photocatalysts that break down Acid Orange 10 azo dye under white LED light.
- **The study combined** lab experiments, DFT calculations and ML-guided regression.

**Stack:** `Python (pandas, NumPy)` · `Excel`

---

## 🛠️ Skills and certifications

- **Programming:** R (dplyr, tidyr, ggplot2, R Markdown) · Python (pandas, NumPy) · SQL (SQLite) · C · MATLAB · Git
- **Process simulation:** DWSIM (distillation columns, choosing a property model, running simulations from Python)
- **Data analysis:** cleaning and validating large datasets (8.9M raw rows), regulatory threshold screening, regression, design of experiments (2² factorial)
- **Process safety:** `▓▓▓▓▓▓▓▓▓▓▓▓` **24 / 24** CCPS SAChE courses: fundamentals, toxicology, reactivity, fire, explosion hazards, source models
- **Certificates:** **Microsoft** Python Development Professional · **IBM** Data Analytics with Excel and R Professional · **Google** AI Professional · **MathWorks** MATLAB Onramp, Statistics Onramp
- **Motion design:** Adobe After Effects, animated product ads (side work)

---

## 📫 Contact

**LinkedIn:** [linkedin.com/in/yshamsaldeen](https://www.linkedin.com/in/yshamsaldeen/)\
**Email:** [yousefshams.yh@gmail.com](mailto:yousefshams.yh@gmail.com)
