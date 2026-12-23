
# Explainable and Generalizable AI for Colorectal Histopathology Classification

An AI-based framework for classifying colorectal histopathology images into nine tissue categories using deep learning, vision transformers, pathology foundation models, and explainability techniques.

## Overview

Deep learning models can achieve high accuracy on histopathology datasets but often experience performance degradation when evaluated on images from independent sources.

This research investigates model generalization under domain shift and compares three model families:

- **ResNet-50:** Convolutional Neural Network baseline.
- **ViT-B/16:** Vision Transformer baseline.
- **Phikon-v1:** Histopathology-specific foundation model.

We further introduce **Adaptive Feature Refinement (AFR)**, a lightweight attention-gated feature refinement module designed to improve the transferability of frozen Phikon representations.

The framework evaluates classification performance, uncertainty estimation, calibration, domain adaptation, and visual explanations.

## Research Objectives

- Develop a nine-class colorectal tissue classification framework.
- Compare CNN, Vision Transformer, and pathology foundation model architectures.
- Investigate generalization across independent histopathology datasets.
- Introduce Adaptive Feature Refinement (AFR) for pathology feature representations.
- Evaluate model uncertainty, calibration, and explainability.
- Investigate domain adaptation using CORAL and Maximum Mean Discrepancy (MMD).

## Dataset & Project Resources

The datasets and supporting project resources used in this research are maintained in Google Drive.

**[Access Dataset & Project Files – Google Drive](https://drive.google.com/drive/folders/1n3t2PJwhwBqR5XyAOWYiiPvPX60_coRw?usp=sharing)**

The shared folder serves as the central location for the research datasets and associated project materials.

### Datasets Used

- NCT-CRC-HE-100K – Training and internal validation.
- CRC-VAL-HE-7K – Independent external evaluation.
- Kather Texture Dataset – Supplementary eight-class experiment.


The nine tissue categories are:

1. ADI – Adipose tissue
2. BACK – Background
3. DEB – Debris
4. LYM – Lymphocytes
5. MUC – Mucus
6. MUS – Smooth muscle
7. NORM – Normal mucosa
8. STR – Cancer-associated stroma
9. TUM – Colorectal adenocarcinoma epithelium

The NCT dataset is used for training and internal validation, while CRC-VAL-HE-7K is used for external evaluation.

## Methodology

### 1. Baseline Architectures

- ResNet-50 with ImageNet-pretrained weights and end-to-end fine-tuning.
- ViT-B/16 with frozen pretrained features and a trainable classification head.
- Phikon-v1 with frozen pathology-specific embeddings and a trainable classifier.

### 2. Proposed Adaptive Feature Refinement (AFR)

AFR operates on frozen 768-dimensional Phikon feature representations.

It consists of:

- Attention gating to learn feature-wise importance.
- Feature recalibration through element-wise multiplication.
- Residual refinement with layer normalization.
- A fully connected classification head for nine-class prediction.

The module aims to refine feature representations while retaining useful pretrained information.

### 3. Reliability and Explainability

Additional analyses include:

- Monte Carlo Dropout for uncertainty estimation.
- Temperature Scaling for probability calibration.
- CORAL and MMD for domain adaptation.
- Grad-CAM visualizations for ResNet-50.
- Attention visualizations for Phikon.

## Experimental Results

### Model Performance

| Model | Internal Accuracy | External Accuracy |
|---|---:|---:|
| ResNet-50 | 99.88% | 93.76% |
| ViT-B/16 | 98.45% | 93.41% |
| Phikon-v1 | 99.91% | 89.82% |
| Phikon + AFR | 99.91% | 93.02% |

### Key Findings

- All models achieved above 98% internal validation accuracy.
- External evaluation revealed a noticeable domain generalization gap.
- AFR improved the Phikon baseline's external accuracy by 3.20 percentage points.
- ResNet-50 and ViT-B/16 marginally outperformed the full AFR model on external accuracy.
- Monte Carlo Dropout achieved an AUROC of 0.9406 for identifying misclassified images.
- Selective prediction achieved 99.82% accuracy on the 70% least uncertain external images.

### AFR Ablation Study

An exploratory single-seed ablation showed that the gate-only variant achieved 95.31% external accuracy, outperforming the complete AFR architecture at 93.02%.

This indicates that the contribution of individual refinement components requires further investigation.

## Technology Stack

- Python
- PyTorch
- Torchvision
- Vision Transformers
- Phikon Foundation Model
- NumPy
- Scikit-learn
- Matplotlib
- Google Colab
- Grad-CAM
- Monte Carlo Dropout

## Limitations and Future Work

The current framework focuses on patch-level classification and does not establish clinical readiness.

Potential future directions include:

- Slide-grouped evaluation to reduce potential data leakage.
- Validation on additional independent cohorts.
- Repeated-seed evaluation of all AFR variants.
- Improved feature refinement architectures.
- Class-conditional domain adaptation.
- Pathologist-annotated evaluation of explainability.
- Whole-slide prediction aggregation and segmentation using region-annotated datasets.

## Research Contributors

- **Mahak Khetan** – Student, VIT Chennai
- **Thirunamala Srinidhi** – Student, VIT Chennai
- **Shaik Ahmadsaidulu** – Faculty, VIT Chennai

## Research Paper

The research methodology, experimental evaluation, architectural design, and findings are documented in the accompanying research manuscript.

Current manuscript: Draft Version 4 (Work in Progress)

The manuscript is currently under development and may undergo further revisions, refinements, and experimental updates before its final submission or publication.

📄 View Research Paper – Draft v4 (PDF)

Please note: This is a preliminary research draft and should not be treated as a final published version.

## Disclaimer

This project is intended for academic research and experimentation in computational pathology. It is not a clinically validated diagnostic system and must not be used for medical diagnosis or treatment decisions.


