# CA-Wildfire-Risk-Model
Practicing scraping data to predict the likelihood and financial severity of wildfires across state of California

## Objective
With the increasing severity of natural disasters, the Property & Casualty (P&C) insurance market in California is facing an insurability crisis. Traditional pricing models often struggle to capture localized climate shifts. 

This project builds a spatial risk model to predict the frequency and financial severity of wildfires across California ZIP codes. By bridging raw environmental data with public municipality and property data, this model outputs a Pure Premium estimate for localized risk.

## Methodology
This project utilizes Generalized Linear Models (GLMs) to execute the foundational actuarial pricing equation:

$$\text{Pure Premium} = \text{Claim Frequency} \times \text{Claim Severity}$$

1. **Frequency Modeling:** A Poisson regression is used to predict the localized probability of a wildfire based on historical climate indicators.
2. **Severity Modeling:** A Gamma regression estimates the financial impact of a fire, heavily utilizing localized property valuation data.
3. **Spatial Engineering:** Because climate data is bound to specific geographic weather stations rather than actuarial rating territories (ZIP codes), a Spatial Join is executed to accurately map environmental risk to property exposures.

## Data Pipeline & Architecture
A core component of this project involves navigating and extracting data from strictly regulated public portals and federal APIs:
* **Climate Data:** Automated extraction of the Global Historical Climatology Network - Daily (GHCND) dataset via the **NOAA API**.
* **Geospatial Boundaries:** ZCTA boundaries extracted from the **US Census Bureau TIGER/Line** database.
* **Property Exposure:** Sourced from California open data portals and municipality transparency reports.

## Technology Stack
* **Language:** Python
* **Data Extraction:** `requests`, REST APIs
* **Spatial Analysis:** `geopandas`, `shapely`
* **Statistical Modeling:** `statsmodels`, `scipy`
* **Data Manipulation:** `pandas`, `numpy`

## Project Structure
* `data/`: Contains `.gitignore` for raw datasets and spatial shapefiles.
* `notebooks/`: 
  * `01_NOAA_API_Pipeline.ipynb`
  * `02_Spatial_Join_and_Mapping.ipynb`
  * `03_GLM_Actuarial_Pricing.ipynb`
* `scripts/`: Helper functions for data cleaning and API requests.
