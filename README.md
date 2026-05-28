# 🏎️ Multivariate Analysis of F1 Race Strategy Data

A multivariate statistical analysis project applying **PCA**, **Factor Analysis**, **LDA**, and **CCA** to Formula 1 lap-by-lap race data from the 2022–2025 seasons.

---

## 📌 Project Overview

This project explores the underlying statistical structure of F1 race strategy using classic multivariate techniques. The goal is to uncover hidden patterns in tyre behaviour, race pace, and driver positioning — and to understand how these dimensions relate to each other.

The analysis focuses on the **Top 10 drivers** from the **2024 F1 Championship standings**, using dry-weather lap data filtered from a multi-season dataset.

---

## 📂 Dataset

| Property | Details |
|---|---|
| **Source** | `f1strategydataset.csv` (stored in Google Drive) |
| **Seasons Covered** | 2022, 2023, 2024, 2025 |
| **Filtered Scope** | 2024 season only · Top 10 drivers · Dry compounds (SOFT, MEDIUM, HARD) |
| **Final Dataset Size** | ~12,642 rows × 15 features |

### Features

| Feature | Description |
|---|---|
| `Driver` | Driver abbreviation (e.g., VER, NOR, LEC) |
| `LapNumber` | Lap number within the race |
| `Compound` | Tyre compound (SOFT / MEDIUM / HARD) |
| `Stint` | Stint number |
| `TyreLife` | Age of tyre in laps |
| `Position` | Track position at end of lap |
| `LapTime (s)` | Lap time in seconds |
| `Race` | Grand Prix name |
| `LapTimeDelta` | Change in lap time from previous lap |
| `CumulativeDegradation` | Cumulative tyre degradation |
| `PitStop` | Binary: pit stop occurred this lap |
| `PitNextLap` | Binary: pit stop planned for next lap |
| `RaceProgress` | Normalised race completion (0–1) |
| `NormalizedTyreLife` | Tyre life normalised per stint |
| `PositionChange` | Change in position from race start |

---

## 🔬 Methodology

### 1. Data Preprocessing
- Loaded and filtered the dataset to the **2024 season** and **top 10 drivers**
- Removed **wet-weather laps** (WET / INTERMEDIATE compounds)
- Applied **Z-score outlier removal** (±3σ threshold on continuous features)
- Encoded categorical variables (`Compound`, `Driver`) using `LabelEncoder`
- Standardised all continuous features using `StandardScaler`

### 2. Principal Component Analysis (PCA)
- Applied to all 10 continuous features
- Scree plot and cumulative variance analysis used to determine optimal components
- PCA scores visualised to examine variance structure

### 3. Factor Analysis (FA)
- **KMO** and **Bartlett's Test of Sphericity** used to validate factorability
- **Varimax rotation** applied for interpretability
- 4 latent factors extracted and visualised as a heatmap of loadings

### 4. Linear Discriminant Analysis (LDA)
- Target variable: **Tyre Compound** (SOFT / MEDIUM / HARD)
- 2 discriminant components extracted (LD1: 95.45% variance, LD2: 4.55%)
- Scatter plot produced showing class separation across compounds

### 5. Canonical Correlation Analysis (CCA)
- Two feature sets defined:
  - **Set 1 (Tyre Wear & Race Progress):** `LapNumber`, `Stint`, `TyreLife`, `CumulativeDegradation`, `RaceProgress`, `NormalizedTyreLife`
  - **Set 2 (Track Performance):** `LapTime (s)`, `LapTimeDelta`, `Position`, `PositionChange`
- 2 canonical component pairs extracted
- Canonical correlations: **CC1 = 0.556**, **CC2 = 0.401**
- Canonical loadings visualised with a bar chart

---

## 📊 Results Summary

| Method | Key Finding |
|---|---|
| **PCA** | Dominant variance captured in the first few components; tyre life and race progress strongly correlated |
| **Factor Analysis** | 4 latent factors identified via Varimax rotation, separating wear, pace, position, and degradation signals |
| **LDA** | LD1 explains 95.45% of between-class variance; compounds are well-separated in discriminant space |
| **CCA** | Moderate canonical correlation (0.556) between tyre wear/progress and performance metrics |

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python 3 | Core programming language |
| Google Colab | Development environment |
| `pandas`, `numpy` | Data manipulation |
| `scikit-learn` | PCA, LDA, CCA, preprocessing |
| `factoranalyzer` | Factor analysis & KMO/Bartlett tests |
| `matplotlib`, `seaborn` | Visualisation |

---

## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn scikit-learn factoranalyzer
```

### Running the Notebook
1. Upload `f1strategydataset.csv` to your Google Drive at:  
   `My Drive/Multivariate project data/f1strategydataset.csv`
2. Open `Multivariate_Mini_Project.ipynb` in Google Colab
3. Mount your Google Drive when prompted
4. Run all cells sequentially

---

## 👥 Drivers Analysed (2024 Top 10)

`VER` · `NOR` · `LEC` · `PIA` · `SAI` · `RUS` · `HAM` · `PER` · `ALO` · `GAS`

---

## 📁 Project Structure

```
.
├── Multivariate_Mini_Project.ipynb   # Main analysis notebook
└── README.md                         # Project documentation
```

---

## 📄 License

This project is for academic and educational purposes.
