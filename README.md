# Research E-Topics Lab 1: Steel Plants Geospatial Analysis

This project performs exploratory data analysis and visualization of global steel plant data using geospatial techniques. It includes a Jupyter notebook for data analysis and a Streamlit dashboard for interactive exploration.

## Overview

The project analyzes plant-level data from the Global Iron and Steel Tracker, including:
- Plant locations, capacities, and ownership information
- Geographic distribution analysis
- Company-level aggregations
- Interactive geospatial visualizations

## Project Structure

```
.
├── Lab_1_PELTIER_ERRAJI_AMAR.ipynb    # Main Jupyter notebook with EDA and analysis
├── dashboard.py                        # Streamlit dashboard application
├── plants_processed.csv                # Processed plant data (generated)
├── Plant-level-data-Global-Iron-and-Steel-Tracker-September-2025-V1.xlsx  # Source data
├── requirements.txt                    # Python dependencies
└── README.md                           # This file
```

## Technologies Used

- **Python 3.x** - Programming language
- **pandas** - Data manipulation and analysis
- **numpy** - Numerical computations
- **matplotlib** - Static plotting
- **plotly** - Interactive geospatial visualizations
- **streamlit** - Web dashboard framework

## Installation

1. Clone this repository:
```bash
git clone https://github.com/WilliamPltr/Research-ETopics-Lab1.git
cd Research-ETopics-Lab1
```

2. Create a virtual environment (recommended):
```bash
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

### Running the Jupyter Notebook

Open the notebook to explore the data analysis:
```bash
jupyter lab
# or
jupyter notebook
```

Then open `Lab_1_PELTIER_ERRAJI_AMAR.ipynb`

### Running the Streamlit Dashboard

Launch the interactive dashboard:
```bash
streamlit run dashboard.py
```

The dashboard provides:
- Interactive filters (company, region, country, capacity range)
- Key performance indicators (total plants, capacity, companies)
- Interactive map visualization
- Filtered data table

## Data Source

Data from the Global Iron and Steel Tracker (GEM) - September 2025. This dashboard is for educational purposes.

## Authors

Peltier, Erraji, Amar - ESSEC Business School
