# Water Potability Prediction

A machine-learning project that predicts whether a water sample is **potable (safe to drink = 1)** or **non-potable (0)** from nine chemical and physical measurements. The notebook walks through the full workflow: data inspection, cleaning, visualisation, leak-free preprocessing, model training, evaluation, and a sample prediction.

>  **Disclaimer:** This is an educational project. Its predictions are statistical guesses and must **never** be used to decide whether real drinking water is safe. Only accredited laboratory testing can do that.

---

## 📌 Table of Contents

- [Dataset](#-dataset)
- [Workflow](#-workflow)
- [Models Used](#-models-used)
- [Results](#-results)
- [Key Observations](#-key-observations)
- [Project Structure](#-project-structure)
- [How to Run](#-how-to-run)
- [Limitations](#-limitations)
- [Future Improvements](#-future-improvements)
- [Tech Stack](#-tech-stack)

---

## 📊 Dataset

The dataset (`water_potability.csv`) contains **3,276 water samples** and **10 columns**.

| Feature | Description |
|---|---|
| `ph` | Acidity / alkalinity of the water |
| `Hardness` | Calcium and magnesium content |
| `Solids` | Total dissolved solids |
| `Chloramines` | Chloramine disinfectant level |
| `Sulfate` | Dissolved sulfate |
| `Conductivity` | Electrical conductivity |
| `Organic_carbon` | Total organic carbon |
| `Trihalomethanes` | Disinfection by-products |
| `Turbidity` | Cloudiness of the water |
| `Potability` | **Target**: 1 = potable, 0 = not potable |

**Data quality facts found in the notebook**

- **Missing values:** `ph` (14.99%), `Sulfate` (23.84%), `Trihalomethanes` (4.95%)
- **Duplicate rows:** 0
- **Class balance:** 1,998 non-potable (60.99%) vs 1,278 potable (39.01%), so the classes are moderately imbalanced

> The CSV is not bundled in this repository. Download the public *Water Potability* dataset (e.g. from Kaggle) and place `water_potability.csv` next to the notebook.

---

## 🔄 Workflow

1. **Import libraries** and set a fixed random seed (`42`) for reproducibility.
2. **Load and clean data:** check shape, types, missing values, duplicates and class counts. Remove duplicate rows and flag impossible values (pH outside 0–14, negatives) as missing.
3. **Visualise:** class balance, missing values, feature histograms, boxplots by potability, and a correlation heatmap.
4. **Split:** 80% train / 20% test (2,620 / 656 rows), **stratified** so both sets keep the 61/39 class ratio.
5. **Build pipelines:** median imputation, then standard scaling, then the model. The imputer and scaler are fitted on the training data only, so **no test data leaks into preprocessing**.
6. **Train and evaluate:** accuracy, precision, recall, F1, confusion matrices and a classification report.
7. **Interpret:** feature importance for the tree-based models and coefficients for Logistic Regression.
8. **Predict:** run a sample water reading through the best model.

---

## 🤖 Models Used

| Model | Key settings |
|---|---|
| Logistic Regression | `max_iter=2000`, `class_weight="balanced"` |
| K-Nearest Neighbors | `n_neighbors=5` |
| Decision Tree | `max_depth=5`, `class_weight="balanced"` |
| Random Forest | `n_estimators=100`, `min_samples_leaf=3`, `class_weight="balanced"` |

---

## 📈 Results

Test-set performance (656 samples). Precision, recall and F1 are for the **potable (1)** class.

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| **Random Forest** | **0.666** | **0.616** | 0.383 | **0.472** |
| Logistic Regression | 0.524 | 0.415 | **0.531** | 0.466 |
| KNN | 0.614 | 0.509 | 0.320 | 0.393 |
| Decision Tree | 0.628 | 0.548 | 0.270 | 0.361 |

**Best model by F1: Random Forest**

| Class | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| Non-potable (0) | 0.68 | 0.85 | 0.76 | 400 |
| Potable (1) | 0.62 | 0.38 | 0.47 | 256 |

**Sample prediction:** a test reading (`ph=7.1`, `Hardness=190`, `Solids=20000`, `Chloramines=7.0`, `Sulfate=330`, `Conductivity=420`, `Organic_carbon=14`, `Trihalomethanes=66`, `Turbidity=3.9`) was classified as **NOT POTABLE** with P(potable) = 0.27.

---

## 🔍 Key Observations

- **Weak signal in the data.** Every feature has a near-zero correlation with `Potability`; the strongest is `Solids` at only 0.034. No single measurement separates safe from unsafe water in this dataset.
- **Modest accuracy is expected.** Always predicting "non-potable" would already score about 61% accuracy. The best model reaches 66.6%, only a small improvement.
- **Accuracy is misleading here.** Because of the class imbalance, precision, recall and F1 give a more honest picture than accuracy alone.
- **Precision/recall trade-off.** Random Forest has the best precision and F1 but misses most potable samples (recall 0.38). Logistic Regression catches more potable samples (recall 0.53) but is less accurate overall (0.524).
- **Model scores are close.** With a single train/test split, the differences between models are small and could shift with a different random seed.

---

## 📁 Project Structure

```
Water_Potability/
├── water_potability.ipynb    # Main notebook (full analysis and models)
├── water_potability.csv      # Dataset (download separately, see above)
└── README.md                 # Project documentation
```

---

## 🚀 How to Run

### Option 1: Google Colab

1. Open [Google Colab](https://colab.research.google.com/) and choose **File → Upload notebook** to upload `water_potability.ipynb`.
2. Upload `water_potability.csv` using the folder icon in the left sidebar.
3. Run all cells (**Runtime → Run all**).

### Option 2: Run locally

```bash
# 1. Clone the repository
git clone https://github.com/Gajendra-Choudhary9/Water_Potability.git
cd Water_Potability

# 2. Install dependencies
pip install numpy pandas matplotlib seaborn scikit-learn joblib jupyter

# 3. Add water_potability.csv to this folder, then launch the notebook
jupyter notebook water_potability.ipynb
```

---

## ⚠️ Limitations

- **Unknown data origin.** It is not documented how, where or when the samples were collected, or how the potability label was assigned. The labels may not reflect real health standards.
- **Missing contaminants.** The dataset has no bacteria (e.g. *E. coli*), heavy metals (lead, arsenic), pesticides or other contaminants that can make water unsafe by themselves.
- **Imputation adds noise.** About 24% of `Sulfate` and 15% of `ph` values were filled with the training median.
- **Costly errors.** A false "potable" prediction is far more dangerous than a false "non-potable" one. Recall on the non-potable class would matter most in any real use.
- **Single split, untuned models.** Results come from one train/test split, and the models use fixed hyper-parameters rather than a tuned search.
- **Not a safety tool.** These models are learning exercises, not lab-grade safety proof.

---

## 🔮 Future Improvements

- Tune hyper-parameters with cross-validation (e.g. `GridSearchCV`).
- Use cross-validated scores instead of a single split for more reliable comparisons.
- Adjust the decision threshold to trade precision against recall.
- Try gradient boosting models (XGBoost, LightGBM) and class-imbalance techniques such as SMOTE.
- Save the best pipeline with `joblib` and build a small prediction app.

---

## 🛠 Tech Stack

- **Python 3**
- **pandas, NumPy:** data handling
- **Matplotlib, Seaborn:** visualisation
- **scikit-learn:** pipelines, models and metrics
- **joblib:** model persistence
- **Jupyter / Google Colab:** development environment

---
