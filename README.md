# Machine Learning for Drug Discovery (QSAR)

## 1. Project Overview 

Drug discovery is a challenging and time-consuming process. Machine learning and QSAR modelling can help predict molecular properties and biological activity early, supporting faster identification of promising drug candidates.

This project applies machine learning to two drug discovery tasks. The first dataset (ESOL) focuses on regression, predicting aqueous solubility from molecular descriptors. The second dataset (BACE-1) focuses on classification, predicting inhibitor activity for a therapeutic target associated with Alzheimer's disease.

Together, these projects demonstrate a generalizable machine learning workflow applicable to multiple drug discovery tasks, highlighting the role of Medical AI in accelerating pharmaceutical research.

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
- [Limitations](#10-limitations)
- [Future Work](#11-future-work)
- [Repository Structure](#12-repository-structure)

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

Additionally, pIC50 is included in the dataset and may represent experimental activity information, which introduces a potential data leakage risk. This limitation is acknowledged when interpreting model performance.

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
Among the evaluated classification models, XGBoost (threshold = 0.3) achieved the best performance. The model demonstrated high accuracy, strong ROC-AUC, and stable cross-validation results, indicating robust prediction of BACE-1 inhibitor activity.

## 7. Model Interpretation & Validation 
Model interpretation and validation techniques are applied to better understand model performance and ensure reliability. These include feature importance analysis, PCA chemical space visualization, variance ratio assessment, cross-validation, and ROC curve evaluation.

## 8. Key Findings
- Ensemble models outperformed baseline models in both regression and classification tasks
- Random Forest demonstrated strong performance for solubility prediction in the ESOL dataset
- XGBoost achieved the best classification performance for BACE-1 inhibitor prediction
- Feature importance analysis highlighted key molecular descriptors influencing predictions
- The QSAR workflow successfully generalized across different drug discovery problems

## 9. Clinical Relevance 
BACE-1 inhibitors have been extensively explored for Alzheimer’s disease treatment by pharmaceutical companies including Merck, Eli Lilly, and Biogen. However, no BACE-1 inhibitor has received FDA approval due to lack of efficacy and safety concerns, including liver toxicity (Atabecestat) and failed Phase III trials (Verubecestat).

These challenges highlight the importance of AI-driven drug discovery approaches to better identify promising candidates and reduce late-stage clinical failures.

## 10. Limitations 
Despite excellent performance, results should be interpreted with caution. Cheminformatics datasets often contain high-dimensional descriptors and potential noise, which may lead to overly optimistic performance. Additionally, the inclusion of pIC50 as an input feature may introduce data leakage, further inflating model accuracy. External validation and removal of activity-related variables are therefore recommended to ensure more realistic and robust predictions.

## 11. Future Work
Future work may include validating the models on external datasets, removing potential data leakage features such as activity-related variables, and exploring advanced deep learning methods to improve predictive performance.

## 12. Repository Structure
- [Regression QSAR for solubility prediction](https://github.com/fabienne-mansour/drug-discovery-qsar-ml/blob/main/01_ESOL_QSAR_Workflow.ipynb)
- [Classification QSAR for BACE-1 inhibitor prediction](https://github.com/fabienne-mansour/drug-discovery-qsar-ml/blob/main/02_BACE_inhibitor_QSAR_Workflow.ipynb)
- [BACE-1 dataset](https://deepchemdata.s3-us-west-1.amazonaws.com/datasets/bace.csv) 
- ESOL dataset: Loaded directly from public URL in notebook
- [Project overview and findings](https://github.com/fabienne-mansour/drug-discovery-qsar-ml/blob/main/README.md)
  
