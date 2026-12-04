# Enterprise IT Risk: An Analysis of the City of Chicago Smart-Lighting Grid

**Course:** CIS 260 - Enterprise IT Risk Project  
**Author:** Asha McClarence  
**Submission Date:** December 4, 2026  
**Notebook File:** `McClarence_Asha_CIS260_Project.ipynb`  

---

## Project Context & Overview

This project evaluates enterprise information technology (IT) risk across the City of Chicago’s Smart-Lighting Grid using the **ISACA IT Risk Framework**. Modernizing streetlights with networked LED luminaires delivers substantial value (50%+ electrical consumption savings and automated digital 311 maintenance intake), while also introducing impediments (centralized wireless mesh gateway single points of failure and prolonged maintenance backlogs).

Operating within a reproducible Python 3.10 cloud pipeline in Google Colab, this repository evaluates **2,864,673 total civic records** joined with U.S. Census socioeconomic data across all 50 Chicago wards to measure operational bottlenecks, public safety hazards, and quantifiable risk reduction:

* **311 Lighting Maintenance Baseline:** `515,683` completed work orders (`296,673` street circuit all-out tickets; `219,010` alley light outage tickets).
  * **Street Circuit MTTR:** `4.16 days` (`99.9 hours`).
  * **Alley Fixture MTTR:** `49.43 days` (`1,186.4 hours`) - an **11.9x (`11.88x`)** operational backlog delay.
  * **Duplicate Noise Rate:** `0.0%` (reflecting upstream 311 intake ticket consolidation).
* **50-Ward Socioeconomic Equity Analysis:** Pearson correlation of **`r = 0.51`** between ward poverty rate (households earning under $25,000) and mean circuit outage MTTR (`4.06 days` 50-ward mean; Ward 28 at `4.66 days`; Ward 42 downtown underground vault outlier at `5.64 days`).
* **Public Safety Telemetry (2020–2026):**
  * **CPD Crime Incidents:** `1,628,348` total crime records (`498,481` violent index offenses), with **`158,723` (`31.8%`)** occurring along outdoor lighting corridors (streets, sidewalks, alleys, parkways, highways).
  * **CPD Traffic Collisions:** `720,642` evaluated crashes, with **`31,371` (`4.35%`)** occurring in complete unlit darkness (`'DARKNESS'`), resulting in **`6,753`** documented physical injuries.
* **Quantitative ISACA Risk Modeling (500-Pole Gateway Cluster):**
  * **Asset Value (AV):** `$175,000` (`500` poles × `$350` installed luminaire replacement cost).
  * **Single Loss Expectancy (SLE):** `$78,750.00` (`45%` Exposure Factor).
  * **Inherent Annual Loss Expectancy (ALE):** `$1,102,500.00/year` (`ARO = 14` major cascading blackouts/year).
  * **Residual Annual Loss Expectancy (ALE):** `$157,500.00/year` (`ARO = 2` events/year with 15-minute automated gateway telemetry).
  * **Net Risk Reduction:** **`85.7%`** (`$945,000.00/year` avoided municipal loss exposure for an estimated `$55,000` control investment).

---

## Repository Structure

```text
McClarence_A_CIS260_IT_Risk_Project/
├── McClarence_Asha_CIS260_Project.ipynb        # Main reproducible Google Colab analytics notebook
├── Project_Datasets/                           # Input datasets and 300-DPI generated risk charts
│   ├── 311_Service_Requests_-_Street_Lights_-_All_Out_-_Historical_20260918.csv
│   ├── 311_Service_Requests_-_Alley_Lights_Out_-_Historical_20260918.csv
│   ├── ACS_5_Year_Data_by_Ward_20260918.csv
│   ├── Traffic_Crashes_-_Crashes_20260918.csv
│   ├── crimes_2020_2026.csv                    # Auto-fetched via Socrata API (dataset ID: ijzp-q8t2)
│   ├── all_50_wards_poverty_vs_mttr.png        # 50-ward socioeconomic equity bar chart (300 DPI)
│   ├── isaca_5x5_risk_map.png                  # ISACA 5x5 qualitative risk heat map (300 DPI)
│   ├── quantitative_ale_reduction.png          # Inherent vs. Residual ALE bar chart (300 DPI)
│   └── mttr_operational_disparity.png          # Street vs. Alley MTTR comparison chart (300 DPI)
└── README.md
```

## Project Quickstart
Open in Google Colab: Click the notebook file McClarence_Asha_CIS260_Project.ipynb in this repository and select Open in Colab (or download and upload it to Google Colab).

Prepare Data Directory: Create a folder named Project_Datasets in your Colab session root directory (the notebook also runs os.makedirs("Project_Datasets", exist_ok=True) automatically).

Upload Local CSV Files: Upload the four static CSV exports from the City of Chicago Open Data Portal into Project_Datasets/:

311_Service_Requests_-_Street_Lights_-_All_Out_-_Historical_20260918.csv

311_Service_Requests_-_Alley_Lights_Out_-_Historical_20260918.csv

ACS_5_Year_Data_by_Ward_20260918.csv

Traffic_Crashes_-_Crashes_20260918.csv

Execute Pipeline: Click Runtime - Run all (Ctrl + F9). The notebook will automatically install sodapy, query the live CPD Crime API (ijzp-q8t2) for 1,628,348 records (2020–2026), clean timestamps, calculate MTTR/equity/safety/ALE metrics, and export all 300-DPI charts into Project_Datasets/.


## Workspace Setup (Local Python Environment)

```bash
# To run the pipeline locally instead of Google Colab:

# 1. Clone the repository (amcclarence/McClarence_A_CIS260_IT_Risk_Project) and enter the directory
cd McClarence_A_CIS260_IT_Risk_Project

# 2. Create and activate a Python 3.10+ virtual environment
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate

# 3. Install required dependencies
pip install pandas numpy matplotlib sodapy jupyter

# 4. Launch Jupyter Notebook
jupyter notebook McClarence_Asha_CIS260_Project.ipynb
```

## References & Data Sources
City of Chicago Data Portal (2026): 311 Service Requests - Street Lights - All Out - Historical, 311 Service Requests - Alley Lights Out - Historical, Traffic Crashes - Crashes, and Crimes - 2020 to 2026 (ijzp-q8t2).

U.S. Census Bureau (2024): 2019–2023 American Community Survey (ACS) 5-Year Estimates by Chicago Ward.

ISACA (2009, 2020): The Risk IT Framework and Risk IT Practitioner Guide (2nd ed.).
