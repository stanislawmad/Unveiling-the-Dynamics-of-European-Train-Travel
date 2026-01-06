# Unveiling the Dynamics of European Train Travel

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

An exploratory data analysis of European rail passenger trends from 2004-2021, examining patterns across EU membership categories and correlations with car ownership.

## 📊 Overview

This project analyzes Eurostat data on European rail transportation to uncover:

- **Temporal trends** in rail passenger numbers across Europe
- **Regional patterns** comparing Old EU, New EU, and Non-EU countries
- **Correlations** between rail usage and car ownership rates
- **Impact of events** like the 2008 financial crisis and 2020 pandemic

## 📁 Project Structure

```
├── Unveiling_the_Dynamics_of_European_Train_Travel.ipynb  # Main analysis notebook
├── csv.zip                                                 # Data files (extract before use)
│   ├── rail_passengers_total.csv                          # Rail passenger counts
│   ├── rail_passengers_kilometers_total.csv               # Passenger-kilometers data
│   └── road_eqs_carhab.csv                                # Car ownership data
├── Presentation_Unveiling_The_Dynamics.pdf                # Presentation slides
└── README.md                                              # This file
```

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- Jupyter Notebook or JupyterLab

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd <repository-name>
   ```

2. **Extract the data files**
   ```bash
   unzip csv.zip -d .
   mv csv/* .
   rmdir csv
   ```

3. **Install dependencies**
   ```bash
   pip install pandas seaborn matplotlib pycountry pypopulation countryinfo
   ```

4. **Launch Jupyter**
   ```bash
   jupyter notebook Unveiling_the_Dynamics_of_European_Train_Travel.ipynb
   ```

## 📈 Data Sources

All data is sourced from [Eurostat](https://ec.europa.eu/eurostat):

| File | Description | Unit |
|------|-------------|------|
| `rail_passengers_total.csv` | Rail passenger counts by country/year | Thousands |
| `rail_passengers_kilometers_total.csv` | Distance traveled by passengers | Millions km |
| `road_eqs_carhab.csv` | Passenger cars per 1,000 inhabitants | Cars/1000 people |

**Time period:** 2004-2021  
**Countries covered:** 33 European nations

## 🔧 Notebook Structure

The analysis is organized into clear sections:

1. **Setup and Imports** - Load required libraries
2. **Configuration** - Define constants and reference data
3. **Helper Functions** - Reusable utility functions with type hints
4. **Data Loading** - Transform CSV data to analysis-ready format
5. **Data Enrichment** - Add ISO codes, population, area, EU membership
6. **Visualization Setup** - Configure plotting styles
7. **Visualizations** - Multiple chart types exploring the data
8. **Summary Statistics** - Key metrics and aggregations

## 📊 Key Visualizations

- **Timeline chart** - Total passengers over time with key year annotations
- **Grouped line chart** - Trends by EU membership status
- **Heatmap** - Year-over-year changes by country
- **Scatter plots** - Population vs area, cars vs rail usage
- **Distribution plots** - Violin and ECDF plots by membership category

## 🏛️ EU Membership Categories

Countries are classified into three groups:

| Category | Description | Example Countries |
|----------|-------------|-------------------|
| **Old EU** | Founding members + pre-2004 accessions | Germany, France, UK, Spain |
| **New EU** | Countries joining 2004 or later | Poland, Czech Republic, Romania |
| **Non Members** | Non-EU European countries | Switzerland, Norway, Turkey |

## 🛠️ Dependencies

| Package | Purpose |
|---------|---------|
| `pandas` | Data manipulation and analysis |
| `seaborn` | Statistical visualizations |
| `matplotlib` | Core plotting functionality |
| `pycountry` | ISO country code lookups |
| `pypopulation` | Population data retrieval |
| `countryinfo` | Country area information |

## 📝 Key Findings

1. **Pre-pandemic growth**: European rail travel showed steady growth from 2004-2019
2. **COVID-19 impact**: 2020 saw dramatic decline across all regions
3. **Regional differences**: Old EU countries have higher per-capita rail usage
4. **Inverse correlation**: Higher car ownership often correlates with lower rail usage

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is open source and available under the MIT License.

## 🙏 Acknowledgments

- Data provided by [Eurostat](https://ec.europa.eu/eurostat)
- Built with Python data science stack
