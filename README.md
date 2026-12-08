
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

RoBERTa was selected as the final model using a classification threshold of 0.32.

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

![Final Model Confusion Matrix](report/final_confusion_matrix.png)

An exploratory n-gram attribution analysis was also conducted to identify linguistic patterns contributing to survivor narrative classification.

![N-gram Attribution](report/final_ngram_attribution.png)

## Interactive Model Demonstration

![Interactive Survivor Narrative Classifier](report/classifier_demo.png)

An interactive Gradio application demonstrates the application of the fine-tuned RoBERTa classifier to previously unseen text.

The interface allows users to:

- Enter a hypothetical Reddit post title and body.
- Classify the post as a survivor narrative or non-narrative.
- Examine the model's predicted probability of narrative classification.
- Compare the predicted probability against the selected classification threshold of 0.32.
- Explore synthetic examples representing different types of posts.

The demonstration operates locally using the trained model checkpoint and does not require access to the underlying Reddit dataset or model retraining.

[Model Demonstration Notebook](notebooks/05.01_classifier_demo.ipynb)

## Analytical Workflow

| Notebook | Description |
|---|---|
| [01 – Data Cleaning](notebooks/01_data_cleaning.ipynb) | Corpus screening, deduplication, and language identification |
| [02 – Annotation](notebooks/02_annotation.ipynb) | Sampling and preparation of manually annotated datasets |
| [03 – Model Training](notebooks/03_model_training.ipynb) | Model development, cross-validation, and hyperparameter tuning |
| [04 – Model Selection](notebooks/04_model_selection.ipynb) | Out-of-fold predictions and sensitivity-constrained threshold optimization |
| [05 – Model Evaluation](notebooks/05_model_eval.ipynb) | Final model training, held-out test evaluation, and exploratory n-gram attribution |
| [05.01 – Classifier Demo](notebooks/05.01_classifier_demo.ipynb) | Interactive deployment of the trained RoBERTa model using Gradio |

## Installation and Usage

Clone the repository:

```bash
git clone https://github.com/kbasaria/project-msv_reddit.git
cd project-msv_reddit
```

Install the required Python dependencies:

```bash
python -m pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
cd notebooks
jupyter notebook
```

The analytical notebooks are intended to be executed sequentially from 01 through 05. Local data paths must be configured before execution, and access to the underlying research datasets is required.

The classifier demonstration can be executed independently once the trained model checkpoint is available.

## Model Availability

The fine-tuned RoBERTa model checkpoint is not hosted in this repository due to file size limitations. The model configuration, tokenizer, training parameters, and classification threshold are provided in the `_models/` directory.

To run the classifier demonstration, the complete trained model must be available locally in the following directory structure:

```text
models/
└── survivor_narrative_roberta/
    ├── survivor_narrative_roberta_config.json
    └── final_model/
        ├── config.json
        ├── model.safetensors
        └── tokenizer files
```

Trained model weights may be made available upon reasonable request, subject to applicable research ethics and data-sharing requirements.

## Project Deliverables

- [Final Report](report/report.pdf)
- [Project Presentation](https://kbasaria.github.io/project-msv_reddit/)
- [Analytical Notebooks](notebooks/)
- [Interactive Classifier Demo](notebooks/05.01_classifier_demo.ipynb)
- [Model Configuration]( _models/survivor_narrative_roberta_config.json)
- [N-gram Attribution Figure](report/final_ngram_attribution.png)

## Data Availability

Due to the sensitive nature of sexual violence disclosures, the underlying Reddit corpus, annotated datasets, and post-level prediction outputs are not publicly distributed. Data may be made available upon reasonable request, subject to applicable research ethics and data-sharing requirements.

## Ethical Considerations and Limitations

The classifier is intended for research corpus development rather than clinical assessment, individual decision-making, or verification of sexual violence experiences.

Predictions reflect linguistic patterns learned from the annotated dataset and do not establish the validity of an individual's experiences. Model generalizability beyond the study population and subreddit has not been established.

The interactive demonstration is intended for use with synthetic or hypothetical examples.

## AI Use Disclosure
Generative AI (OpenAI's ChatGPT) was used to assist with code development, debugging, data visualization, model interpretability, development of the interactive classifier demonstration, and refinement of written materials. The author directed the research design, conducted manual annotation, executed the analyses, reviewed the generated code, and interpreted the findings. The author assumes responsibility for the accuracy, integrity, and conclusions of the project.
