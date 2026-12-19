# <img src="https://yousef-sham5.github.io/assets/img/logo.svg?v=5" width="40" height="40" align="top" alt="Logo"> Yousef Shamsaldeen

**Chemical engineering undergrad (3rd year) in Kuwait.** I work where process engineering meets messy data: process verification of a commercial tablet line in SQL and Minitab, distillation simulation in DWSIM and Python, industrial air quality analysis in R, and data validation for a published photocatalysis study.

`American University of the Middle East` · `Honors & Dean's List (4/4 semesters)` · `Open to summer 2027 internships`

---

## 🧪 Projects

### [Continued Process Verification of a Commercial Tablet Line](https://github.com/Yousef-sham5/tablet-line-cpv)
*Complete · Dec 2026*

After approval, the FDA expects a manufacturer to keep checking that the process stays in control. I applied that check (CPV) to 1,005 real production batches of a film-coated tablet in 4 strengths, with dissolution as the quality attribute.

- **Cleaned 4.72M rows of 10-second press data in SQL** and rebuilt 4 of the authors' per-batch features. Press speed and start-up waste match on all 1,005 batches. Time at speed 0 matches on 950, and all 55 misses are weekend batches.
- **Reproduced the paper's capability results:** pooled Ppk of 1.05 for average dissolution and 1.53 for minimum dissolution (paper: 1.52).
- **Split by strength, the pooled number hides a risk.** 20 mg and 40 mg sit at Ppk 1.10 and 1.02, below the common 1.33 target.
- **I-MR charts flag 14 out-of-control results** even though no batch failed spec, and 13 of them happen mid-campaign.

**Stack:** `SQL (SQLite)` · `Minitab` · `Excel`

### [THF-Water Solvent Recovery](https://github.com/Yousef-sham5/thf-solvent-recovery)
*Complete · Nov 2026*

THF and water form an azeotrope, so a single column can't produce pure THF. Pressure moves the azeotrope, so I mapped what one column can do at each pressure and then built the two-column fix.

- **Checked the thermo model first.** I tested four DWSIM models against a published azeotrope. Wilson came within 1%. UNIQUAC predicted a liquid split that real THF-water doesn't have, and Peng-Robinson has no THF-water parameters in DWSIM, so I ruled both out.
- **Ran 162 column simulations from Python** (9 pressures × 9 reflux ratios × 2 stage counts). Every run went into SQLite, failures included, with a THF balance check. The sweep matches my manual DWSIM runs to every displayed digit.
- **Used SQL to find the lowest-energy setup:** 2 bar, 25 stages, reflux 0.75 reaches the purity ceiling at 2831 kW. That's 6.1% below atmospheric pressure and 10.3% below 8 bar.

**Stack:** `DWSIM` · `Python` · `SQLite`

### [Houston vs. DFW Industrial Air Quality](https://github.com/Yousef-sham5/houston-dfw-air-quality)
*Complete · Nov 2026*

How does the air next to Houston's Ship Channel refineries compare with the rest of the city and with DFW?

- **Cleaned 8.9M EPA records** (2021 to 2025) to 5.56M in R, and reproduced EPA's official ozone design values at 61 of 66 site-windows.
- **Compared the Ship Channel refinery corridor** with nearby Houston sites and DFW.
- **Ship Channel NO₂ runs higher and ozone lower all day.** Adding NO₂ back closes 52% of that ozone gap.

**Stack:** `R (dplyr, tidyr, ggplot2, patchwork)`

---

## 🔬 Research Experience

### [Photocatalytic Dye Degradation Study](https://link.springer.com/article/10.1007/s11356-026-38209-6)
*Undergraduate Researcher · Published in Environmental Science and Pollution Research (2026)*

- **Reproduced the study's Ridge regression model** on all 135 lab trials in Python and Excel (R² = 0.866, inside the paper's range), then used residual plots to find where it breaks: up to 45% predicted removal at pH 5.5 where the lab measured 1%.
- **The study** used green Ag/TiO₂ photocatalysts to break down Acid Orange 10 azo dye under white LED light, combining lab experiments, DFT calculations and ML-guided regression.

**Stack:** `Python (pandas, NumPy)` · `Excel`

---

## 🏆 Competitions

### [Tyre-to-Tile](https://shamsion.com/projects/tyre-to-tile/)
***1st place** · Spot the Green Competition*

- **Kuwait has dumped about 42 million used tyres in its desert.** The piles have caught fire more than once, there's no public plan to clear them, and at today's clearing rate they won't be gone until around 2100.
- **The idea turns that rubber into gym floor tiles.** Each tile is shredded tyre rubber over a piezo disc layer, so every step makes a little electricity that lights the tile and counts the step.
- **Built a working prototype:** a piezo disc wired to an ESP32 and an LED, inside a 3D-printed tray and lid under a rubber mat. Step on it and the LED flashes and the step gets logged.
- **Built the booth website**, where visitors see the pile's timeline and scale and play a game to clear it in 20 seconds.

**Stack:** `ESP32` · `Piezo sensor` · `3D printing`

### [Hydrogen Fuel Cell Chem-E-Car](https://github.com/Yousef-sham5/hydrogen-cheme-car)
*Team Captain · **3rd place of 17 teams** · 2026 AUM Chem-E-Car Competition, hosted by the AUM Green Energy Club*

- **The car stops when its hydrogen runs out.** A Horizon H-12 PEM fuel cell drives four motors, and water from a tank pushes the loaded H₂ into the cell, so the water level left in the bottle sets the distance.
- **Built a MATLAB calibration from 6 test runs** that turns a target distance into a hydrogen load: 0.180 m per mL of H₂ (R² = 0.987), so a 12 m target needs 56.0 mL.

**Stack:** `MATLAB (polyfit, interp1)`

---

## 🛠️ Skills and certifications

- **Programming:** R (dplyr, tidyr, ggplot2) · Python (pandas, NumPy, scikit-learn) · SQL (SQLite) · C · MATLAB · PowerShell · ROOT · Git
- **Process simulation:** DWSIM (distillation columns, choosing a property model, running simulations from Python)
- **Data analysis:** cleaning and validating large datasets (8.9M raw rows), statistical process control (I-MR charts, Ppk capability) in Minitab, regression, regulatory threshold screening, design of experiments (2² factorial)
- **Process safety:** `▓▓▓▓▓▓▓▓▓▓▓▓` **24 / 24** CCPS SAChE courses: fundamentals, toxicology, reactivity, fire, explosion hazards, source models
- **Certificates:** **Microsoft** Python Development Professional · **IBM** Data Analytics with Excel and R Professional · **Google** AI Professional · **MathWorks** MATLAB Onramp, Statistics Onramp
- **Motion design:** Adobe After Effects, animated product ads (side work)

---

## 📫 Contact

**LinkedIn:** [linkedin.com/in/yshamsaldeen](https://www.linkedin.com/in/yshamsaldeen/)\
**Email:** [yousefshams.yh@gmail.com](mailto:yousefshams.yh@gmail.com)
