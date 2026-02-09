# Age-Based-Mobility-Gaps-in-Great-Britain-A-Transport-Equity-Analysis
Analysis of public transport accessibility gaps for children and elderly populations across 6,668 zones in England &amp; Wales using Census 2021 and mobility data
## Key Findings
- **1,532 zones (23%)** have zero hospital access, affecting 4.7M elderly
- **507 zones** severely underserved for schools, affecting 8.4M children
- No correlation between demographic need and service access (r ≈ 0)

## Data
- GB Public Transport Accessibility Indicators 2021 (Zenodo)
- Census 2021 TS007 Age Demographics
- 6,668 MSOA zones analyzed

## Files
- `demographic_accessibility_analysis.csv` - Full dataset
- `priority_child_mobility.csv` - Top 20 underserved zones (children)
- `priority_elderly_mobility.csv` - Top 20 underserved zones (elderly)
- `demographic_mobility_report.txt` - Policy brief

## Usage
```python
import pandas as pd
df = pd.read_csv('demographic_accessibility_analysis.csv')
```

## Installation
```bash
pip install pandas numpy matplotlib seaborn folium
