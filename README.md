# Liquid Assets  
## Tableau Portfolio Project — Grwoth Under Water Stress Dashboard



# Key Findings

### The biggest insight:
Many business cities are **not running out of rainfall**.

They are running out of:
- groundwater stability
- extraction capacity
- long-term sustainability

The analysis revealed that several cities showed:
- stable rainfall trends
- worsening groundwater depletion
- extremely high structural water stress

This suggests the crisis is driven more by:
- over-extraction
- infrastructure pressure
- structural imbalance

…rather than climate alone.

---

## Jaipur Emerged As The Strongest Outlier

Jaipur recorded:

- **13.07m groundwater loss since 2000**
- **~0.58m depletion per year**

In the slope analysis, Jaipur visually separates itself from every other business hub — appearing to “fall off a cliff.”

---

## The “False Safety” Cities

Chennai and Surat showed recovering groundwater levels on paper but still remained under:

- High
- Extremely High

structural water stress according to WRI baseline scores.

This revealed a dangerous illusion:
> temporary recovery does not equal long-term sustainability.

---

## The “Paradox Cities”

Ahmedabad, Bengaluru, Hyderabad, and Jaipur showed significant groundwater depletion despite relatively stable rainfall patterns.

This became the core thesis of the project:

> India’s water crisis is structural, not purely seasonal.

---

# Project Objective

India is projected to face severe water stress by 2030, yet organizations continue making long-term capital commitments in cities operating under extreme groundwater pressure.

This project reframes water stress from an environmental issue into:

# Business Risk Intelligence

The dashboard investigates whether groundwater depletion can worsen even when rainfall trends remain stable.

---

# Dashboard Preview

![Page 1](assets/dashboard1.png)

![Page 2](assets/dashboard2.png)

![Page 3](assets/dashboard3.png)

![Workflow](assets/workflow.png)

---

# Data Sources

### Open-Meteo Archive API
Used for:
- rainfall
- temperature
- humidity
- heat stress indicators

---

### CGWB (Central Ground Water Board)
Quality-controlled groundwater well measurements across India from 2000–2024.

Used for:
- groundwater depletion trends
- aquifer stress analysis
- city-level groundwater aggregation

---

### WRI Aqueduct 4.0
Used for:
- Baseline Water Stress (BWS)
- depletion indicators
- drought risk
- interannual variability
- sector-specific exposure scores

---

### World Bank API
Used for:
- GDP per capita
- population trends
- macroeconomic context

---

# Master Table Engineering Logic

The core challenge of the project was resolving the spatial granularity mismatch between datasets operating at:

- city level
- district level
- state level
- national level

To solve this, a Spatial Crosswalk pipeline was engineered in Python.

---

## Open-Meteo → Anchor Table

The master table backbone was created using:

> One row = One city × One year

This became the primary analytical spine.

---

## CGWB Groundwater Logic

### District Mapping
Cities were manually mapped to groundwater districts.

Example:
- Bengaluru → Bangalore Urban + Bangalore Rural

---

### Temporal Filtering
Only January pre-monsoon readings were used because monsoon months artificially inflate groundwater levels.

January readings represented the “true stress signal” of the aquifer.

---

### Wide-to-Long Transformation
Groundwater seasonal columns were transformed into long-format time series using melt logic before aggregation.

---

### Baseline Depletion
Groundwater depletion was calculated relative to the earliest available baseline year.

---

## WRI Structural Risk Logic

Since WRI operated at state/basin level:

- cities inherited state-level structural risk profiles
- mean aggregation captured realistic trends
- max aggregation preserved worst-case basin exposure

Placeholder values:
- -9999
- -999

were cleaned before integration.

---

## World Bank Integration

Macroeconomic indicators were joined using the year column only and repeated across cities to provide economic scale context.

---

# Feature Engineering

### stress_acceleration
Measured how rapidly groundwater depletion increased over time.


### city_sector_exposure
Combined:
- baseline water stress
- sector-specific exposure scores

to identify industrial vulnerability clusters.

---



# Technical Challenges Solved

## Spatial Granularity Mismatch
Unified:
- city-level climate data
- district-level groundwater data
- state-level structural risk indicators
- national economic indicators

into a single analytical backbone.

---

## Dirty Government Data
Cleaned placeholder values such as:
- -9999
- -999

before modeling and visualization.

---

## Missing Groundwater Coverage
Kolkata lacked sufficient January groundwater readings in the CGWB dataset.

It remained included for structural risk analysis but was excluded from groundwater trend calculations.

---

# Tools & Technologies

### Data Engineering
- Python
- Pandas
- NumPy

### Visualization
- Tableau

---

# Biggest Learning From This Project

This project became less about dashboards and more about analytical thinking.

The biggest shift was moving from:

> “showing data”

to

> “building decision-relevant intelligence.”

The project reinforced that strong analytics is not about creating more charts — it is about identifying hidden tension inside the data and translating it into a business story people can act on.

---

# Interactive Dashboard

[https://public.tableau.com/views/GrowthUnderWaterStressDashboard/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link]

---

# Author

## [Shapna]

- LinkedIn: [www.linkedin.com/in/shapna-selvi-0074b6351]
