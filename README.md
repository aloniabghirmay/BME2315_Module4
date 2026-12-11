# BME2315 Module 4: Cancer Classification

## Project Overview

This project investigates whether gene expression related to the **Tissue Invasion and Metastasis** cancer hallmark can distinguish between:

- Lung adenocarcinoma (**LUAD**)
- Lung squamous cell carcinoma (**LUSC**)

We used RNA-sequencing data from TCGA and analyzed 596 hallmark-associated genes across 318 tumor samples.

## Methods

The project included:

- Principal Component Analysis (**PCA**) to explore variation in gene expression
- **K-means clustering** to evaluate natural separation between LUAD and LUSC
- **Logistic regression** to classify cancer subtype
- 5-fold cross-validation and hyperparameter tuning
- Evaluation on a separate unseen test dataset
- Confusion matrix, ROC curve, precision-recall curve, and model coefficient analysis

## Main Results

- PC1 explained approximately **17.3%** of the variance
- The first 10 principal components explained approximately **55.39%**
- K-means clustering showed partial separation between LUAD and LUSC
- Logistic regression validation accuracy: **93.8%**
- 5-fold cross-validation accuracy: **93.7%**
- Unseen test accuracy: **93.5%**
- Test ROC-AUC: **0.984**

These results suggest that Tissue Invasion and Metastasis gene expression contains useful information for distinguishing LUAD from LUSC.

## Repository Files

- `Module4_Project_Journal.ipynb` — complete project notebook with code, results, and discussion
- `Module4_Project_Journal.pdf` — PDF version of the final project
- `part1_PCA_clustering.py` — PCA and clustering code
- `hallmark_genes_core.csv` — cancer hallmark gene information
- `train_expression_log2TPM.csv` — training gene-expression data
- `train_metadata.csv` — training sample metadata

## Team

- Prithvi Sachdeva
- Aloniab Ghirmay

## Course

**BME 2315: Computational Biomedical Engineering**  
University of Virginia
