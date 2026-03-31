# Machine Learning for Drug Discovery (QSAR)

## 1. Project Overview 

Drug discovery is a challenging and time-consuming process. Machine learning and QSAR modelling can help predict molecular properties and biological activity early, supporting faster identification of promising drug candidates.

This project applies machine learning to two drug discovery tasks. The first dataset (ESOL) focuses on regression, predicting aqueous solubility from molecular descriptors. The second dataset (BACE-1) focuses on classification, predicting inhibitor activity for a therapeutic target associated with Alzheimer's disease.

Together, these projects demonstrate a generalizable machine learning workflow applicable to multiple drug discovery tasks, highlighting the role of Medical AI in accelerating pharmaceutical research.

## 2. Datasets

### 2.1 ESOL: Solubility Prediction 
The ESOL dataset is used to build a **regression QSAR model** for predicting aqueous solubility (logS), an important property in drug discovery that influences absorption and bioavailability.

Molecular descriptors are generated using RDKit, focusing on physicochemical features including LogP, molecular weight (MolWt), topological polar surface area (TPSA), hydrogen bond donors (HBD), hydrogen bond acceptors (HBA), and rotatable bonds (RotB), which are commonly used to evaluate drug-like properties.

### 2.2 BACE-1: Activity Selection 
The BACE-1 dataset is used to develop a **classification QSAR model** to predict inhibitor activity (active vs inactive) for a therapeutic target associated with Alzheimer's disease.

This dataset contains high-dimensional molecular descriptors, which introduces complexity and potential noise. Feature selection techniques were applied to improve model performance. The target variable distribution is relatively balanced, making the dataset suitable for classification modelling.

## 3. Feature Engineering 

### 3.1 ESOL 
For the ESOL dataset, molecular descriptors are generated using RDKit to capture physicochemical properties relevant to aqueous solubility. These descriptors provide structured numerical features that enable machine learning models to predict solubility based on molecular characteristics.

### 3.2 BACE-1
The BACE-1 dataset contains a high number of molecular descriptors, which may introduce noise and redundancy. To address this, low-variance features are removed to retain informative descriptors and improve model performance.

Additionally, pIC50 is included in the dataset and may represent experimental activity information, which introduces a potential data leakage risk. This limitation is acknowledged when interpreting model performance.
