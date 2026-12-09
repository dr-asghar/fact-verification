# 🔍 Towards Reliable Automated Fact Verification Through Evidence-Based Verdict Prediction

<p align="center">

**An Evidence-Based Deep Learning Framework for Automated Fact Verification**

Leveraging DeBERTa-v3-large, Natural Language Processing, and Benchmark Datasets to Investigate Reliable Verdict Prediction.

</p>

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Research Motivation](#-research-motivation)
- [Research Objectives](#-research-objectives)
- [Research Datasets](#-research-datasets)
- [Proposed Methodology](#-proposed-methodology)
- [Model Architecture](#-model-architecture)
- [Experimental Results](#-experimental-results)
- [Evaluation Metrics](#-evaluation-metrics)
- [Repository Structure](#-repository-structure)
- [Installation and Usage](#-installation-and-usage)
- [Reproducibility](#-reproducibility)
- [Research Limitations](#-research-limitations)
- [Technologies and Tools](#-technologies-and-tools)
- [References](#-references)
- [Author](#-author)

---

## 📖 Project Overview

Automated Fact Verification (AFV) is an important research area in Artificial Intelligence (AI) and Natural Language Processing (NLP). Its primary goal is to determine whether a given claim is supported, refuted, or cannot be verified using available evidence.

This research presents an **evidence-based Automated Fact Verification framework** designed to investigate reliable claim verification through deep learning and transformer-based language models.

The proposed approach utilizes **DeBERTa-v3-large** to process claims and their associated evidence and predict appropriate verification verdicts.

To evaluate the framework across different fact-verification settings, experiments are conducted using two established benchmark datasets:

- **FEVER:** A benchmark for fact extraction and verification.
- **AVeriTeC:** A real-world claim verification dataset containing evidence from fact-checking sources.

The research focuses on classification performance, evidence-based verdict prediction, and the reliability of automated fact verification across different datasets.

### 🎯 Research Highlights

| Component | Description |
|---|---|
| Research Domain | Generative AI / NLP |
| Research Task | Automated Fact Verification |
| Base Model | DeBERTa-v3-large |
| Datasets | FEVER and AVeriTeC |
| Learning Approach | Transformer-based Deep Learning |
| Classification | Three-class and four-class verdict prediction |
| Evaluation | Accuracy, Precision, Recall, Macro-F1 |

---

## 💡 Research Motivation

The increasing volume of information available online makes identifying misleading, unsupported, and false claims increasingly challenging.

Traditional fact-verification approaches may struggle with complex relationships between claims and supporting evidence, particularly when evidence is incomplete, contradictory, or difficult to interpret.

This research investigates the use of transformer-based language models to improve automated verdict prediction by considering the relationship between claims and their associated evidence.

The central motivation is to investigate not only how accurately a model classifies claims, but also how reliably it performs across different fact-verification datasets and verdict categories.

---

## 🎯 Research Objectives

The primary objectives of this research are:

1. **Evidence-Based Verification:** Develop an automated framework for predicting fact-verification verdicts using claims and associated evidence.

2. **Transformer-Based Learning:** Investigate the effectiveness of DeBERTa-v3-large for automated fact verification.

3. **Benchmark Evaluation:** Evaluate the proposed approach using FEVER and AVeriTeC datasets.

4. **Performance Analysis:** Analyze classification performance across different verdict categories using established evaluation metrics.

5. **Reliability Investigation:** Examine the challenges and limitations of automated fact verification, including incomplete and conflicting evidence.

---

## 📚 Research Datasets

The proposed framework is evaluated using two benchmark datasets representing different fact-verification settings.

### 1. FEVER Dataset

**FEVER (Fact Extraction and VERification)** is a large-scale benchmark dataset developed for automated fact verification.

It contains claims that must be evaluated against evidence extracted from Wikipedia.

The dataset defines three verification categories:

| Verdict | Description |
|---|---|
| SUPPORTS | The available evidence supports the claim. |
| REFUTES | The available evidence contradicts the claim. |
| NOT ENOUGH INFO | The available evidence is insufficient to verify the claim. |

**Research Focus:** Three-class automated fact verification using claim-evidence information.

### 2. AVeriTeC Dataset

**AVeriTeC** is a real-world claim verification benchmark designed to evaluate fact-checking systems using claims and evidence gathered from fact-checking sources.

Unlike simpler verification settings, AVeriTeC includes challenging real-world claims and evidence relationships.

The classification task includes four verdict categories:

| Verdict | Description |
|---|---|
| Supported | Evidence supports the claim. |
| Refuted | Evidence contradicts the claim. |
| Not Enough Evidence | Available evidence is insufficient to reach a verdict. |
| Conflicting Evidence | Available evidence contains conflicting information. |

**Research Focus:** Four-class automated fact verification involving real-world claims and evidence.

---

## ⚙️ Proposed Methodology

The proposed framework employs DeBERTa-v3-large as its underlying transformer architecture for evidence-based verdict prediction.

The general research workflow consists of the following stages:

### Research Workflow

**Stage 1 — Dataset Preparation**

Loading and preparing the FEVER and AVeriTeC datasets for their respective classification tasks.

**Stage 2 — Data Preprocessing**

Preparing claim and evidence information for model input.

**Stage 3 — Claim-Evidence Representation**

Representing the claim and its associated evidence for transformer-based processing.

**Stage 4 — Transformer-Based Processing**

Utilizing DeBERTa-v3-large to process the prepared input representations.

**Stage 5 — Verdict Prediction**

Generating the appropriate verification category through the classification model.

**Stage 6 — Performance Evaluation**

Evaluating model performance using established classification metrics.

### Methodology Visualization

The complete research methodology and model architecture diagrams are provided in the `docs/` directory, where available.

---

## 🧠 Model Architecture

The framework utilizes **DeBERTa-v3-large**, a transformer-based pretrained language model, as its underlying architecture.

DeBERTa incorporates disentangled attention and an enhanced mask decoder to improve language representation learning.

| Model Component | Description |
|---|---|
| Base Architecture | DeBERTa-v3-large |
| Model Category | Transformer-based Language Model |
| Input | Claim and associated evidence |
| Processing | Contextual language representation |
| Output | Fact-verification verdict |
| Deep Learning Framework | PyTorch |
| NLP Framework | Hugging Face Transformers |

The model is investigated separately across the FEVER and AVeriTeC classification settings.

---

## 📊 Experimental Results

The following table summarizes the reported experimental results obtained on the filtered development sets.

### Overall Performance

| Dataset | Accuracy | Macro-F1 |
|---|---:|---:|
| **FEVER** | **97.41%** | **97.41%** |
| **AVeriTeC** | **80.57%** | **61.16%** |

### Performance Interpretation

**FEVER Dataset**

The framework achieved 97.41% accuracy and a 97.41% Macro-F1 score on the filtered development set. These results indicate strong classification performance under the evaluated experimental setting.

**AVeriTeC Dataset**

The framework achieved 80.57% accuracy and a 61.16% Macro-F1 score on the filtered development set. The difference between accuracy and Macro-F1 highlights the importance of examining performance across individual verdict categories rather than relying exclusively on overall accuracy.

> **Experimental Note:** The reported results correspond to filtered development-set experiments. They should not be interpreted as official test-set benchmark results or directly compared with results obtained using different data splits and evaluation protocols.

---

## 📈 Evaluation Metrics

The framework uses established classification metrics to assess model performance.

| Metric | Purpose |
|---|---|
| Accuracy | Measures the proportion of correctly classified instances. |
| Precision | Measures the correctness of positive predictions. |
| Recall | Measures the proportion of actual instances correctly identified. |
| Macro-F1 | Evaluates the average F1-score across classes with equal class weighting. |
| Confusion Matrix | Illustrates correct and incorrect predictions across verdict categories. |

Macro-F1 is particularly important for evaluating datasets where class distributions may be imbalanced.

---

## 📁 Repository Structure

The repository is organized to make the research implementation, experimental outputs, and supporting documentation easier to navigate.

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

*Note: This represents the intended repository organization. Only files actually uploaded to the repository should be listed as available resources.*

### 📂 Directory Description

| Directory / File | Purpose |
|---|---|
| `notebooks/` | Research implementation and experimental notebooks. |
| `results/` | Experimental outputs for FEVER and AVeriTeC. |
| `docs/` | Methodology diagrams and supporting documentation. |
| `src/` | Modular Python implementation, if available. |
| `requirements.txt` | Python package dependencies. |
| `README.md` | Project overview and documentation. |

---

## 🚀 Installation and Usage

Follow these steps to access and run the project.

### Step 1: Clone the Repository

```bash
git clone https://github.com/dr-asghar/REPOSITORY-NAME.git
```

### Step 2: Navigate to the Project Directory

```bash
cd REPOSITORY-NAME
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the Research Notebooks

Navigate to the `notebooks/` directory and open the relevant notebook:

- `fact-check-80-AVeriTeC.ipynb`
- `fever-used-097.ipynb`

Run the notebook cells sequentially, subject to the required dataset access, model availability, and computational resources.

---

## 🔬 Reproducibility

Reproducibility is an important consideration in experimental machine learning research.

The repository provides research notebooks and supporting materials to document the experimental implementation.

For complete reproducibility, the following information should be maintained:

- Dataset versions and experimental data splits.
- Data preprocessing and input preparation procedures.
- Model configuration and hyperparameters.
- Training and evaluation settings.
- Random seeds and software versions.
- Evaluation procedures and reported metrics.

The availability of these details helps researchers understand, reproduce, and further investigate the experimental findings.

---

## ⚠️ Research Limitations

Despite promising experimental results, automated fact verification remains a challenging research problem.

Some important challenges include:

- **Incomplete Evidence:** Available evidence may not provide sufficient information to verify a claim.
- **Conflicting Evidence:** Different evidence sources may provide contradictory information.
- **Complex Claim-Evidence Relationships:** Understanding the relationship between claims and supporting information remains challenging.
- **Class Imbalance:** Unequal distribution of verdict categories can affect classification performance.
- **Generalization:** Performance on filtered development sets does not necessarily establish generalization to unseen real-world claims.

These challenges highlight the need for continued research into reliable and evidence-based automated fact verification.

---

## 🛠️ Technologies and Tools

The project utilizes the following technologies and frameworks:

| Technology | Application |
|---|---|
| Python | Research implementation |
| PyTorch | Deep learning framework |
| Hugging Face Transformers | Transformer model implementation |
| DeBERTa-v3-large | Pretrained language model |
| Scikit-learn | Classification evaluation |
| Pandas | Data processing |
| NumPy | Numerical operations |
| Jupyter Notebook | Experimental development |

---

## 📖 References

1. Thorne, J., et al. (2018). *FEVER: a Large-scale Dataset for Fact Extraction and VERification.* Proceedings of NAACL-HLT.

2. Schlichtkrull, M., et al. (2023). *AVeriTeC: A Dataset for Real-world Claim Verification with Evidence from the Web.*

3. He, P., Liu, X., Gao, J., and Chen, W. (2021). *DeBERTa: Decoding-enhanced BERT with Disentangled Attention.* International Conference on Learning Representations (ICLR).

---

## 👨‍💻 Author

### Asghar Ali Khan

**Data Scientist | Machine Learning | Artificial Intelligence | Generative AI**

- **GitHub:** https://github.com/dr-asghar
- **Website:** https://mergejpg.org/
- **Research Interest:** Automated Fact Verification, Natural Language Processing, Deep Learning, and Generative AI.

---

## ⭐ Acknowledgment

This research builds upon publicly available benchmark datasets and established developments in transformer-based language modeling.

The project is intended to support academic research, experimental investigation, and further development in reliable automated fact verification.

**If you find this research useful, consider citing the original research and benchmark publications referenced above.**

---

<p align="center">

**Towards More Reliable and Evidence-Based Automated Fact Verification**

*Research • Artificial Intelligence • Natural Language Processing • Deep Learning*

</p>
