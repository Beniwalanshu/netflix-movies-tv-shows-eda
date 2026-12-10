# netflix-movies-tv-shows-eda
# Netflix Movies & TV Shows Data Analysis

## Project Overview
End-to-end data cleaning and exploratory data analysis (EDA) on the Netflix catalog dataset (`netflix_titles.csv`) using Python and Pandas to explore content distribution across formats, countries, ratings, release/addition trends, and genres.

## Tech Stack
- **Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Environment:** Jupyter Notebook

## Key Steps & Deliverables
- **Data Cleaning:** Handled missing values in `director`, `cast`, `country`, `date_added`, `rating`, and `duration`.
- **Date & Feature Processing:** Converted `date_added` to datetime and extracted `year_added` and `month_added`, along with `primary_country` and `primary_genre`.
- **Exploratory Data Analysis:**
  - Movies vs. TV Shows distribution
  - Top 10 content-producing countries
  - Content ratings breakdown
  - Yearly content addition trends
  - Top genres and movie duration distribution

## Key Insights
- **Catalog Format:** Movies make up a larger share of the catalog compared to TV Shows.
- **Top Countries:** The United States leads in primary content production, followed by markets such as India and the United Kingdom.
- **Ratings & Genres:** `TV-MA` and `TV-14` are among the most frequent ratings, with strong presence across dramas, international titles, and comedies.
- **Trends & Duration:** Content additions saw strong growth between 2016 and 2019, and average movie runtime sits around **99 minutes**.

## How to Run
1. Clone or download this repository.
2. Keep `netflix_project.ipynb` and `netflix_titles.csv` in the same folder.
3. Open `netflix_project.ipynb` in JupyterLab or VS Code and run all cells.
