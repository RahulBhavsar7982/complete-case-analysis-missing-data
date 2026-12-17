# Complete Case Analysis (CCA) for Missing Data

A hands-on Jupyter notebook that explains **Complete Case Analysis** (also called listwise deletion), the simplest way to handle missing values, and shows how to **check whether it is safe** to use on the HR Analytics job-change dataset.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-150458)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626)

---

## Overview

**Complete Case Analysis** removes every row that has a missing value in the chosen columns and keeps only the complete rows. It needs no guessing of values, but it is only safe under two conditions:

- The data is **MCAR** (Missing Completely At Random): the missing values follow no pattern, so deleted rows are no different from kept rows.
- Only a **small share of rows** is lost (a common rule of thumb is about 5%).

If these conditions fail, deleting rows can bias the data and throw away useful information. This notebook applies CCA and then tests whether the data stayed the same.

## Dataset

HR Analytics: Job Change of Data Scientists (`data_science_job.csv`): **19,158 rows and 13 columns**, describing people enrolled in a training programme and whether they are looking for a job change.

## Missing Values Found

| Column | Missing (%) |
| ------ | ----------- |
| `company_type` | 32.05 |
| `company_size` | 30.99 |
| `gender` | 23.53 |
| `major_discipline` | 14.68 |
| `training_hours` | 4.00 |
| `city_development_index` | 2.50 |
| `education_level` | 2.40 |
| `enrolled_university` | 2.01 |
| `experience` | 0.34 |

The four columns above 5% are too sparse for CCA and need imputation instead.

## What the Notebook Covers

1. **Measuring missing data:** the percentage of missing values in every column with `df.isnull().mean() * 100`.
2. **Choosing eligible columns:** a list comprehension that picks columns with missing values between 0% and 5%. These are `city_development_index`, `enrolled_university`, `education_level`, `experience` and `training_hours`.
3. **Applying CCA:** `df[cols].dropna()` and comparing the shapes before and after.
4. **Checking the numeric columns:** original (red) vs. CCA (green) histograms and density plots for `training_hours`, `city_development_index` and `experience`.
5. **Checking the categorical columns:** side-by-side category proportions for `enrolled_university` and `education_level`.

## Results

CCA kept **17,182 of 19,158 rows (89.7%)**, so about 10.3% of rows were removed.

**Category proportions before and after CCA**

| `enrolled_university` | Original | After CCA |
| --------------------- | -------- | --------- |
| no_enrollment | 72.1% | 73.5% |
| Full time course | 19.6% | 20.1% |
| Part time course | 6.3% | 6.4% |

| `education_level` | Original | After CCA |
| ----------------- | -------- | --------- |
| Graduate | 60.5% | 62.0% |
| Masters | 22.8% | 23.4% |
| High School | 10.5% | 10.7% |
| Phd | 2.2% | 2.2% |
| Primary School | 1.6% | 1.7% |

The proportions change by only about 1 to 1.5 percentage points. Together with the overlapping distribution plots, this suggests the missing values in these five columns are random, so CCA is reasonable for them.

## Key Takeaways

- Always **measure the missing percentage first**, then decide on a method.
- CCA works well for columns with **little, random missingness**.
- To verify the **MCAR** assumption, compare the data **before and after** deletion. If the distributions stay almost the same, deleting rows did no harm.
- Each column can be under 5% missing while the **combined row loss** is higher (about 10% here), so check the final size too.
- Columns with a lot of missing data (gender, company size, company type) need **imputation**, not deletion.

## Tech Stack

- Python
- NumPy
- Pandas
- Matplotlib

## Project Structure

```
.
├── Complete-Case-Analysis.ipynb   # Main notebook
├── data_science_job.csv           # Dataset
└── README.md
```

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/RahulBhavsar7982/<your-repo-name>.git
   cd <your-repo-name>
   ```

2. **Install the dependencies**
   ```bash
   pip install numpy pandas matplotlib jupyter
   ```

3. **Launch the notebook**
   ```bash
   jupyter notebook Complete-Case-Analysis.ipynb
   ```

> **Note:** Make sure `data_science_job.csv` is in the same folder as the notebook.

## Example

```python
# Columns with some, but less than 5%, missing values
cols = [var for var in df.columns
        if 0 < df[var].isnull().mean() < 0.05]

# Complete Case Analysis: keep only the rows with no missing values in those columns
new_df = df[cols].dropna()

print(df.shape, new_df.shape)   # (19158, 13) (17182, 5)
```

## Author

**Rahul Bhavsar**
B.Sc. Computer Science student | Aspiring Data Scientist
GitHub: [@RahulBhavsar7982](https://github.com/RahulBhavsar7982)

## Next Steps

- Compare the `target` column before and after CCA, and add a statistical test such as the Kolmogorov-Smirnov test
- Use `df.dropna(subset=cols)` to keep all other columns and the target for modelling
- Handle the high-missing columns with imputation (mean, median, mode, or a missing-value category)

---

If you found this useful, consider giving the repo a star.
