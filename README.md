Title: Contrastive Dual-Encoder Fusion with Attention-Based Gating for Cross-Domain Sentiment Classification in Healthcare Drug Reviews

==> Overview
Accurate sentiment interpretation in patient-generated drug reviews is a significant challenge in pharmacovigilance due to complex clinical terminology and severe class imbalance. This repository contains the official implementation of a Contrastive Dual-Encoder framework designed for cross-domain sentiment classification. By integrating domain-specific biomedical semantics with general contextual representations, this architecture achieves state-of-the-art performance on healthcare-specific datasets like the UCI Drug Review and WebMD.

==> Key Features
1. Cross-Domain Generalization: Trained on the UCI Drug Review dataset and validated on the entirely unseen WebMD corpus (227,467 reviews) to test "zero-shot" retention.
2. Imbalance Handling: Implements a WeightedRandomSampler, Word-Dropout augmentation, and Exponential Moving Average (EMA) of model weights to ensure stability and high recall for minority classes.
3. High Sensitivity: Specifically optimized for adverse drug reaction detection, achieving 89.28% recall for negative sentiment on the UCI test set.

Performance Results
The model significantly outperforms single-encoder baselines (BERT, RoBERTa, XLNet) which typically plateau between 75–84%.

Metric,                   UCI Test Set, WebMD (Unseen)
Accuracy,                 92.87%,       71.76%
Macro-F1,                 0.8384,       0.6120
MCC,                      0.8371,       0.5214
Generalization Retention, —,            83.15%

==> Installation & Requirements
The implementation is designed for serverless environments (e.g., Modal) or local environments with high-memory GPUs.

Dependencies
* torch  
* transformers
* ultralytics
* gdown
* scikit-learn
* pandas


==> Usage

1. Environment Setup:
pip install torch transformers gdown pandas scikit-learn
2. Data Acquisition:
The provided notebook includes automated scripts using gdown to download required datasets directly from managed Drive folders.
3. Running the Notebook:
Open Complete Code.ipynb and execute the cells sequentially. The notebook handles library installation, dataset preparation, model initialization, and the contrastive training loop.

==> Citation
If you use this work in your research, please refer to the following paper:

Waleed Tariq*1
Dept of Computer Science, University of Engineering and Technology (UET), Lahore
Lahore, Pakistan
Waleedtariq713@gmail.com

&&&

Dr. Muhammad Junaid Arshad
Dept of Computer Science, University of Engineering and Technology (UET), Lahore
Lahore, Pakistan
junaidarshad@uet.edu.pk
