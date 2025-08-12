# ❤️ Heart Disease Prediction – Decision Tree & Random Forest

This project applies **Decision Tree** and **Random Forest** classifiers to predict the presence of heart disease based on patient medical attributes.  
It demonstrates model training, visualization, overfitting control, feature importance analysis, and cross-validation.

---

## 📂 Dataset
- **Name:** Heart Disease UCI Dataset
- **Source:** [Heart Disease UCI Dataset – Kaggle](https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset)
- **Shape:** 303 rows × 14 columns
- **Target Variable:** `target`  
  - `1` → Disease Present  
  - `0` → No Disease
---

## 🔄 Workflow (Brief)
1. **Data Preparation** – Loaded dataset, separated features & target.
2. **Train/Test Split** – 80/20 split with stratification.
3. **Decision Tree Classifier** – Trained default and depth-limited trees.
4. **Tree Visualization** – Plotted the decision tree for interpretability.
5. **Overfitting Control** – Used `max_depth` to reduce complexity.
6. **Random Forest Classifier** – Compared accuracy to single decision tree.
7. **Feature Importances** – Identified key health metrics influencing predictions.
8. **Cross-Validation** – Checked stability across multiple data splits.

---

## 📊 Results
| Model                          | Accuracy |
|--------------------------------|----------|
| Decision Tree (default)        | **0.985** |
| Decision Tree (max_depth=4)    | **0.839** |
| Random Forest (100 estimators) | **1.000** |

- **Random Forest** achieved perfect accuracy on the test set but may risk overfitting.
- Limiting tree depth reduced overfitting in the Decision Tree but slightly lowered accuracy.

---

## 📈 Cross-Validation Performance (Random Forest)
- **Scores:** `[1.000, 1.000, 1.000, 1.000, 0.985]`
- **Mean CV Accuracy:** **0.997**

This shows that the Random Forest model performs consistently well across different splits of the dataset.

---

## 📈 Visualizations
- **Decision Tree Diagram** – Shows classification splits at each node.
- **Feature Importance Plot** – Highlights most influential health features.
- **Cross-validation scores** – Demonstrated model stability.

---

## 🛠 Libraries Used
- `pandas`, `numpy`
- `matplotlib`, `seaborn`
- `scikit-learn`