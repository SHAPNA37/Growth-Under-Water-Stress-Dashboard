# GROWTH UNDER WATER STRESS DASHBOARD (2000–2023)

> "Everyone blames rainfall. The data disagrees."
Originally, this project started as:
> “Are Indian cities actually livable?”
But after researching AI data centres, groundwater depletion, Chennai floods, and disappearing mangroves in Mumbai, the question changed:
> Why are businesses still making long-term bets on cities running out of water?
This project reframes India's water crisis as:
> Business Risk Intelligence.


# Key Findings

### The rain stayed. The groundwater didn’t.
Ahmedabad, Bengaluru, Hyderabad, and Jaipur showed severe groundwater depletion despite relatively stable rainfall trends.
The deeper pattern in the data pointed less toward drought, and more toward sustained extraction pressure.

### Jaipur emerged as the strongest outlier in the entire analysis.
Its groundwater trajectory separated aggressively from the rest of the cities:
- ~13.07m total groundwater decline
- ~0.58m depletion per year
- the steepest long-term collapse pattern in the dataset
In the slope analysis, Jaipur did not look like gradual decline.
It looked like system failure already in motion.

### Chennai and Surat revealed a “False Safety” pattern.
Both cities showed temporary groundwater recovery while still carrying extremely high structural water stress scores.
The analysis suggested:
> recovery in measurements does not necessarily mean recovery in the system itself.

### Heat alone could not explain the collapse.
Cities operating under similar heat conditions showed completely different groundwater outcomes.
Bengaluru, despite not being the hottest city in the analysis, still showed major groundwater depletion.
This strengthened the hypothesis that:
> structural extraction and urban demand were stronger drivers than temperature alone.


### The crisis remained largely invisible until the datasets were connected together.
Many cities still appear economically functional on the surface while underlying groundwater systems continue weakening underneath.
The project ultimately reframed water stress as:
- an infrastructure problem,
- an operational continuity problem,
- and a long-term business risk problem.

# Dashboard Preview

## Page 1 — Overview
Which cities are losing groundwater and how fast?

![Overview Dashboard](assets/dashboard1.png)



## Page 2 — The Investigation
Is rainfall or heat actually causing the collapse?

![Investigation Dashboard](assets/dashboard2.png)



## Page 3 — Business Risk Verdict
Which industries face the highest exposure by city?

![Business Risk Dashboard](assets/dashboard3.png)



# Workflow Architecture

![Workflow](assets/workflow.png)



# Data Architecture & Spatial Crosswalk

The core engineering challenge:
> four datasets, four geographic resolutions.

A Spatial Crosswalk was engineered in Python to unify all sources into:
> one city × one year backbone.

| Source | Geographic Level | Purpose |
|---|---|---|
| Open-Meteo (ERA5) | City | Rainfall, temperature, humidity |
| CGWB | District / Well | Groundwater measurements |
| WRI Aqueduct 4.0 | State / Basin | Structural water risk |
| World Bank API | National | GDP + population context |

Final master table:
> 10 cities × 24 years = 240 rows



# Groundwater Logic Why January Only

Most groundwater analyses use seasonal averages.
This project did not.

Only January (pre-monsoon) readings were extracted because:
- monsoon months artificially elevate groundwater levels,
- January provides the clearest stress signal before seasonal recharge.

```python
cgwb_long = cgwb_df.melt(
    id_vars=['Station Code', 'District', 'Latitude', 'Longitude'],
    value_vars=jan_columns,
    var_name='year',
    value_name='gwl_mbgl'
)

cgwb_long['gwl_depletion'] = (
    cgwb_long['gwl_mbgl']
    - cgwb_long['baseline_gwl']
)
```

Baseline year:
- 2000 for most cities
- 2004 for Hyderabad

Wells were filtered within a 50km radius around city coordinates instead of using state-level averages.


# Feature Engineering

## stress_acceleration
Measures yearly groundwater decline relative to baseline year.

```python
df['stress_acceleration'] = (
    df['gwl_depletion']
    / df['years_since_baseline']
)
```



## city_sector_exposure
Combined exposure metric identifying industry-city risk clusters.

```python
df[f'{sector}_exposure'] = (
    df['bws_mean_score']
    + df[f'{sector}_tot_mean_score']
)
```



# Data Limitations

| Limitation | Detail |
|---|---|
| WRI Resolution | Structural scores exist at state level |
| Kolkata Gap | No January groundwater readings available |
| Static WRI Scores | Scores do not vary year-over-year |
| CGWB Coverage | Groundwater coverage ends before final years |



# Tech Stack

| Layer | Tools |
|---|---|
| Data Engineering | Python, Pandas, NumPy |
| Visualisation | Tableau Public |
| Data Sources | Open-Meteo, CGWB, WRI Aqueduct, World Bank API |



# Repository Structure

```bash
liquid-assets/
│
├── data/
├── notebooks/
├── dashboards/
└── README.md
```



# Author

**Shapna**  
Python · Tableau · Business Risk Intelligence

- LinkedIn: [www.linkedin.com/in/shapna-selvi-0074b6351]
- Tableau Dashboard: [https://public.tableau.com/views/GrowthUnderWaterStressDashboard/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link]
