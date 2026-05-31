# Houston Flood Risk & Property Value Impact Analyzer

![License](https://img.shields.io/badge/license-MIT-green)

---

## Overview

This project analyzes the affect flood zones have on property value across Harris County 
zip codes using HCAD appraisal and FEMA data from 2025.

---

## Problem Statement

How do FEMA flood zones affect residential property values across Harris County zip codes?

---

## Data Sources

- HCAD (2025)
- FEMA NFHL Harris County 

---

## Tools & Technologies
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![PostGIS](https://img.shields.io/badge/PostGIS-008BB9?style=for-the-badge&logo=postgis&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Geopandas](https://img.shields.io/badge/GeoPandas-139C5A?style=for-the-badge&logo=geopandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![Folium](https://img.shields.io/badge/Folium-77B829?style=for-the-badge&logo=folium&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

---

## Methodology

1. **Data Collection** — Downloaded HCAD residential property records for 2025 
   (1.1M properties) and FEMA NFHL flood zone shapefiles for Harris County. 
   Filtered to single-family residential properties (state_class = A1).

2. **Database Setup** — Loaded property values, HCAD parcel polygons, and FEMA 
   flood zone polygons into a PostgreSQL database with the PostGIS extension enabled.

3. **Spatial Join** — Used ST_Intersects() in PostGIS to tag each parcel as inside 
   or outside a flood zone. Used DISTINCT ON to resolve parcels intersecting 
   multiple zones, prioritizing higher risk zones (AE, VE) over lower risk (X).

4. **Flood Discount Calculation** — Compared average appraised values for flood vs 
   non-flood properties within each zip code. Calculated percentage difference to 
   quantify the flood discount per zip.

5. **High Risk Parcel Analysis** — Identified properties above their zip code median 
   value sitting in AE or VE zones using PERCENTILE_CONT() window aggregation.

6. **Visualization** — Built an interactive Folium choropleth map showing flood 
   discount by zip code and a Plotly bar chart comparing values across FEMA zone types.

---

## Key Findings

### Key patterns
The steepest flood discounts are concentrated in lower-income southeast 
and southwest Houston — 77023, 77053, 77036, and 77026 all show flood 
zone properties valued 30–70% below non-flood properties in the same zip. 
These are communities where flood risk is actively suppressing wealth.

### Counterintuitive finding
Wealthy zip codes like 77450, 77401, 77096, and 77094 show flood zone 
properties valued higher than non-flood properties. This likely reflects 
bayou-adjacent luxury homes where waterfront access commands a premium 
despite flood risk.

### High risk exposure
30,460 residential properties in Harris County sit in AE or VE flood 
zones while valued above their zip code median — representing the highest 
concentration of financially exposed assets in the county.

---

## How to Run

1. Clone the repository 


```
   git clone https://github.com/Mojo-TR/Flood_Risk_Analysis
   cd Flood_Risk_Analysis
```


2. Create and activate a virtual environment

```python
   python3 -m venv .venv
   source .venv/bin/activate  # Mac/Linux
   .venv\Scripts\activate     # Windows
```
3. Install dependencies

```
   pip install -r requirements.txt
```

4. Download the raw data files (not included in repo due to file size)
   - HCAD property data (2025): [hcad.org/hcad-online-services/pdata](https://hcad.org/hcad-online-services/pdata/)
   - FEMA NFHL Harris County shapefiles: [msc.fema.gov](https://msc.fema.gov)
   - HCAD Parcel shapefiles (2025): [hcad.org/hcad-online-services/pdata](https://hcad.org/hcad-online-services/pdata/)
   - Place all files in the `/data` folder

5. Launch Jupyter and run the notebook

Open `main.ipynb` and run all cells in order.

---

## Project Structure

```
├── data/
│   ├── flood_discount_by_zip.csv
│   ├── flood_value_comparison.csv
│   └── high_risk_high_value.csv
├── output/
│   ├── avg_value_by_flood_zone.png
│   └── flood_discount_map.html
├── main.ipynb
├── requirements.txt
└── README.md
```