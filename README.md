# Machine Learning for Drug Discovery (QSAR)

## 1. Project Overview 

Drug discovery is a challenging and time-consuming process. Machine learning and QSAR modelling can help predict molecular properties and biological activity early, supporting faster identification of promising drug candidates.

This project applies machine learning to two drug discovery tasks. The first dataset (ESOL) focuses on regression, predicting aqueous solubility from molecular descriptors. The second dataset (BACE-1) focuses on classification, predicting inhibitor activity for a therapeutic target associated with Alzheimer's disease.

Together, these projects demonstrate how a structured machine learning workflow can be applied to different drug discovery tasks, highlighting the role of Medical AI in supporting pharmaceutical research.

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

## 3. Feature Engineering 

### 3.1 ESOL 
For the ESOL dataset, molecular descriptors are generated using RDKit to capture physicochemical properties relevant to aqueous solubility. These descriptors provide structured numerical features that enable machine learning models to predict solubility based on molecular characteristics.

### 3.2 BACE-1
The BACE-1 dataset contains a high number of molecular descriptors, which may introduce noise and redundancy. To address this, low-variance features are removed to retain informative descriptors and improve model performance.

Additionally, pIC50 is included in the dataset and represents experimental activity information, which introduces a potential data leakage risk. This limitation is acknowledged when interpreting model performance.

## 4. QSAR Workflow

A structured QSAR workflow is applied to both datasets to ensure consistency and reproducibility. This includes data preparation, train-test splitting, model development, model comparison, model interpretation, and validation to evaluate performance and robustness.

## 5. Models Evaluated 

### 5.1 ESOL: Regression 
Multiple regression models are evaluated for predicting aqueous solubility, including Linear Regression as a baseline model, and Random Forest and Gradient Boosting as non-linear ensemble methods to capture complex relationships between molecular descriptors and solubility.

### 5.2 BACE-1: Classification 
Multiple classification models are evaluated for predicting BACE-1 inhibitor activity. Logistic Regression is used as a baseline model, while Random Forest and XGBoost are applied as ensemble methods to capture complex relationships within the high-dimensional descriptor space.

## 6. Results Summary 

### 6.1 ESOL Results
Among the evaluated regression models, Random Forest achieved the best predictive performance. Feature importance analysis showed LogP as the most important descriptor, followed by molecular weight and polarity-related features, supporting the relevance of physicochemical properties in solubility prediction.

### 6.2 BACE-1 Results
Among the evaluated classification models, XGBoost achieved the strongest performance in this experiment. The model showed high accuracy, strong ROC-AUC, and stable cross-validation results, although these findings should be interpreted cautiously because pIC50 was included as an input feature and may introduce data leakage.

## 7. Model Interpretation & Validation 
Model interpretation and validation techniques are applied to better understand model performance and ensure reliability. These include feature importance analysis, PCA chemical space visualization, variance ratio assessment, cross-validation, and ROC curve evaluation.

## 8. Key Findings
- Ensemble models outperformed baseline models in both regression and classification tasks
- Random Forest demonstrated strong performance for solubility prediction in the ESOL dataset
- XGBoost achieved the best classification performance for BACE-1 inhibitor prediction
- Feature importance analysis highlighted key molecular descriptors influencing predictions
- The same structured QSAR workflow could be adapted to both regression and classification tasks in drug discovery
 

## 9. Clinical Perspective

### From QSAR Prediction to Experimental Drug Discovery

The two notebooks in this project explore different parts of early drug discovery. ESOL focuses on predicting aqueous solubility, while BACE-1 focuses on predicting molecular activity.

### ESOL: Why Solubility Matters

Aqueous solubility is an important property in drug development because poorly soluble compounds can be more difficult to formulate and may have limited exposure in the body.

Predicting solubility using molecular descriptors can therefore help prioritise compounds earlier in the drug discovery process before more expensive experimental testing.

### BACE-1: When Molecular Activity Meets Difficult Biology

BACE-1 became an important target in Alzheimer’s disease because of its role in the production of amyloid-beta peptides. This led to extensive medicinal chemistry efforts and the development of several potent BACE-1 inhibitors.

However, strong molecular activity did not translate into successful treatment.

This is an important distinction when interpreting the BACE-1 classification model in this project. The model can help answer:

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
Despite strong model performance, the results should be interpreted with caution. Cheminformatics datasets often contain high-dimensional descriptors and potential noise, which may lead to overly optimistic performance. Additionally, the inclusion of pIC50 as an input feature may introduce data leakage, further inflating model accuracy. External validation and removal of activity-related variables are therefore recommended to ensure more realistic and robust predictions.

## 12. Future Work
Future work may include validating the models on external datasets, removing potential data leakage features such as activity-related variables, and comparing additional modelling approaches after establishing a more reliable evaluation pipeline.

## 13. Repository Structure
- [Regression QSAR for solubility prediction](https://github.com/fabienne-mansour/drug-discovery-qsar-ml/blob/main/01_ESOL_QSAR_Workflow.ipynb)
- [Classification QSAR for BACE-1 inhibitor prediction](https://github.com/fabienne-mansour/drug-discovery-qsar-ml/blob/main/02_BACE_inhibitor_QSAR_Workflow.ipynb)
- [BACE-1 dataset](https://deepchemdata.s3-us-west-1.amazonaws.com/datasets/bace.csv) 
- ESOL dataset: Loaded directly from public URL in notebook
- [Project overview and findings](https://github.com/fabienne-mansour/drug-discovery-qsar-ml/blob/main/README.md)
  
## Copyright

© 2026 Fabienne Mansour. All rights reserved.

This repository is shared publicly for portfolio, educational and research demonstration purposes. No permission is granted to reproduce, redistribute, or create derivative works from the code, notebooks, figures, or written content without prior permission.
