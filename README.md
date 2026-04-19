# 🏥 Medibuddy Insurance Data Analysis

A data analysis project exploring health insurance claim patterns using Medibuddy's insurance records. The notebook investigates how factors like age, gender, BMI, smoking status, region, and number of dependents influence insurance charges in India (INR).

---

## 📁 Dataset

The analysis uses an Excel file with two sheets that are merged on `Policy no.`:

- **Sheet 1** — Policyholder demographics (age, sex, BMI, children, smoker status, region)
- **Sheet 2** — Claim/charge records

**File:** `Medibuddy Insurance Data Record with both sheets.xlsx`

The two sheets are merged using an inner join on `Policy no.` and saved as a combined CSV for further analysis.

---

## 📊 Analysis Overview

The notebook covers the following analyses:

### 1. Data Preparation
- Loading and merging two Excel sheets on policy number
- Exporting the merged dataset to CSV
- Feature engineering: Age Range categorization and BMI categorization

### 2. Exploratory Data Analysis (EDA)

| Analysis | Chart Type |
|---|---|
| Average charges by gender | Bar plot |
| Charges by region | Bar plot |
| Charges by age range | Line plot |
| BMI vs. charges (by sex) | Scatter plot |
| Smokers vs. non-smokers charges | Box plot |
| Distribution of claimed amounts | Histogram with KDE |
| Number of dependents vs. claims | Bar plot |
| BMI category vs. claimed amount | Scatter + Box plot |

### 3. Feature Engineering
- **Age Range buckets:** `<20`, `20–40`, `40–60`, `>60`
- **BMI Categories:** `Underweight` (<18.5), `Normal Weight` (18.5–24.9), `Overweight` (25–29.9), `Obese` (≥30)

---

## 🛠️ Tech Stack

- **Python 3**
- **pandas** — data loading, merging, transformation
- **matplotlib** — base visualizations
- **seaborn** — statistical plots
- **Google Colab** — notebook environment

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install pandas matplotlib seaborn openpyxl
```

### Running the Notebook

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/medibuddy-insurance-analysis.git
   cd medibuddy-insurance-analysis
   ```

2. Open the notebook in Google Colab or Jupyter:
   ```bash
   jupyter notebook Medibuddy_Report.ipynb
   ```

3. Upload the Excel file when prompted (`Medibuddy Insurance Data Record with both sheets.xlsx`).

4. Run all cells in order.

---

## 📂 Project Structure

```
medibuddy-insurance-analysis/
│
├── Medibuddy_Report.ipynb                                        # Main analysis notebook
├── Medibuddy Insurance Data Record with both sheets.xlsx         # Source data (not tracked in git)
├── Merged_Medibuddy Insurance Data Record with both sheets.csv   # Generated merged dataset
└── README.md
```

> **Note:** The raw Excel and CSV data files should be added to `.gitignore` if they contain sensitive information.

---

## 📌 Key Variables

| Column | Description |
|---|---|
| `Policy no.` | Unique policy identifier |
| `age` | Age of the policyholder |
| `sex` | Gender of the policyholder |
| `bmi` | Body Mass Index |
| `children_x` | Number of dependents |
| `smoker_x` | Smoking status (yes/no) |
| `region_x` | Geographic region |
| `charges in INR` | Insurance claim amount in Indian Rupees |

---

## 📄 License

This project is for educational and analytical purposes. Please ensure compliance with data privacy regulations before sharing or publishing any insurance data.
