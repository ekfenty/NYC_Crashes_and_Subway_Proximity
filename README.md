
# NYC Crashes & Subway Proximity

### Assessing the Relationship Between Public Transit Proximity and Motor Vehicle Crash Rates in New York City

[![Website](https://img.shields.io/badge/Website-Live-668C78?style=for-the-badge&logo=quarto&logoColor=white)](https://YOUR-USERNAME.github.io/nyc-crashes-and-subway-proximity/)

[![Interactive Map](https://img.shields.io/badge/Explore-Interactive%20Map-244B68?style=for-the-badge&logo=leaflet&logoColor=white)](https://YOUR-USERNAME.github.io/nyc-crashes-and-subway-proximity/m_crash_density.html)

[![Notebook](https://img.shields.io/badge/View-Jupyter%20Notebook-EA8C36?style=for-the-badge&logo=jupyter&logoColor=white)](https://github.com/YOUR-USERNAME/nyc-crashes-and-subway-proximity/blob/main/Final_Project_Analysis.ipynb)

---

## Project Overview

This project investigates the relationship between public transit proximity and motor vehicle crash rates in New York City.

Utilizing New York City Police Department (NYPD) motor vehicle crash data from 2016 to 2026 and the location of Metropolitan Transportation Authority (MTA) subway stations, the analysis examines how crash rates vary with increasing distance from subway stations.

The project combines exploratory data analysis, geospatial analysis, interactive mapping, and statistical modeling to investigate whether proximity to public transportation is associated with differences in motor vehicle crash rates.

**Research Question:**

Does distance from a subway station impact the number of motor vehicle crashes in New York City?

**Author:** Erika Fenty

---

## Interactive Map

The interactive Folium map visualizes motor vehicle crash density within five concentric distance bands surrounding NYC subway stations.

Each station is assigned a geographic territory using Voronoi polygons to prevent overlapping station areas from being counted more than once.

![NYC Crash Density Map](images/map_preview.png)

[Explore the Full Interactive Map](https://YOUR-USERNAME.github.io/nyc-crashes-and-subway-proximity/m_crash_density.html)

---

## Methodology

The analysis consists of three primary components.

### 1. Exploratory Data Analysis

- Calculate total motor vehicle crashes.
- Compare collisions, injuries, and fatalities across NYC boroughs.
- Examine crash distributions by month and hour of the day.
- Visualize patterns using Plotly and Seaborn.

### 2. Geospatial Analysis

- Map MTA subway station locations.
- Create five concentric distance bands around 493 subway stations.
- Generate Voronoi polygons to assign each geographic area to its nearest station.
- Intersect distance bands with Voronoi polygons.
- Assign crashes to their nearest subway station.
- Calculate crash counts and crash density in each distance band.

### 3. Negative Binomial Regression

A Negative Binomial regression model is used to assess differences in crash rates across the five distance bands.

The model accounts for:

- Differences in polygon area through an exposure offset.
- Variation between subway stations through station-level random intercepts.
- Overdispersion in crash count data.

The model results are interpreted using incidence rate ratios (IRRs), 95% confidence intervals, and percentage changes.

### Key Finding

The analysis finds a continuous decrease in estimated crash rates as distance from subway stations increases.

Relative to the 0–100 meter reference band, the estimated crash rates decrease by approximately:

| Distance Band | Estimated Change |
|:---|---:|
| 100–200 meters | -38% |
| 200–300 meters | -44% |
| 300–400 meters | -52% |
| 400–500 meters | -57% |

These findings describe the modeled relationship and do not establish that subway proximity itself causes changes in crash rates.

---

## Repository Structure

```text
nyc-crashes-and-subway-proximity/
│
├── _quarto.yml
├── index.qmd
├── map.qmd
├── styles.scss
│
├── Final_Project_Analysis.ipynb
├── m_crash_density.html
│
├── images/
│   └── map_preview.png
│
├── requirements.txt
├── README.md
├── .gitignore
│
└── docs/
    ├── index.html
    ├── map.html
    ├── Final_Project_Analysis.html
    ├── m_crash_density.html
    └── images/
```

The `docs/` directory is generated when the Quarto website is rendered. It contains the website files published through GitHub Pages.

---

## Technologies Used

| Technology | Purpose |
|:---|:---|
| Python | Data analysis and statistical modeling |
| Pandas | Data cleaning and manipulation |
| GeoPandas | Geospatial analysis |
| Shapely | Geometric operations and Voronoi polygons |
| Folium | Interactive geographic mapping |
| Plotly | Interactive visualizations |
| Matplotlib & Seaborn | Statistical visualization |
| PyMC | Bayesian Negative Binomial regression |
| Jupyter Notebook | Analysis and documentation |
| Quarto | Website generation |
| GitHub Pages | Website hosting |

---

## Data Sources

**1. NYPD Motor Vehicle Collisions – Crashes**

New York City Open Data.

https://data.cityofnewyork.us/Public-Safety/Motor-Vehicle-Collisions-Crashes/h9gi-nx95/about_data

**2. MTA Subway Stations**

Metropolitan Transportation Authority, New York City Transit.

New York State Open Data.

https://data.ny.gov/Transportation/MTA-Subway-Stations/39hk-dx4f/about_data

---

## Run the Project Locally

### Requirements

- Python 3.10 or newer
- Jupyter Notebook
- Quarto
- Git

### Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/nyc-crashes-and-subway-proximity.git

cd nyc-crashes-and-subway-proximity
```

Install the required Python packages:

```bash
pip install -r requirements.txt
```

Download the datasets from the sources listed above and prepare the additional geographic boundary files required by the notebook.

Update the local file paths in the notebook before running the analysis.

### Render the Website

Install Quarto from:

https://quarto.org/docs/get-started/

Render the website:

```bash
quarto render
```

Preview the website:

```bash
quarto preview
```

The generated website will be saved in the `docs/` directory.

---

## Publishing with GitHub Pages

1. Push the project files to your GitHub repository.
2. Run `quarto render` to generate the website.
3. Commit and push the generated `docs/` folder.
4. Navigate to your repository's **Settings → Pages**.
5. Under Build and deployment, select **Deploy from a branch**.
6. Select your `main` branch and the `/docs` folder.
7. Save your settings.

Your website will be available at:

https://YOUR-USERNAME.github.io/nyc-crashes-and-subway-proximity/

---

## Author

**Erika Fenty**

Urban Data Analysis | Transportation Planning | Geospatial Analysis

This project was developed to investigate the relationship between public transportation accessibility and motor vehicle crash rates in New York City.
