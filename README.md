# App Store & Google Play Store Analysis

Data cleaning and market analysis project aimed at identifying profitable free-to-download mobile app profiles across the Apple App Store and Google Play Store.

## Project Overview

Using pure Python (`csv.reader` and custom helper functions), `Appstore and Googlestore.ipynb` cleans both datasets, removes duplicates and non-English or paid apps, and compares genre/category popularity against user ratings and install counts.

## Key Steps Performed

1. **Data Exploration & Cleaning**
   - Built an `explore_data()` helper to inspect row slices and dataset dimensions.
   - Removed corrupted rows (e.g., missing category shift at index `10472` in the Google Play dataset).
   - Deduplicated Google Play entries by keeping the record with the highest review count (`reviews_max`).
   - Filtered out non-English apps using an ASCII-threshold `is_english()` check (allowing up to 3 non-ASCII characters).
   - Isolated free apps (`price == '0'` / `0.0`) from both marketplaces.
2. **Market & Category Analysis**
   - Built `freq_table()` and `display_table()` to compute percentage distributions across App Store genres and Google Play categories/genres.
   - Computed average user ratings per App Store genre.
   - Computed average install counts per Google Play category and inspected high-install outliers in Communication and Books & Reference.

## Repository Contents

- `Appstore and Googlestore.ipynb` — Complete cleaning and analysis notebook.

## Tech Stack

- Python 3 (`csv` standard library)
- Jupyter Notebook

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/princejha082007-pixel/App-Store-Google-Play-Analysis-Project.git
   cd App-Store-Google-Play-Analysis-Project
   ```
2. Place `AppleStore.csv` and `googleplaystore.csv` in the project directory and run `Appstore and Googlestore.ipynb` in Jupyter.
