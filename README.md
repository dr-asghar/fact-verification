# Towards Reliable Automated Fact Verification Through Evidence-Based Verdict Prediction

## Project Overview

This project presents an evidence-based Automated Fact Verification (AFV) framework designed to improve the reliability of automated claim verification using deep learning and Natural Language Processing (NLP).

The proposed approach utilizes **DeBERTa-v3-large** to analyze claims and supporting evidence and predict appropriate verification verdicts. The framework is evaluated using two benchmark datasets: **FEVER** and **AVeriTeC**.

The primary objective is to investigate reliable verdict prediction through evidence-based reasoning and evaluate model performance across different fact-verification datasets.

## Research Objectives

- Develop an automated framework for evidence-based fact verification.
- Investigate the effectiveness of DeBERTa-v3-large for verdict prediction.
- Evaluate the proposed approach using established fact-verification benchmarks.
- Analyze classification performance across different verdict categories.
- Investigate the reliability and limitations of automated fact verification.

## Research Datasets

### 1. FEVER Dataset

FEVER (Fact Extraction and VERification) is a benchmark dataset for automated fact verification. It contains claims that require verification against supporting evidence.

The FEVER classification task uses three verdict categories:

- SUPPORTS
- REFUTES
- NOT ENOUGH INFO

### 2. AVeriTeC Dataset

AVeriTeC is a real-world claim verification benchmark containing claims and evidence collected from fact-checking sources.

It uses four verdict categories:

- Supported
- Refuted
- Not Enough Evidence
- Conflicting Evidence

## Proposed Methodology

The proposed framework employs DeBERTa-v3-large as its underlying transformer architecture for evidence-based verdict prediction.

The general research workflow includes:

1. Dataset loading and preparation.
2. Data preprocessing and input preparation.
3. Claim and evidence representation.
4. DeBERTa-v3-large model processing.
5. Verdict classification.
6. Model evaluation and performance analysis.

The methodology is designed to investigate how evidence-based representations contribute to automated fact-verification performance.

## Model Architecture

**Base Model:** DeBERTa-v3-large

**Task:** Automated Fact Verification

**Approach:** Evidence-Based Verdict Prediction

**Framework:** PyTorch and Hugging Face Transformers

## Experimental Results

The following results were obtained on the filtered development sets used in the reported experiments.

| Dataset | Accuracy | Macro-F1 |
|---|---:|---:|
| FEVER | 97.41% | 97.41% |
| AVeriTeC | 80.57% | 61.16% |

**Note:** These results represent the reported filtered development-set experiments and should not be interpreted as official test-set benchmark results.

## Evaluation Metrics

The framework uses the following evaluation metrics:

- Accuracy
- Precision
- Recall
- Macro-F1 Score
- Confusion Matrix

These metrics provide an assessment of overall classification performance and performance across individual verdict categories.

## Repository Structure

```text
automated-fact-verification/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   ├── fact-check-80-AVeriTeC.ipynb
│   └── fever-used-097.ipynb
│
├── results/
│   ├── averitec-result/
│   └── fever-result/
│   
│
├── docs/
│   ├── methodology.png
│   └── architecture.png
│
└── src/
    ├── preprocessing.py
    ├── model.py
    ├── train.py
    └── evaluate.py
```

*The structure is a proposed organization; include only files that actually exist in the repository.*

## Installation

Clone the repository:

```bash
git clone https://github.com/asgharali7072/REPOSITORY-NAME.git
```

Navigate to the project directory:

```bash
cd REPOSITORY-NAME
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the relevant notebook in the `notebooks/` directory.

## Reproducibility

The research notebooks provide the experimental workflow and implementation details.

For reproducibility, the following information should be documented:

- Dataset versions and preprocessing procedures.
- Model configuration and hyperparameters.
- Training and evaluation settings.
- Software and library versions.
- Random seeds and experimental environment.

## Research Limitations

Automated fact verification remains challenging because of:

- Insufficient or incomplete evidence.
- Conflicting evidence from different sources.
- Complex claim-evidence relationships.
- Class imbalance and differences between datasets.
- Generalization to unseen claims and evidence.

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- DeBERTa-v3-large
- Scikit-learn
- Pandas
- NumPy
- Jupyter Notebook

## References

1. Thorne et al., "FEVER: a Large-scale Dataset for Fact Extraction and VERification," NAACL-HLT, 2018.
2. Schlichtkrull et al., "AVeriTeC: A Dataset for Real-world Claim Verification with Evidence from the Web," 2023.
3. He et al., "DeBERTa: Decoding-enhanced BERT with Disentangled Attention," ICLR, 2021.

## Author

**Asghar Ali Khan**

Data Scientist | Machine Learning | Artificial Intelligence | Generative AI

GitHub: https://github.com/dr-asghar

Website: https://mergejpg.org/

---

*This repository is intended for academic research, experimentation, and further development in automated fact verification.*
