# Week 03 – Supervised Prediction Comparison

## Files
- `Week_03_Supervised_Prediction_Comparison.ipynb` – complete notebook with classification, regression, walkthrough reproduction, tests, plots and explanations.
- `README.md` – project and execution instructions.

## Run the notebook
1. Install Python 3.9 or newer.
2. Install dependencies:
   ```bash
   pip install numpy pandas matplotlib scikit-learn jupyter
   ```
3. Start Jupyter:
   ```bash
   jupyter notebook
   ```
4. Open `Week_03_Supervised_Prediction_Comparison.ipynb`.
5. Select **Kernel → Restart & Run All**.

## Algorithms and definitions
- Classification features: 13 numeric wine measurements; target: wine class (0, 1, or 2).
- Classification candidates: Logistic Regression, K-Nearest Neighbors (KNN), and Support Vector Machine (SVM), each with `StandardScaler` inside a pipeline.
- Model selection: validation accuracy on a development split; selected model is then evaluated on held-out test examples.
- Regression feature: `study_hours`; target: numeric `exam_score`.
- Regression candidates: Dummy Regressor, Linear Regression, and degree-2 PolynomialFeatures + Linear Regression pipeline. All are compared on the same development validation split; lowest validation RMSE is selected for held-out evaluation.

## Data provenance
- Wine classification data comes from scikit-learn's built-in `load_wine()` dataset.
- Regression data is a fictional 20-row dataset authored in the notebook.
- The miniature walkthrough data is illustrative and authored in the notebook. The exact Sheet 3 file was not available in the materials supplied here; replace the example values if your Sheet 3 has specific inputs.

## Dependencies
Python 3.9+, NumPy, pandas, Matplotlib, scikit-learn, Jupyter Notebook.

## Observations and limitations
- Classification outputs categories; regression outputs numeric quantities.
- Scaling is fitted within each training pipeline to avoid validation/test leakage.
- Dummy regression provides a baseline. Polynomial regression may overfit small samples.
- The Wine dataset and synthetic regression sample are educational only; these results should not be generalized to an unrelated real deployment.
- Boundary checks cover empty data, one row, zero/negative feature values, and duplicate rows.

## Suggested GitHub structure
```text
week-03/
├── Week_03_Supervised_Prediction_Comparison.ipynb
└── README.md
```

## GitHub upload
Create a repository (or a `week-03` folder in your existing repository), upload both files, and commit. Your repository URL is the link to submit. After uploading, open the notebook on GitHub and check that the Markdown, code, and saved outputs are visible. Run all cells in Jupyter before committing if you want the notebook to include actual output and charts.
