# Machine Learning for Drug Discovery (QSAR)

## 1. Project Overview 

Drug discovery is a challenging and time-consuming process. Machine learning and QSAR modelling can help predict molecular properties and biological activity early, supporting faster identification of promising drug candidates.

This project applies machine learning to two drug discovery tasks. The first dataset (ESOL) focuses on regression, predicting aqueous solubility from molecular descriptors. The second dataset (BACE-1) focuses on classification, predicting inhibitor activity for a therapeutic target associated with Alzheimer's disease.

Together, these projects helped me explore how the same overall QSAR workflow can be adapted to different problems, but also how much preprocessing, feature choice and validation can change the way model performance is interpreted. The BACE-1 analysis became especially important in this respect, because revisiting the initial results changed both the modelling workflow and the conclusions I drew from it.

**Tools:** Python, pandas, NumPy, scikit-learn, XGBoost, RDKit, Matplotlib, Jupyter Notebook.

## Table of Contents

- [Project Overview](#1-project-overview)
- [Datasets](#2-datasets)
  - [ESOL: Solubility Prediction](#21-esol-solubility-prediction)
  - [BACE-1: Activity Prediction](#22-bace-1-activity-prediction)
- [Feature Engineering](#3-feature-engineering)
- [QSAR Workflow](#4-qsar-workflow)
- [Models Evaluated](#5-models-evaluated)
- [Results Summary](#6-results-summary)
- [Model Interpretation & Validation](#7-model-interpretation--validation)
- [Key Findings](#8-key-findings)
- [Clinical Perspective](#9-clinical-perspective)
- [References](#10-references)
- [Limitations](#11-limitations)
- [Future Work](#12-future-work)
- [Repository Structure](#13-repository-structure)

## 2. Datasets

### 2.1 ESOL: Solubility Prediction 

The ESOL dataset is used to build a **regression QSAR model** for predicting aqueous solubility (logS), an important property in drug discovery that influences absorption and bioavailability.

Molecular descriptors are generated using RDKit, focusing on physicochemical features including LogP, molecular weight (MolWt), topological polar surface area (TPSA), hydrogen bond donors (HBD), hydrogen bond acceptors (HBA), and rotatable bonds (RotB), which are commonly used to evaluate drug-like properties.

**Dataset:** [ESOL dataset](https://raw.githubusercontent.com/deepchem/deepchem/master/datasets/delaney-processed.csv)

### 2.2 BACE-1: Activity Prediction 

The BACE-1 dataset is used to develop a **classification QSAR model** to predict inhibitor activity (active vs inactive) for a therapeutic target associated with Alzheimer's disease.

This dataset contains high-dimensional molecular descriptors, introducing complexity and potential noise. Feature selection techniques were applied to improve model performance. The target variable distribution is relatively balanced, making the dataset suitable for classification modelling.

**Dataset:** [BACE-1 dataset (DeepChem)](https://deepchemdata.s3-us-west-1.amazonaws.com/datasets/bace.csv) 

**Running the BACE-1 notebook**

The dataset is not included in this repository. Download `bace.csv` from the DeepChem dataset link above, create a `data` folder in the repository root, and save the downloaded file as `data/bace.csv`.

The notebook loads the dataset using the relative path `data/bace.csv`.

## 3. Feature Engineering 

### 3.1 ESOL 

For the ESOL dataset, molecular descriptors are generated using RDKit to capture physicochemical properties relevant to aqueous solubility. These descriptors provide structured numerical features that enable machine learning models to predict solubility based on molecular characteristics.

### 3.2 BACE-1

The BACE-1 dataset contains a high number of molecular descriptors, which may introduce noise and redundancy. Low-variance features are removed to reduce the descriptor space before modelling.

In the initial analysis, pIC50 was also included as an input feature. Feature importance later showed that it was the most influential predictor. Because pIC50 contains experimental activity information closely related to the classification target, I revisited the workflow and removed it from the feature matrix before repeating the analysis.

I also revisited the Logistic Regression baseline using feature scaling, which I had not applied in the initial analysis.

## 4. QSAR Workflow

A structured QSAR workflow is applied across both datasets, including data preparation, train-test splitting, feature selection, model comparison, interpretation and validation.

The BACE-1 analysis also includes a revised modelling stage. After the initial results raised questions about pIC50 and preprocessing, I revisited the feature matrix and Logistic Regression baseline before repeating the model comparison using the corrected workflow.

## 5. Models Evaluated 

### 5.1 ESOL: Regression 

Multiple regression models are evaluated for predicting aqueous solubility, including Linear Regression as a baseline model, and Random Forest and Gradient Boosting as non-linear ensemble methods to capture complex relationships between molecular descriptors and solubility.

### 5.2 BACE-1: Classification

Multiple classification models are evaluated for predicting BACE-1 inhibitor activity. Logistic Regression is used as a baseline model, while Random Forest and XGBoost are applied as ensemble methods to capture more complex relationships within the high-dimensional descriptor space.

The Logistic Regression baseline is later revisited using feature scaling after the initial analysis showed very poor performance.

## 6. Results Summary 

### 6.1 ESOL Results

Among the evaluated regression models, Random Forest achieved the best predictive performance. Feature importance analysis showed LogP as the most important descriptor, followed by molecular weight and polarity-related features, supporting the relevance of physicochemical properties in solubility prediction.

### 6.2 BACE-1 Results

The revised BACE-1 workflow produced a different picture from the initial analysis.

After removing pIC50 and scaling the molecular descriptors for Logistic Regression, the revised Logistic Regression baseline achieved 89.8% accuracy and a ROC-AUC of 0.949.

Random Forest achieved 92.7% accuracy with a ROC-AUC of 0.980, while XGBoost remained the strongest model with 99.0% accuracy and a ROC-AUC of 0.9999.

Five-fold cross-validation of the revised XGBoost workflow produced a mean ROC-AUC of 0.973 with a standard deviation of 0.055. Four folds achieved a ROC-AUC of 1.0, while one fold was lower at 0.863, showing that performance was generally strong but could still vary across different data splits.

## 7. Model Interpretation & Validation

Model interpretation and validation were used across both QSAR tasks to look beyond the headline performance metrics.

For ESOL, feature importance highlighted LogP, molecular weight and polarity-related descriptors as important contributors to solubility prediction. PCA was used to explore the molecular descriptor space, while cross-validation was used to assess model stability.

For BACE-1, the interpretation stage became especially important because the initial results raised questions about both preprocessing and feature choice. Feature importance highlighted pIC50 as a potential leakage source, which led to a revised modelling workflow. PCA, threshold exploration, cross-validation and ROC analysis were then used to examine the corrected models more closely.

Across both projects, these steps helped me understand that model performance is only one part of the analysis. How the result was produced, how stable it is, and what the model may be learning are just as important.

## 8. Key Findings

- Random Forest performed strongly for solubility prediction in the ESOL dataset.
- Revisiting the BACE-1 workflow substantially improved the Logistic Regression baseline.
- Removing pIC50 reduced the performance of Random Forest and XGBoost, but both models remained strong.
- XGBoost remained the best-performing BACE-1 classifier after the revised analysis.
- PCA showed substantial overlap between active and inactive compounds in the first two principal components despite strong classification performance.
- Threshold exploration showed how increasing recall for active compounds could also increase false positives.
- The project showed me that both unusually weak and unusually strong model results can be worth questioning.
- The same overall QSAR workflow could be adapted to regression and classification, but preprocessing and validation choices needed to change with the problem.
 
## 9. Clinical Perspective

### From QSAR Prediction to Experimental Drug Discovery

The two notebooks in this project explore different parts of early drug discovery. ESOL focuses on predicting aqueous solubility, while BACE-1 focuses on predicting molecular activity.

### ESOL: Why Solubility Matters

Aqueous solubility is an important property in drug development because poorly soluble compounds can be more difficult to formulate and may have limited exposure in the body.

Predicting solubility using molecular descriptors can therefore help prioritise compounds earlier in the drug discovery process before more expensive experimental testing.

### BACE-1: When Molecular Activity Meets Difficult Biology

BACE-1 became an important target in Alzheimer’s disease because of its role in the production of amyloid-beta peptides. This led to extensive medicinal chemistry efforts and the development of several potent BACE-1 inhibitors.

However, strong molecular activity did not translate into successful treatment.

This is an important distinction when interpreting the revised BACE-1 classification results in this project. The model can help answer:

> Does this molecular descriptor profile resemble compounds labelled as active BACE-1 inhibitors?

It cannot answer:

> Will inhibiting BACE-1 safely improve Alzheimer’s disease in patients?

Verubecestat provides a useful real-world example. It was a potent BACE-1 inhibitor developed by Merck and progressed into Phase III clinical trials. In the EPOCH trial in patients with mild-to-moderate Alzheimer’s disease, verubecestat reduced amyloid-related biomarkers but did not improve cognitive or functional outcomes.

This shows the difference between molecular activity, target engagement, and clinical benefit.

The clinical experience with BACE-1 inhibitors highlights an important limitation of computational drug discovery. A QSAR model may identify molecular features associated with biological activity, but predicted activity does not guarantee therapeutic efficacy.

Successful translation from an active molecule to a medicine also depends on target biology, selectivity, pharmacokinetics, safety, and ultimately demonstrated benefit in patients.

Computational models therefore provide tools for prioritising hypotheses rather than substitutes for experimental and clinical validation.

This project focuses on predicting molecular properties and activity. Project 4 extends this question further by exploring whether generative AI can propose new BACE-1 inhibitor-like molecules. Together, both projects highlight the same broader lesson:

> **Computational success is only the beginning of drug discovery.**

## 10. References

### Clinical Drug Discovery

- Coimbra, J. R., Resende, R., Custódio, J. B. A., Salvador, J. A. R., & Santos, A. E. (2024). *BACE1 Inhibitors for Alzheimer's Disease: Current Challenges and Future Perspectives.* Journal of Alzheimer's Disease, 101(S1), S53–S78. https://pubmed.ncbi.nlm.nih.gov/38943390/ 

- Egan, M. F., Kost, J., Tariot, P. N., et al. (2018). *Randomized Trial of Verubecestat for Mild-to-Moderate Alzheimer's Disease.* New England Journal of Medicine, 378(18), 1691–1703. https://doi.org/10.1056/NEJMoa1706441

## 11. Limitations

Despite the strong revised BACE-1 results, there are still important limitations to consider.

The BACE-1 models were evaluated using a random train-test split, which may allow chemically similar compounds to appear in both the training and test sets. This could make performance look stronger than it would be on structurally different molecules.

The revised XGBoost model also showed some variation across cross-validation folds, with one ROC-AUC score lower than the others. This suggests that performance was generally strong but not equally stable across every split.

The 0.3 classification threshold was explored using the test set, so it should be treated as exploratory rather than as a formally optimised or validated threshold.

External validation would therefore be important before drawing conclusions about how well the model would perform beyond this dataset.

The source dataset also contained metadata and identifier-like variables that warrant further investigation. The `Model` column was excluded before creating the stratified random split without examining whether it represented a predefined dataset partition, while the numerical `canvasUID` column remained in the feature matrix. Because `canvasUID` appears to be identifier-like rather than a molecular descriptor, its possible influence on model performance was not assessed.

## 12. Future Work

Future work could include validating the BACE-1 models on an independent external dataset and using scaffold-based splitting to test performance on structurally different molecules.

A follow-up analysis could explicitly exclude identifier-like variables such as `canvasUID`, investigate the meaning of the source `Model` metadata, and repeat the model comparison using the revised molecular feature set.

For future threshold selection, a separate validation set could be used rather than exploring the threshold on the test set.

## 13. Repository Structure

- [Regression QSAR for solubility prediction](https://github.com/fabienne-mansour/drug-discovery-qsar-ml/blob/main/01_ESOL_QSAR_Workflow.ipynb)
- [Classification QSAR for BACE-1 inhibitor prediction](https://github.com/fabienne-mansour/drug-discovery-qsar-ml/blob/main/02_BACE_inhibitor_QSAR_Workflow.ipynb)
- [BACE-1 dataset](https://deepchemdata.s3-us-west-1.amazonaws.com/datasets/bace.csv) 
- ESOL dataset: Loaded directly from public URL in notebook
- [Project overview and findings](https://github.com/fabienne-mansour/drug-discovery-qsar-ml/blob/main/README.md)

## Disclaimer

This project was developed for educational and research purposes as part of a medical AI portfolio. The models were evaluated using public research datasets and have not been experimentally or clinically validated for drug discovery or therapeutic development.

The results should not be interpreted as medical advice or as evidence that any predicted molecular property, BACE-1 activity, or compound would be safe, effective, or suitable for clinical use.
  
## Copyright

© 2026 Fabienne Mansour. All rights reserved.

This repository is shared publicly for portfolio, educational and research demonstration purposes. No permission is granted to reproduce, redistribute, or create derivative works from the code, notebooks, figures, or written content without prior permission.
