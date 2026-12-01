# World Happiness Report — Exploratory Data Analysis & Storytelling

Exploratory data analysis, multi-library visualization, and data storytelling on the **World Happiness Report (2015–2019)** dataset, with a primary cross-sectional focus on **2016** (156 countries) and an interactive **Bokeh** dashboard.

**Author:** Zhanar Muratova

## Overview

This project investigates which socioeconomic, social-support, health, and unmeasured factors align with higher national Happiness Scores across the world. The workflow spans data cleaning, feature engineering, statistical correlation analysis, static and interactive visualizations, and an 11-slide storytelling presentation.

**Dataset:** [World Happiness Report (`unsdsn/world-happiness`) on Kaggle](https://www.kaggle.com/datasets/unsdsn/world-happiness), based on Gallup World Poll life evaluation scores.

## Repository Contents

| File | Description | 
| ----- | ----- | 
| `HappinessEDA.ipynb` | End-to-end Jupyter notebook covering data preparation, EDA, correlation analysis, and visualizations | 
| `happiness_dashboard.html` | Standalone interactive Bokeh dashboard with linked Happiness Score and GDP range sliders | 
| `world happiness tendencies storytelling.pdf` | 11-slide data storytelling deck summarizing key findings and recommendations | 

**Presentation:** [World Happiness Dataset Storytelling Presentation (Google Slides)](https://docs.google.com/presentation/d/1njUzE-3Iy1SSkDWB-eI7GhHyzt8aF0UATezc7F6Sk0k/edit?usp=sharing)

## Key Findings

* **Economic & Social Drivers:** `Economy (GDP per Capita)` ($r = 0.79$) and `Family` ($r = 0.73$) show the strongest positive correlations with `Happiness Score` in 2016. No country with a GDP contribution above `1.3` falls into the below-average happiness group, while Denmark achieves the top score (`7.526`) with an upper-medium GDP contribution (`~1.44`).

* **Regional Disparities:** **Oceania** leads all continents with an average Happiness Score of `7.32`, followed by **The Americas** (`6.19`) and **Europe** (`5.92`). **Africa** records the lowest continental average (`4.16`), with lower-scoring countries concentrated in Africa and South Asia.

* **Unmeasured Structural Factors:** `Dystopia Residual` correlates positively with `Happiness Score` ($r = 0.55$), showing that domestic politics, culture, and historical context contribute alongside core economic and health indicators.

* **Health Progress Over Time (2015–2019):** Most countries—including Kazakhstan—increased their `Health (Life Expectancy)` contribution between 2015 and 2019, while national Happiness Scores remained relatively stable.

* **Balanced Well-Being:** High Happiness Scores consistently align with a combination of strong family support and high health contributions rather than any single isolated metric.

## Visualizations & Libraries

| Library | Visualizations | 
| ----- | ----- | 
| **Matplotlib** | GDP Contribution vs. Happiness Score scatter plot; Average Happiness Score by Continent bar chart | 
| **Seaborn** | Regional distributions, correlation heatmap, and Family vs. Health vs. Happiness multi-dimensional scatter plot | 
| **Plotly** | Global Happiness Score choropleth map; Happiness vs. Dystopia Residual scatter; animated 2015–2019 Health vs. Happiness trend highlighting Kazakhstan | 
| **Bokeh** | Interactive HTML dashboard (`happiness_dashboard.html`) with `CustomJS` callbacks filtering countries and dynamically recalculating regional averages | 

## Tech Stack

* **Language:** Python 3

* **Data Processing:** `pandas`, `numpy`, `kagglehub`

* **Visualization:** `matplotlib`, `seaborn`, `plotly`, `bokeh`

## Getting Started

1. Clone this repository and navigate into the project folder:

   ```
   git clone https://github.com/tarochiquewlove/world-happiness-eda.git
   cd world-happiness-eda
   
   ```

2. Install the required Python packages:

   ```
   pip install pandas numpy matplotlib seaborn plotly bokeh kagglehub jupyter
   
   ```

3. Configure your Kaggle API credentials locally (for example, via `~/.kaggle/kaggle.json` or environment variables) before running `kagglehub.dataset_download`. Never commit `.env` or `kaggle.json` files to version control.

4. Launch Jupyter and run `HappinessEDA.ipynb` from top to bottom to reproduce all figures and regenerate `happiness_dashboard.html`.