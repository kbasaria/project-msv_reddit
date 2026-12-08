
# Identifying Male Sexual Violence Survivor Narratives in Reddit Posts Using NLP

CMPS 6730 — Natural Language Processing  
Kashif Basaria, MPH | Tulane University

## Project Overview

This project evaluates traditional machine learning and transformer-based NLP models for identifying first-person sexual violence survivor narratives in Reddit posts. The goal is to support the scalable construction of a narrative-based research corpus for subsequent public health research.

## Methods

- Source: r/MenGetRapedToo
- Raw corpus: 4,463 posts
- Cleaned corpus: 2,960 posts
- Annotated sample: 580 posts
- Training set: 406 posts
- Held-out test set: 174 posts
- Models: TF-IDF Logistic Regression, BERT, and RoBERTa
- Evaluation: Five-fold stratified cross-validation
- Model selection: Sensitivity ≥ 95%, followed by maximization of specificity

## Results

The selected model was RoBERTa, using a classification threshold of 0.32.

| Metric | Held-Out Test Performance |
|---|---:|
| Accuracy | 92.5% |
| Precision | 94.7% |
| Sensitivity | 95.4% |
| Specificity | 83.7% |
| Balanced Accuracy | 89.6% |
| F1-score | 0.951 |
| ROC-AUC | 0.962 |
| Average Precision | 0.986 |

An exploratory n-gram attribution analysis was also conducted to identify linguistic patterns supporting survivor narrative classification.

## Analytical Workflow

| Notebook | Description |
|---|---|
| `01_data_cleaning.ipynb` | Corpus screening, deduplication, and language identification |
| `02_annotation.ipynb` | Sampling and preparation of manually annotated datasets |
| `03_model_training.ipynb` | Model development, cross-validation, and hyperparameter tuning |
| `04_model_selection.ipynb` | Out-of-fold predictions and sensitivity-constrained threshold optimization |
| `05_model_eval.ipynb` | Final model training, independent test evaluation, and exploratory n-gram attribution |

## Installation and Usage

Install the required Python dependencies:

```bash
pip install -r requirements.txt
```

The notebooks are intended to be executed sequentially from 01 through 05. Local data paths must be configured before execution, and access to the underlying research datasets is required.

## Model Availability

The fine-tuned RoBERTa model checkpoint is not hosted in this repository due to file size limitations. The model configuration, tokenizer, training parameters, and classification threshold are provided. Trained model weights may be made available upon reasonable request, subject to applicable research ethics and data-sharing requirements.

## Project Deliverables

- [Final Report](report/report.pdf)
- [Project Presentation](https://kbasaria.github.io/project-msv_reddit/)
- [Analytical Notebooks](notebooks/)
- [Model Configuration](./_models/)

## Data Availability

Due to the sensitive nature of sexual violence disclosures, the underlying Reddit corpus, annotated datasets, and post-level prediction outputs are not publicly distributed. Data may be made available upon reasonable request, subject to applicable research ethics and data-sharing requirements.
