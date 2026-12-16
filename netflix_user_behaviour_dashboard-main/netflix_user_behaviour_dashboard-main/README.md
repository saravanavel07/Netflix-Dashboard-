<div align="center">

<a href="https://www.netflix.com/" aria-label="Netflix">
  <img src="https://upload.wikimedia.org/wikipedia/commons/0/08/Netflix_2015_logo.svg" alt="Netflix original wordmark" width="220">
</a>

# Netflix User Behaviour Dashboard

### Explore viewing behaviour, user segments, and content trends

An analytics project combining a Power BI report, Python notebook, and curated datasets.

<img src="assets/netflix-particle-scene.svg" alt="Animated red 3D-style particle field" width="100%">

[![Power BI](https://img.shields.io/badge/Power%20BI-Interactive%20Report-F2C811?logo=powerbi&logoColor=black)](Netflix/Netflix%20Dashboard.pbix)
[![Python 3.12](https://img.shields.io/badge/Python-3.12.3-3776AB?logo=python&logoColor=white)](Netflix/Netfilx.ipynb)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](Netflix/Netfilx.ipynb)
[![HTML](https://img.shields.io/badge/HTML-Notebook%20Export-E34F26?logo=html5&logoColor=white)](Netflix/Netfilx.html)
[![Data](https://img.shields.io/badge/Data-CSV%20%7C%20Excel-217346?logo=microsoftexcel&logoColor=white)](#data-files)

</div>

---

## Project overview

This project brings together a Power BI dashboard and a Python notebook to explore Netflix-related user and content data. It includes a report file, notebook outputs, CSV datasets, and supporting Excel tables.

The animated particle banner is a visual accent for this README. It is not part of the Power BI report or an automatically updating live dashboard. The HTML file is an exported notebook view; use the Power BI report for dashboard interaction.

## Dashboard preview

The repository includes these dashboard screenshots:

<div align="center">
  <img src="Netflix/Screenshot%202025-08-29%20134115.png" alt="Netflix dashboard preview 1" width="31%">
  <img src="Netflix/Screenshot%202025-08-29%20134143.png" alt="Netflix dashboard preview 2" width="31%">
  <img src="Netflix/Screenshot%202025-08-29%20134201.png" alt="Netflix dashboard preview 3" width="31%">
</div>

Open the [Power BI report](Netflix/Netflix%20Dashboard.pbix) to explore its available visuals and filters. The notebook and exported HTML show the included Python analysis and charts.

## Technology stack

| Technology | How it is used |
| --- | --- |
| **Microsoft Power BI** | Interactive report authoring and dashboard viewing (`.pbix`). |
| **Python 3.12.3** | Notebook kernel used for data exploration. |
| **Jupyter Notebook** | Organizes the analysis, code cells, and chart outputs (`.ipynb`). |
| **Pandas** | Loads tabular data and performs DataFrame operations and summaries. |
| **Matplotlib** | Creates plots and chart layouts in the notebook. |
| **Seaborn** | Builds statistical and categorical visualizations. |
| **HTML** | Presents an exported, browser-viewable version of the notebook. |
| **CSV and Excel** | Store the source, cleaned, dimension, and usage data. |

## What you can explore

The included notebook and report are intended to help explore topics such as:

- Genre and content distribution
- Viewing activity and usage patterns
- User demographics and geography
- Subscription methods and revenue
- Satisfaction, ratings, and content preferences

The exact metrics and filters depend on the visuals in the Power BI report and the columns present in each dataset.

## Repository contents

All project files are in the [`Netflix`](Netflix/) folder.

| File | Description |
| --- | --- |
| [`Netflix Dashboard.pbix`](Netflix/Netflix%20Dashboard.pbix) | Power BI report; open with Power BI Desktop. |
| [`Netfilx.ipynb`](Netflix/Netfilx.ipynb) | Python/Jupyter analysis notebook. |
| [`Netfilx.html`](Netflix/Netfilx.html) | Static HTML export of the notebook and its saved outputs. |
| [`netflix_titles.csv`](Netflix/netflix_titles.csv) | Netflix titles dataset. |
| [`Cleaned Data Netflix.csv`](Netflix/Cleaned%20Data%20Netflix.csv) | Cleaned data used by the analysis. |
| [`Dim_User.xlsx`](Netflix/Dim_User.xlsx) | User dimension table. |
| [`Dim_Subscription.xlsx`](Netflix/Dim_Subscription.xlsx) | Subscription dimension table. |
| [`Fact_Netflix_Usage.xlsx`](Netflix/Fact_Netflix_Usage.xlsx) | Netflix usage fact table. |
| [`assets/netflix-particle-scene.svg`](assets/netflix-particle-scene.svg) | Lightweight animated README banner. |

## Get started

### View the Power BI dashboard

1. Install [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Open [`Netflix Dashboard.pbix`](Netflix/Netflix%20Dashboard.pbix).
3. If Power BI prompts for data sources, update the paths to the files in the `Netflix` folder.

### Run the notebook

1. Install Python 3 and Jupyter Notebook or JupyterLab.
2. Install the notebook libraries:

   ```bash
   python -m pip install pandas matplotlib seaborn jupyter
   ```

3. Open [`Netfilx.ipynb`](Netflix/Netfilx.ipynb) in Jupyter.
4. In the first notebook cell, update the CSV path to the location of `Cleaned Data Netflix.csv` on your computer.
5. Run the cells in order.

The notebook currently contains a local Windows file path, so it must be changed before running on another computer.

### View the HTML export

Open [`Netfilx.html`](Netflix/Netfilx.html) in a modern browser. It displays the saved notebook content and outputs; it does not refresh from the datasets or provide the same interactivity as the Power BI report.

## Data files

The repository provides a mix of CSV and Excel files for analysis and reporting. Review the data and any applicable usage terms before redistributing it. The datasets and dashboard are included for demonstration and learning purposes.

## Project scope

This is an independent analytics project and is not affiliated with or endorsed by Netflix. Netflix names and branding belong to their respective owners. The logo above is used only to identify the subject of this project.

## Author

Created by [@saravanavel07](https://github.com/saravanavel07).

---

If you find this project useful, consider starring the repository or sharing feedback through GitHub Issues.
