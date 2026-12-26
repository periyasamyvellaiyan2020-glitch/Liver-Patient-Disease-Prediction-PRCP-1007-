Liver Patient Disease Prediction (PRCP-1007)

A binary classification project that predicts whether a person is a liver patient, using age, gender and blood test results.

Dataset

Indian Liver Patient Dataset (ILPD): 583 rows, 10 features and 1 target (1 = liver patient, 2 = non-patient). After removing 13 duplicates, 570 rows remain (406 patients, 164 non-patients).

Workflow
Data understanding and exploratory data analysis
Stratified 80/20 train-test split
Preprocessing: median imputation, RobustScaler, one-hot encoding
Model training and tuning with 5-fold cross-validation
Final evaluation on the test set
Results (5-fold CV on training data)
Model	Accuracy	Patient Recall	Non-patient Recall	Macro F1
Logistic Regression	0.61	0.54	0.79	0.60
Random Forest (tuned)	0.64	0.60	0.74	0.62
LightGBM (preset settings)	0.66	0.65	0.67	0.63
CatBoost (preset settings)	0.63	0.60	0.73	0.62

Final model: Random Forest. Test set (114 rows): accuracy 0.67, macro F1 0.66, patient recall 0.57, non-patient recall 0.91.

Limitations
The model misses 35 of 81 patients in the test set. It is not suitable for clinical use.
Preprocessing was fitted on the full training set before cross-validation, so CV scores may be slightly optimistic.
Hyperparameters were selected and scored on the same folds.
The test set was viewed in an earlier run, before the data loading was corrected.
Some rows have Direct Bilirubin higher than Total Bilirubin.
How to Run
bash
pip install -r requirements.txt
jupyter notebook MODEL.ipynb

Place Indian Liver Patient Dataset (ILPD).csv in the same folder as the notebook.
