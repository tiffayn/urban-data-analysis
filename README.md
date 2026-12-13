# Is NYC's Family Shelter System Located Where Evictions Are?

[![Website](https://img.shields.io/badge/Website-live-1B8A8F?logo=githubpages&logoColor=white)](https://YOUR-USERNAME.github.io/urban-data-analysis/)
[![Map](https://img.shields.io/badge/Interactive-map-E8743B?logo=leaflet&logoColor=white)](https://YOUR-USERNAME.github.io/urban-data-analysis/my_eviction_shelter_map.html)
[![Notebook](https://img.shields.io/badge/Jupyter-notebook-F37626?logo=jupyter&logoColor=white)](https://YOUR-USERNAME.github.io/urban-data-analysis/Final_Project_Part2.html)

**A community district analysis, January 2023 to October 2026**

To better understand if our emergency shelter system is equipped to handle the high demand caused in part by high eviction rates, this report investigates whether shelters are geographically located in areas where evictions are happening.

![Map preview](images/map_preview.png)

## What's inside

- Executed evictions by month, borough and community district
- Family shelter use over time and by facility type (standard shelter vs. commercial hotels)
- Which districts host more or less shelter than their share of evictions
- A Spearman rank correlation, a negative binomial regression and an interaction model
- An interactive folium map with shelter, eviction and gap layers

## Folder structure

```text
urban-data-analysis/
├── _quarto.yml                  # Quarto website settings
├── index.qmd                    # Home page
├── map.qmd                      # Interactive map page
├── styles.scss                  # Site styling
├── Final_Project_Part2.ipynb    # The full analysis
├── my_eviction_shelter_map.html # Saved interactive map
├── images/
│   └── map_preview.png          # Preview image
├── requirements.txt             # Python packages
├── .gitignore
├── README.md
└── docs/                        # Built website (created by quarto render)
```

## How to run it

```bash
git clone https://github.com/tiffayn/urban-data-analysis.git
cd urban-data-analysis
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

1. Download the three datasets (see below) into a `data/` folder and update the file paths in the notebook's data-loading cells.
2. Run `Final_Project_Part2.ipynb` from top to bottom and save it.
3. Install [Quarto](https://quarto.org/docs/get-started/), then build the site:

```bash
quarto preview   # live preview in your browser
quarto render    # writes the finished site to docs/
```

## Data sources

- **Evictions**: NYC Open Data
- **Individual Census by Borough, Community District, and Shelter Facility Type**: NYC Open Data
- **Community District Boundaries**: City of New York

All three are available through [NYC Open Data](https://opendata.cityofnewyork.us/).

## Credits

Analysis and website by Tiffany Z. Built with Python (pandas, geopandas, statsmodels, folium, plotly), [Quarto](https://quarto.org) and GitHub Pages.