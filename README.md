# Code Text-based Virus and Non-virus Classification

Comparative evaluation of 26 machine learning classifiers using TF-IDF feature extraction and `LazyPredict` to distinguish malicious scripts from safe application code.

## Overview
Modern signature-based antivirus tools struggle against newly written or obfuscated scripts. This project introduces a static text-mining approach that inspects raw source code and script instructions directly. By converting code tokens into numerical representations and benchmarking 26 classifiers, the pipeline identifies which machine learning models detect malicious text payloads most reliably.

## Authors & Affiliation
* **Anchit Akshaansh**, **Vipin Kumar**, and **Aaryan Kumar Hrithik**
* Department of Computer Science and Information Technology, Mahatma Gandhi Central University, Bihar, India

## Dataset Details
* **Total Samples:** 97 application code text files
  * `VIRUS CODES-NOTEPAD/`: 50 malicious files (including ransomware, worms, Trojan scripts, and system-disrupting payloads)
  * `NON-VIRUS TEXT FILE/`: 47 benign files (utility scripts, array operations, logging, and standard command snippets)
* **Storage Note:** Because Windows Defender flags and removes raw virus scripts on disk, samples are archived for safe static analysis.

## Methodology
1. **Manual Tokenization & TF-IDF Extraction:** Code instructions are tokenized manually and converted into a structured TF-IDF matrix containing **97 rows and 637 features**.
2. **Train-Test Split:** The dataset is divided into **60% training** and **40% testing** sets with resampling across iterations.
3. **Automated Benchmarking:** `LazyPredict` evaluates **26 classification algorithms** simultaneously across four metrics: **Accuracy**, **Balanced Accuracy**, **ROC-AUC**, and **F1-Score**.

## Key Experimental Results
Four classifiers tied for the highest performance across every evaluation metric:

* **Top Tier (AdaBoost, Decision Tree, Gaussian NB, Bagging):**
  * Accuracy: **78.95%**
  * Balanced Accuracy: **66.67%**
  * ROC-AUC: **66.67%**
  * F1-Score: **75.09%**
* **Second Tier (SGD, Perceptron, Nearest Centroid, Label Spreading, Label Propagation):**
  * Accuracy: **68.42%** | F1-Score: **55.60%**
* **Third Tier (Bernoulli NB):**
  * Accuracy: **43.36%** | F1-Score: **46.20%**

## Quick Start (Google Colab)
```bash
git clone https://github.com/mironjee51300/VIRUSTEXTCODE.git
cd VIRUSTEXTCODE
pip install lazypredict scikit-learn pandas numpy
```
Open `ML_Automatic_Lazy_Predict.pynb` in Google Colab or Jupyter Notebook to run the comparative pipeline.

## Repository Structure
* `ML_Automatic_Lazy_Predict.pynb` — Main notebook running feature extraction and 26-classifier evaluation.
* `VIRUS CODES-NOTEPAD/` — 50 malicious code text samples.
* `NON-VIRUS TEXT FILE/` — 47 benign code text samples.

## Citation
If you use this dataset or code in your research, please cite:
```bibtex
@inproceedings{akshaansh2023virus,
  title     = {Code Text-based Virus and Non-virus Classification and Comparative Analysis of Machine Learning Algorithms},
  author    = {Akshaansh, Anchit and Kumar, Vipin and Hrithik, Aaryan Kumar},
  booktitle = {SESMIC 2022 Proceedings},
  series    = {River Publishers Series in Proceedings},
  pages     = {123--131},
  year      = {2023},
  publisher = {River Publishers},
  isbn      = {9788770229852},
  doi       = {10.13052/rp-9788770229852}
}

```

## Disclaimer
All samples in `VIRUS CODES-NOTEPAD/` are shared strictly for academic cybersecurity research and static text-mining experiments. Do not execute these scripts on a host system.
