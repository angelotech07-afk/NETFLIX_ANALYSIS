# Internship Submission Screenshot Checklist

Capture **genuine screenshots** of the executed Jupyter Notebooks, rendered charts, and folder structure, and save them inside this `screenshots/` folder before submitting.

## 1. Final Folder Structure
- [ ] `01_folder_structure.png` — File Explorer / VS Code / terminal view showing `INTERN/` with all folders (`DATASET/`, `Task_1_Data_Cleaning/`, `Task_2_Content_Analysis/`, `Task_3_Country_Analysis/`, `Task_4_Release_Year_Analysis/`, `cleaned_data/`, `visualizations/`, `screenshots/`, `README.md`, `requirements.txt`).

## 2. Task 1 – Data Cleaning (`Task1_Netflix_Data_Cleaning.ipynb`)
- [ ] `02_task1_initial_inspection.png` — Notebook output showing dataset shape `(8790, 10)`, column types, and missing/placeholder summary (`director`: 2,588, `country`: 287).
- [ ] `03_task1_cleaning_summary.png` — Before vs. After cleaning comparison table (`8,790 -> 8,786` rows, `4` content duplicates removed, `date_added` converted to `datetime64[ns]`) and export verification (`netflix_cleaned.csv`).
- [ ] `04_task1_visualizations.png` — Rendered `task1_missing_placeholders_before_cleaning.png` and `task1_cleaning_summary.png`.

## 3. Task 2 – Content Type Analysis (`Task2_Netflix_Content_Type_Analysis.ipynb`)
- [ ] `05_task2_counts_table.png` — Notebook output showing `Movies: 6,123 (69.69%)`, `TV Shows: 2,663 (30.31%)`, and difference `3,460`.
- [ ] `06_task2_visualizations.png` — Rendered `task2_content_type_count.png`, `task2_content_type_percentage.png`, and `task2_content_type_summary.png`.

## 4. Task 3 – Country Analysis (`Task3_Netflix_Country_Analysis.ipynb`)
- [ ] `07_task3_top10_tables.png` — Notebook output showing Top 10 overall countries (`United States: 3,240`, `India: 1,056`, etc.) and Movie vs. TV Show breakdown.
- [ ] `08_task3_visualizations.png` — Rendered `task3_top_10_countries.png`, `task3_country_type_comparison.png`, and `task3_country_distribution.png`.

## 5. Task 4 – Release Year Analysis (`Task4_Netflix_Release_Year_Analysis.ipynb`)
- [ ] `09_task4_yearly_stats.png` — Notebook output showing `1925–2021` range, Top 10 release years (`2018` peak with `1,144`), and `80.55%` concentration.
- [ ] `10_task4_visualizations.png` — Rendered `task4_yearly_content_trend.png`, `task4_movie_tv_year_trend.png`, `task4_top_10_release_years.png`, and `task4_release_year_summary.png`.
