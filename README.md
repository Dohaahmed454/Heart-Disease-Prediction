# ❤️ Heart Disease Prediction

An end-to-end machine learning project that predicts the risk of heart disease from clinical data, using the **UCI Heart Disease dataset**.

The project walks through the full ML workflow: data preprocessing, dimensionality reduction with PCA, feature selection, supervised and unsupervised learning, hyperparameter tuning, and exporting the final model.

## 📂 Project Structure

```
Heart-Disease-Prediction/
│
├── Data/                 # dataset
├── notebooks/
│   ├── 01-data-preprocessing-ipynb.ipynb
│   ├── 02-pca-analysis-ipynb.ipynb
│   ├── 03-feature-selection-ipynb.ipynb
│   ├── 04-supervised-learning-ipynb.ipynb
│   ├── 05-unsupervised-learning-ipynb.ipynb
│   └── 06-hyperparameter-tuning-ipynb.ipynb
├── models/
│   └── final_model.pkl   # exported trained model
├── results/
│   └── evaluation_metrics.txt
└── README.md
```

## 🔧 Workflow

1. **Data Preprocessing** — cleaning, handling missing values, encoding and scaling features
2. **PCA Analysis** — reducing dimensionality and inspecting explained variance
3. **Feature Selection** — keeping the most informative clinical features
4. **Supervised Learning** — training and comparing classification models
5. **Unsupervised Learning** — clustering to explore structure in the data
6. **Hyperparameter Tuning** — optimizing the best model and exporting it

Evaluation metrics for the final model are in [`results/evaluation_metrics.txt`](results/evaluation_metrics.txt).

## 🛠️ Technologies Used

Python · Pandas · NumPy · scikit-learn · Matplotlib · Seaborn · Jupyter Notebook

## 🚀 How to Run

```bash
git clone https://github.com/Dohaahmed454/Heart-Disease-Prediction.git
cd Heart-Disease-Prediction
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook
```

Run the notebooks in order, from `01` to `06`.

To reuse the trained model:

```python
import pickle

with open("models/final_model.pkl", "rb") as f:
    model = pickle.load(f)
```

## 👩‍💻 Author

**Doha Ahmed** — Artificial Intelligence Student, Intelligent Systems & Robotics

[GitHub](https://github.com/Dohaahmed454) · [LinkedIn](https://www.linkedin.com/in/doha-ahmed-561b49294)
