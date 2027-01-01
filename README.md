# SpaceX Falcon 9 First Stage Landing Prediction

Final project for the IBM Applied Data Science Capstone.

## Overview

SpaceX advertises Falcon 9 launches at about 62 million dollars, while other providers charge upward of 165 million dollars. Much of the saving comes from reusing the first stage. This project uses past launch data to predict whether the first stage will land successfully, which helps estimate the cost of a launch.

## Project Files

| Step | File | Description |
|---|---|---|
| 1. Data collection (API) | [jupyter-labs-spacex-data-collection-api.ipynb](jupyter-labs-spacex-data-collection-api.ipynb) | Request SpaceX launch data, keep Falcon 9 launches, fill missing payload values |
| 2. Data collection (web scraping) | [jupyter-labs-webscraping.ipynb](jupyter-labs-webscraping.ipynb) | Scrape Falcon 9 launch records from Wikipedia with BeautifulSoup |
| 3. Data wrangling | [labs-jupyter-spacex-Data_wrangling.ipynb](labs-jupyter-spacex-Data_wrangling.ipynb) | Explore the data and create the landing label (`Class`) |
| 4. EDA with SQL | [jupyter-labs-eda-sql-coursera_sqllite.ipynb](jupyter-labs-eda-sql-coursera_sqllite.ipynb) | Answer 10 questions with SQL queries in SQLite |
| 5. EDA with visualization | [edadataviz.ipynb](edadataviz.ipynb) | Plot launch patterns and prepare features |
| 6. Interactive map | [lab_jupyter_launch_site_location.ipynb](lab_jupyter_launch_site_location.ipynb) | Map launch sites, outcomes and nearby infrastructure with Folium |
| 7. Dashboard | [spacex-dash-app.py](spacex-dash-app.py) | Explore success rate and payload with Plotly Dash |
| 8. Machine learning | [SpaceX_Machine_Learning_Prediction_Part_5.ipynb](SpaceX_Machine_Learning_Prediction_Part_5.ipynb) | Tune and compare four classification models |

## Key Results

- 60 of the 90 Falcon 9 launches in the dataset (66.7%) landed successfully.
- The yearly success rate rose overall from 2013 to 2020, with dips in 2018 and 2020.
- KSC LC-39A had the highest success rate in the launch site data used for the map and dashboard (10 of 13, 76.9%).

| Model | Cross-validation accuracy | Test accuracy |
|---|---|---|
| Decision Tree | 90.4% | 77.8% |
| KNN | 84.8% | 83.3% |
| SVM | 84.8% | 83.3% |
| Logistic Regression | 84.6% | 83.3% |

The test set has only 18 launches, so the gap in test accuracy comes from a single prediction. All four models wrongly predicted a successful landing for 3 failed landings.

## Tools

Python, Pandas, NumPy, BeautifulSoup, SQLite, Matplotlib, Seaborn, Folium, Plotly Dash, scikit-learn

## Run the Dashboard

Place `spacex_launch_dash.csv` from the course in the same folder as the script, then run:

```bash
pip install pandas dash plotly
python spacex-dash-app.py
```

Open http://127.0.0.1:8050 in a browser.
