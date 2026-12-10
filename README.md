# SpaceX Rocket Landing Prediction Capstone IBM

## Introduction

This project is part of the IBM Data Science Professional Certificate Capstone Project. It focuses on analyzing SpaceX Falcon 9 launch data and developing machine learning models to predict the success of first-stage rocket landings.

The primary objective is to identify patterns and relationships between launch characteristics, payload mass, booster versions, launch sites, and landing outcomes. By applying data science techniques, this project explores the factors that may influence the success of Falcon 9 first-stage landings.

The project follows an end-to-end data science workflow, including web scraping, data collection, data wrangling, exploratory data analysis, data visualization, geospatial analysis, dashboard development, and predictive modeling.

## Project Objectives

- Collect historical SpaceX launch data from multiple sources.
- Perform data cleaning and preprocessing.
- Explore relationships between launch characteristics and landing outcomes.
- Analyze launch sites and geographical proximity using interactive maps.
- Develop an interactive dashboard to visualize launch data.
- Build and evaluate machine learning models to predict first-stage landing outcomes.

## Project Structure

| File | Description |
|---|---|
| `01_Webscraping.ipynb` | Collect launch information through web scraping. |
| `02_Data_Collection.ipynb` | Retrieve SpaceX launch data using API requests. |
| `03_Data_Wrangling.ipynb` | Clean and preprocess the collected data. |
| `04_EDA_SQL.ipynb` | Perform exploratory data analysis using SQL. |
| `05_Data_Visualization.ipynb` | Explore and visualize launch data. |
| `06_Interactive_Map.ipynb` | Visualize launch sites and launch outcomes using Folium. |
| `07_Dashboard.py` | Develop an interactive SpaceX launch dashboard. |
| `08_Prediction.ipynb` | Build and evaluate machine learning prediction models. |
| `spacex_launch_dash.csv` | Dataset used for dashboard development. |

## Technologies and Tools

- **Programming Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn, Plotly
- **Geospatial Analysis:** Folium
- **Database:** SQL, SQLite
- **Machine Learning:** Scikit-learn
- **Dashboard Development:** Plotly Dash
- **Development Environment:** Jupyter Notebook, Visual Studio Code

## Methodology

### 1. Data Collection
Collect SpaceX launch records through web scraping and API requests.

### 2. Data Wrangling
Clean, transform, and prepare the dataset for exploratory analysis and machine learning.

### 3. Exploratory Data Analysis
Investigate launch success patterns using SQL queries, statistical analysis, and data visualization.

### 4. Interactive Geospatial Analysis
Visualize launch locations, geographical characteristics, and successful or failed launches using Folium.

### 5. Dashboard Development
Create an interactive dashboard to explore launch outcomes based on different mission characteristics.

### 6. Predictive Modeling
Develop machine learning classification models to predict Falcon 9 first-stage landing success.

## Installation and Execution

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate to the project directory:

```bash
cd YOUR_REPOSITORY_NAME
```

Install the required dependencies:

```bash
pip install pandas numpy matplotlib seaborn plotly folium scikit-learn requests beautifulsoup4 sqlalchemy dash
```

Run the dashboard:

```bash
python 07_Dashboard.py
```

Open the Jupyter notebooks to explore the individual stages of the project.

## Expected Outcomes

This project aims to:

- Identify patterns associated with successful Falcon 9 first-stage landings.
- Examine the relationships between payload mass, booster versions, and launch outcomes.
- Explore the geographical distribution of SpaceX launch sites.
- Develop predictive models for first-stage landing outcomes.
- Communicate findings through interactive visualizations and dashboards.

## Conclusion

This capstone project demonstrates the application of data science methodologies to real-world aerospace data. By integrating data collection, exploratory analysis, geospatial visualization, and machine learning, the project provides insights into SpaceX launch operations and the prediction of Falcon 9 first-stage landing outcomes.

## Author

**Melvan Safero Lee**

IBM Data Science Professional Certificate – Capstone Project
