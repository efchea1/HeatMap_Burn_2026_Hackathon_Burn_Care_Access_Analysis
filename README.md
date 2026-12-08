# Advancing Equitable Access to Burn Care
## HeatMap Hackathon 2026 · Team 13

**Primary Use Case:** Use Case #3 - Advancing Equitable Access to Burn Care

---

## Update

Team 13, **WINNER** of the 2026 HeatMap Hackathon. 19 teams. 90+ participants. 

Link to the announcement: https://www.linkedin.com/posts/bdatainc_the-heatmap-hackathon-results-are-in-last-activity-7442956813672837120-4P8H?utm_source=share&utm_medium=member_android&rcm=ACoAAB-ZgWgB1LLuBAiYwkxawFBlVxspCFfqlaI

---

## Team Members

| Name |
|---|
| Emmanuel Fle Chea (**Team lead**) |
| Josh Spitzer-Resnick |
| Shreya Pramanik |
| Feifei Li |
| Lance Killian McDonald |

---

## Sponsors

**Data & Clinical Sponsors**
- BData Inc.
- American Burn Association (ABA)

**Convening Sponsors**
- Carlson School of Management - Business Advancement Center for Health (BACH)
- HealthcareMN
- Institute for Research in Statistics and its Applications (IRSA)
- MinneAnalytics

**Award Sponsors**
- Idea Fund
- Eide Bailly

---

Where you live should not decide whether you get specialist burn care. Using the National Injury Resource Database (NIRD 2023: 635 hospitals), CDC social vulnerability data, USDA rural–urban codes and Census population centroids, Team 13 mapped where U.S. burn care is out of reach, who is farthest from it, and which fixes would reach the most patients. **Team 13 won the 2026 HeatMap Hackathon (19 teams, 90+ participants).**

---

## The problem

About 600,000 Americans a year are treated for burn injuries (Ivanko et al. 2024), but specialist burn care is concentrated in a small number of centers:

- **120 adult burn centers** serve the country; **74 (62%) are ABA-verified**.
- **7 states have no adult burn center**: AK, DE, MS, MT, ND, NH, SD. (Wyoming is not in the NIRD working file and is excluded.)
- **462 of 565 adult Level I and II trauma centers (82%)** have no burn unit, so they must transfer, treat locally or consult remotely.
- In Illinois, **45% of inpatients who met ABA referral criteria were treated at hospitals without a burn unit**, and those hospitals had more than twice the infection rate of verified burn units (12.5% vs 5.5%; Huang et al. 2021).

## What I built

A single Python notebook (`Final_Code/Team13_HeatMap_Burn_2026_Hackathon.ipynb`, 17 figures and an Excel workbook) that:

1. **Measures access by state**: burn centers and burn beds per resident, ABA verification rate, the pediatric gap, and a composite vulnerability index (access 35%, quality 25%, capacity 25%, population 15%) with a weight sensitivity analysis.
2. **Measures distance where people live**: geocodes all 136 burn centers (Census batch geocoder, 18 checked by hand) and computes the Haversine distance from each of 3,221 population-weighted county centroids to the nearest center and the nearest ABA-verified center.
3. **Asks who is farthest**: links county distances to CDC SVI 2022 (poverty, minority status, no vehicle, overall SVI) and USDA RUCC 2023 rural–urban codes.
4. **Finds tele-burn hubs**: scores trauma hospitals without burn units by trauma level and size (351 high-priority sites; most in CA, IL and MI).
5. **Models impact**: estimates patients treated outside burn centers and avoidable infections, and what three deployment scenarios would change.

| Folder | Contents |
|---|---|
| `Final_Code/` | The analysis notebook |
| `Final_Results_Outputs/` | 17 figures, `NIRD_Analysis_Summary.xlsx`, `KEY_FINDINGS_SUMMARY` |
| `Data/` | Public inputs (SVI 2022, RUCC 2023, Census centroids); NIRD goes here but is not included |
| `Project_Writeup/`, `One_Page_Solution/`, `Final_PowerPoint_PresentationSlides/` | What was submitted to the judges |
| `Judges_Grading_Feedback/` | Judges' feedback |
| `Hackathon_Docs_Publications/` | Data use summary, data mapping and the cited papers |
| `Team_Brainstorming/` | Working drafts, interactive HTML figures and team members' exploratory notebooks |

## Screenshots

**Distance to the nearest burn center**, population-weighted by state. Residents of Alaska average 1,427 miles to any burn center; North Dakota 336, Montana 260, South Dakota 220. Hawaii has a burn center 47 miles away on average, but the nearest ABA-verified one is 2,385 miles away.

![Population-weighted distance to the nearest burn center and the nearest ABA-verified center, by state](Final_Results_Outputs/fig7_5_distance_analysis.png)

**Who is farthest from care?** County groups compared by population-weighted distance. High-poverty counties are **2.1× farther** from any burn center than low-poverty counties (79 vs 37 miles). High-minority, no-vehicle and high-SVI counties are mostly urban and are actually **closer** (ratios below 1), so for them the barrier is not distance but cost, transport and referral.

![Distance to burn care for disadvantaged vs. advantaged county groups](Final_Results_Outputs/fig16_demographic_disparity.png)

**Burn centers per million residents**, with ABA-verified counts. The seven states at the bottom have none.

![Burn center density by state](Final_Results_Outputs/fig1_burn_density_by_state.png)

## What broke + the fix

A review of the notebook against its own saved output and the cited papers (December 2026) found these problems. The code is fixed; see the note on outputs below.

- **The under-referral rate came from the wrong number.** The model used Huang et al.'s "66%", which is the share of patients *at non-burn hospitals* who met referral criteria. The share of criteria-meeting patients treated *outside* a burn unit, which is what the model needs, is 4,619 / 10,359 = **44.6%** (Huang Table 2).
- **The incidence rate inflated 600,000 burns to about 673,000.** It was computed as 600,000 / 297M people, but the state populations in the model add up to 334M. It is now calculated from the same population the model uses.
- **The combined scenario was bigger than its parts.** "All three combined" re-applied one 65% rate to all 14 states, giving 14,514 patients while the three scenarios added up to 14,225. It is now the sum of the three.
- **The referral gap mixed two definitions.** "498/565 (88.1%)" divided all trauma hospitals without a burn unit (any level, adult or pediatric) by adult Level I and II centers only. With one definition it is **462/565 (81.8%)**.
- **Two headline claims ran opposite to the data.** The rural–urban figure said rural states have "0.7× fewer" burn centers per capita, but the code's own output shows rural states have *more* per capita (0.44 vs 0.33 per million). Their problem is distance, not headcount. The demographic cell said disadvantaged communities "travel 0.8× further", which means they are closer. Both now report the direction the data show, and the narrative figure no longer hard-codes "1.1× fewer".
- **The sensitivity analysis was labelled robust when its own check failed.** The code tested whether all top-10 states stay in the top 15 under every weighting; the answer was *False* (a state moved 15 places), but the title always said "methodologically robust". The title now follows the result.
- **Stale and hard-coded numbers.** The Excel README tab still reported a $1.6B cost from an older model and a $3,500/day cost that the model no longer uses, and the final cell asserted the answer must equal 67,213 "to match submitted documents". These now come from the code, and the assertion is gone.
- **Paths only worked in one folder.** The notebook now reads from `Data/` and writes to `Final_Results_Outputs/`.

**Corrected impact estimate** (same model, corrected inputs; it depends only on state populations and the seven zero-center states, so it is exact):

| | Before | After |
|---|---|---|
| Patients/yr treated outside a burn center | 67,213 | **41,125** |
| Avoidable infections/yr | 4,681 | **2,852** |
| Avoidable infection costs/yr | $112M | **$69M** |

| Scenario | Patients/yr | Infections avoided | Savings/yr |
|---|---|---|---|
| S1: Tele-burn hubs (IL, CA, TX) | 6,383 | 446 | $10.7M |
| S2: ABA verification (SC, AL, AR, KY) | 861 | 60 | $1.4M |
| S3: New centers in the 7 zero-center states | 1,943 | 136 | $3.3M |
| **All three** | **9,187** | **642** | **$15.4M** |

These remain modeled estimates, not NIRD findings. The 15% needing specialist care, the 90% under-referral in zero-center states, the reach rates and the $24,000 per infection are team assumptions. The 7-point infection gap is unadjusted (Huang's adjusted odds ratio is 0.5).

**Limitations that remain:** the vulnerability index is min-max scaled, so 34 of 50 states land in the "Critical" tier and the tiers are relative, not absolute. The seven zero-center states score the maximum on both access and quality, so they are counted twice. State SVI values are unweighted means of counties.

**Note on outputs.** NIRD data are under a data use agreement and the corrected notebook has not been rerun on them. Saved cell outputs were cleared so they cannot be mistaken for current results. The figures above do not depend on the fixes. These committed outputs come from the old code and should not be cited: `fig3_referral_gap.png` (88.1%), `fig12_rural_urban_disparity.png` (title), `fig13_patient_impact.png`, `fig14_narrative_arc.png`, `fig15_sensitivity_analysis.png` (title), `fig17_deployment_impact.png`, `KEY_FINDINGS_SUMMARY.txt/.md` and `NIRD_Analysis_Summary.xlsx` (impact and referral numbers).

---

<details>
<summary><h2>Data Sources</h2></summary>

| Dataset | Source | Year | Usage |
|---------|--------|------|-------|
| NIRD Database | BData / American Burn Association | 2023 | Hospital-level burn center, trauma, bed data |
| CDC/ATSDR Social Vulnerability Index | CDC | 2022 | County-level SES, mobility, demographic vulnerability |
| Rural-Urban Continuum Codes | USDA ERS | 2023 | County rural/urban classification |
| County Population Centroids | US Census Bureau | 2020 | Population-weighted distance computation |
| Census Geocoder API | *(live)* | 2020 | Batch geocoding of burn centers |

> **Note:** The NIRD database (`NIRD 20230130 Database_Hackathon.xlsx`) was 
provided by hackathon organizers and is not redistributed here. All other 
datasets used are in the `Data` folder.

</details>

---

<details>
<summary><h2>Getting Started</h2></summary>

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn openpyxl requests
```

### Libraries Used
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.patches as mpatches
import seaborn as sns
import warnings, os
import openpyxl, statistics
from collections import defaultdict
import requests
import math
```

### Clone the Repository
```bash
git clone https://github.com/efchea1/HeatMap_Burn_2026_Hackathon_Burn_Care_Access_Analysis.git
cd HeatMap_Burn_2026_Hackathon_Burn_Care_Access_Analysis
```

### Data Access Notice
The primary dataset (NIRD 2023, provided by BData / American Burn Association)
is governed by a Data Use Agreement and **cannot be redistributed publicly**.

To run this notebook, you must have been granted access to the following files
and place them in the `Data/` folder:

| File | Description |
|---|---|
| `NIRD 20230130 Database_Hackathon.xlsx` | National Injury Resource Database (2023) |

All other datasets listed in **Data Sources** are publicly available and 
are already in the `Data/` folder.

If you are a hackathon judge or authorized reviewer and need data access,
please contact the team or BData directly.

All pre-computed **outputs** (figures, Excel workbook, summary files) are
included in the `Final_Results_Outputs/` folder and can be reviewed without re-running
the notebook.

### Running the Analysis
Put the NIRD file in `Data/` next to the public files, then open the notebook from `Final_Code/`:
```bash
cd Final_Code
jupyter notebook Team13_HeatMap_Burn_2026_Hackathon.ipynb
```
Run all cells top to bottom. Outputs save to `Final_Results_Outputs/`.

</details>

---

<details>
<summary><h2>Methods Overview</h2></summary>

### Variables Used
Burn center location · ABA verification status · ABA verification rate 
(% by state) · Hospital trauma level · Hospital bed size · Burn bed count · 
Haversine distance to nearest burn center · Haversine distance to nearest 
ABA-verified center · Burn centers per million residents · Burn beds per 
100k residents · State population · Burn incidence rate (per 100k) · 
EP_POV150 (poverty) · EP_NOVEH (no vehicle) · EP_MINRTY (minority status) · 
EP_DISABL (disability) · EP_LIMENG (limited English) · RUCC rural-urban 
classification · County population centroids

### Geocoding Pipeline
- 136 burn center locations geocoded via **Census Geocoder Batch API** 
  (118 auto-geocoded; 18 manually verified)
- **Haversine great-circle distance** computed from 3,221 county 
  population-weighted centroids to every burn center
- Two metrics: distance to *any* burn center and distance to 
  *ABA-verified* center only

### Composite Vulnerability Index (CVI)
Min-max normalized, inverted where applicable:

| Dimension | Weight | Variable |
|-----------|--------|----------|
| Access | 35% | Burn centers per million residents (inverted) |
| Quality | 25% | % ABA-verified centers (inverted) |
| Capacity | 25% | Burn beds per 100k residents (inverted) |
| Population burden | 15% | State population (direct) |

**Thresholds:** Critical > 0.65 · High > 0.50 · Moderate > 0.35 · Low ≤ 0.35  
**Validation:** Sensitivity analysis across 5 weight schemes; 
max rank shift = 15 (robust)

### Telemedicine Opportunity Score
Trauma hospitals without burn capability scored by:
- Base: +3.0 (qualifying criterion)
- Level I designation: +2.0
- Level II designation: +1.5
- Bed size ≥ 25th percentile: +0.5; ≥ 75th percentile: +0.5

### Impact Model (Floor Estimate)
```
Under-referred patients = 600,000 × 15% × 44.6%   (90% in the 7 zero-center states)
Avoidable infections    = under-referred × 7% excess rate
Avoidable cost          = infections × $24,000/infection
```
**Sources:** Under-referral rate 44.6% = Illinois inpatients meeting ABA criteria who were 
treated outside a burn unit (4,619 of 10,359; Huang et al. 2021, Table 2). Other studies 
(Carter 2010, Davis 2012, Zonies 2010, Bazzi 2022) report 48–67%, but several of those 
figures, like Huang's own 66%, measure the share of patients at non-burn hospitals who met 
the criteria, which is a different quantity. No national U.S. under-referral estimate exists.

</details>

---

<details>
<summary><h2>References</h2></summary>

1. Ivanko et al. (2024). Burden of Burns: Comparative analysis of databases. 
   *J Burn Care Res.* DOI: 10.1093/jbcr/irae053
2. Lovick et al. (2024). National Injury Resource Database. *Burns.* 
   DOI: 10.1016/j.burns.2023.10.020
3. Huang Z, et al. Burn center referral practice evaluation and treatment 
   outcomes comparison among verified, nonverified burn centers, and nonburn 
   centers: a statewide perspective. *J Burn Care Res.* 2021;42(3):439–447. 
   DOI: 10.1093/jbcr/iraa167
4. Carmichael et al. (2019). Regional disparities in access to verified burn 
   center care. *J Trauma Acute Care Surg.* 87:111–6.
5. Zonies et al. (2010). Verified vs. non-verified centers national analysis. 
   *J Am Coll Surg.* 210:299–305.
6. CDC/ATSDR Social Vulnerability Index 2022. 
   https://www.atsdr.cdc.gov/placeandhealth/svi/
7. USDA ERS Rural-Urban Continuum Codes 2023. 
   https://www.ers.usda.gov/data-products/rural-urban-continuum-codes/
8. US Census Bureau County Population Centroids 2020. 
   https://www.census.gov/geographies/reference-files/time-series/geo/centers-population.html
9. Carter JE, Neff LP, Holmes JH. Adherence to burn center referral criteria: 
   are patients appropriately being referred? *J Burn Care Res.* 
   2010;31(1):26–30.
10. Davis JS, Dearwater S, Rosales O, et al. Tracking non-burn center care: 
    what you don't know may surprise you. *J Burn Care Res.* 
    2012;33(6):e263–7.
11. Bazzi A, Ghazanfari MJ, Norouzi M, et al. Adherence to referral criteria 
    for burn patients; a systematic review. *Arch Acad Emerg Med.* 
    2022;10(1):e43.
12. Saffle JR, Edelman L, Theurer L, Morris SE, Cochran A. Telemedicine 
    evaluation of acute burns is accurate and cost-effective. *J Trauma.* 
    2009;67(2):358–365. doi: 10.1097/TA.0b013e3181ae9b02.
13. Garber RN, Garcia E, Goodwin CW, Deeter LA. Pictures do influence the 
    decision to transfer: outcomes of a telemedicine program serving an 
    eight-state rural population. *J Burn Care Res.* 2020;41(3):690–694. 
    doi: 10.1093/jbcr/iraa017.
14. Park C, Cho Y, Harvey J, Arnoldo B, Levi B. Telehealth and burn care: 
    from faxes to augmented reality. *Bioengineering (Basel).* 
    2022;9(5):211. doi: 10.3390/bioengineering9050211.

</details>

---

<details>
<summary><h2>License & Data Use</h2></summary>

The analysis code in this repository is released for educational and 
research purposes.  
The underlying NIRD dataset is proprietary to BData, Inc. and subject to 
a Data Use Agreement. Please contact BData for data access inquiries.

</details>

---

*Team 13 · HeatMap Hackathon 2026 · Primary Use Case #3: 
Advancing Equitable Access to Burn Care*

*Where you live should not determine whether you survive a burn injury. 
But today, it does.*
