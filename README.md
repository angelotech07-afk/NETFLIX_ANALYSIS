# Netflix Data Analysis Using Python

**Internship:** Auspify Technologies – Data Analysis Using Python  
**Project Title:** Netflix Data Analysis Using Python  

---

## 1. Project Overview & Objectives

This project performs an end-to-end exploratory data analysis (EDA) of the Netflix catalog dataset using Python 3.11 and Jupyter Notebooks. The workflow is organized into four sequential tasks:

1. **Data Cleaning & Preparation** — Inspect raw data quality, handle whitespace and placeholder values safely, remove content duplicates, standardize categories, and parse dates.
2. **Content Type Analysis** — Compare the distribution of Movies versus TV Shows across the catalog.
3. **Country-Wise Content Analysis** — Analyze geographical production concentration and regional Movie vs. TV Show patterns.
4. **Release Year Trend Analysis** — Examine historical and recent release-year trends from 1925 to 2021.

---

## 2. Dataset Description

- **Source File**: `DATASET/Dataset.csv` (preserved untouched as read-only raw data)
- **Original Size**: **8,790 records** and **10 columns**
- **Cleaned Output**: `cleaned_data/netflix_cleaned.csv` (**8,786 records**, **10 columns**)
- **Columns**:
  - `show_id`: Unique title identifier (`s1`, `s2`, ...)
  - `type`: Content format (`Movie` or `TV Show`)
  - `title`: Title name
  - `director`: Director name (`"Unknown"` where originally `"Not Given"`)
  - `country`: Country of production (`"Unknown"` where originally `"Not Given"`)
  - `date_added`: Date added to Netflix (converted to `datetime64[ns]`)
  - `release_year`: Original release year (`int64`, `1925–2021`)
  - `rating`: Content maturity rating (13 standardized categories)
  - `duration`: Runtime in minutes (Movies) or seasons (TV Shows)
  - `listed_in`: Genre/category tags

---

## 3. Tools & Libraries Used

- **Python**: `3.11.0`
- **Pandas** (`2.2.0`): Data loading, cleaning, transformation, and aggregation
- **NumPy** (`1.26.4`): Numerical operations
- **Matplotlib** (`3.8.2`): Core plotting and figure export
- **Seaborn** (`0.13.2`): Statistical data visualizations
- **Jupyter Notebook** (`notebook==7.7.0`): Interactive analysis and documentation

---

## 4. Folder Structure

```text
INTERN/
├── DATASET/
│   └── Dataset.csv                              # Original raw dataset (read-only)
├── Task_1_Data_Cleaning/
│   └── Task1_Netflix_Data_Cleaning.ipynb        # Task 1 notebook
├── Task_2_Content_Analysis/
│   └── Task2_Netflix_Content_Type_Analysis.ipynb # Task 2 notebook
├── Task_3_Country_Analysis/
│   └── Task3_Netflix_Country_Analysis.ipynb     # Task 3 notebook
├── Task_4_Release_Year_Analysis/
│   └── Task4_Netflix_Release_Year_Analysis.ipynb # Task 4 notebook
├── cleaned_data/
│   └── netflix_cleaned.csv                      # Cleaned dataset (8,786 rows)
├── visualizations/                              # All 12 exported PNG charts
├── screenshots/                                 # Submission screenshots & checklist
├── README.md                                    # Project documentation
└── requirements.txt                             # Python package dependencies
```

---

## 5. Completed Tasks & Key Findings

### Task 1 – Data Cleaning & Preparation (`Task_1_Data_Cleaning/`)
- **What was done**: Trimmed whitespace across text columns, replaced `"Not Given"` placeholders in `director` (**2,588** rows, `29.44%`) and `country` (**287** rows, `3.27%`) with `"Unknown"`, preserved real movie title `"Unknown"` (`s1468`), standardized `"UR"` ratings to `"NR"` (14 -> 13 categories), converted `date_added` to `datetime64[ns]`, and removed **4** content-duplicate rows (`s5965`, `s5966`, `s5967`, and `s6530` after whitespace trimming).
- **Result**: **8,790 -> 8,786** clean records exported to `cleaned_data/netflix_cleaned.csv` with `0` nulls, `0` whitespace issues, and `0` duplicates.

### Task 2 – Content Type Analysis (`Task_2_Content_Analysis/`)
- **Movies**: **6,123** (**69.69%**)
- **TV Shows**: **2,663** (**30.31%**)
- **Difference & Ratio**: **3,460** more Movies than TV Shows (**2.30 : 1** ratio).

### Task 3 – Country-Wise Content Analysis (`Task_3_Country_Analysis/`)
- **Coverage**: **8,499** known-country titles (`96.73%`) across **85 unique countries**, plus **287** `"Unknown"` titles (`3.27%`).
- **Top 5 Countries**: United States (**3,240**, `36.88%`), India (**1,056**, `12.02%`), United Kingdom (**638**, `7.26%`), Pakistan (**420**, `4.78%`), Canada (**271**, `3.08%`).
- **Concentration**: Top 10 countries account for **6,631 titles (75.47%)** of the catalog.
- **Format Split**: United States (`73.92%` Movies) and India (`92.33%` Movies) are Movie-led, whereas Pakistan (`83.10%` TV Shows), South Korea (`77.10%` TV Shows), and Japan (`66.41%` TV Shows) are TV-Show-led.

### Task 4 – Release Year Trend Analysis (`Task_4_Release_Year_Analysis/`)
- **Span**: **1925 to 2021** across **74 unique years** (`0` missing/invalid years).
- **Peak Year**: **2018** with **1,144 titles** (`13.02%` of catalog).
- **Recent Concentration**: **80.55%** (`7,077` titles) fall in the Top 10 years (`2012–2021`), and **94.02%** (`8,261` titles) were released in `2000` or later.
- **Movie vs. TV Show Divergence**: Movies peaked in **2018 (`766`)**, while TV Shows peaked in **2020 (`436`)** and surpassed Movies in **2021 (`315` TV Shows vs. `277` Movies)**.

---

## 6. Generated Visualizations (`visualizations/`)

| Task | Filename | Description |
| :--- | :--- | :--- |
| Task 1 | `task1_missing_placeholders_before_cleaning.png` | Placeholder (`"Not Given"`) counts & percentages by column |
| Task 1 | `task1_cleaning_summary.png` | Before-vs-after data quality issues & standardized rating distribution |
| Task 2 | `task2_content_type_count.png` | Bar chart comparing Movie vs. TV Show counts |
| Task 2 | `task2_content_type_percentage.png` | Pie chart of Movie vs. TV Show percentage share |
| Task 2 | `task2_content_type_summary.png` | Combined horizontal bar & donut summary chart |
| Task 3 | `task3_top_10_countries.png` | Horizontal bar chart of Top 10 countries |
| Task 3 | `task3_country_type_comparison.png` | Movies vs. TV Shows across Top 10 countries |
| Task 3 | `task3_country_distribution.png` | Catalog concentration (Top 10 vs. Other 75 vs. Unknown) |
| Task 4 | `task4_yearly_content_trend.png` | Line chart of titles by release year (`1925–2021`) |
| Task 4 | `task4_movie_tv_year_trend.png` | Movie vs. TV Show release-year comparison (`2000–2021`) |
| Task 4 | `task4_top_10_release_years.png` | Bar chart of Top 10 release years |
| Task 4 | `task4_release_year_summary.png` | Decade distribution & `2012–2021` Movie/TV Show heatmap |

---

## 7. Installation & How to Run

1. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```
2. **Launch Jupyter Notebook** from the project root (`INTERN/`):
   ```bash
   jupyter notebook
   ```
3. **Run the notebooks in order**:
   - `Task_1_Data_Cleaning/Task1_Netflix_Data_Cleaning.ipynb`
   - `Task_2_Content_Analysis/Task2_Netflix_Content_Type_Analysis.ipynb`
   - `Task_3_Country_Analysis/Task3_Netflix_Country_Analysis.ipynb`
   - `Task_4_Release_Year_Analysis/Task4_Netflix_Release_Year_Analysis.ipynb`

---

## 8. Conclusion

Across all four tasks, the Netflix catalog (`8,786` cleaned titles) is shown to be predominantly **Movie-based (`69.69%`)**, heavily concentrated in the **Top 10 producing countries (`75.47%`)**, and overwhelmingly composed of **modern releases (`94.02%` from `2000–2021`, peaking in `2018`)**, with a recent shift toward TV Shows overtaking Movies in `2021` releases.
