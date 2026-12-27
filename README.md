# Brain Tumor Classification: Research Reproduction & Experimental Extension

**Author:** Oussama Hassania  
**Program:** Master's in Data & AI Engineering — ENSIASD Taroudant  
**Field:** Applied Machine Learning | Computer Vision | Medical Image Classification

## Overview

This project reproduces and extends the research paper *Brain Tumor Classification Using Feature Extraction and Ensemble Learning* by Zine-dine et al. (2024).

The main objective was to understand the methodology proposed in the original research, implement its machine learning pipeline, evaluate its performance, and investigate whether additional algorithms and techniques could provide better classification results.

Rather than simply implementing the proposed approach, this work includes an experimental comparison, critical analysis of the published results, and an extension using seven additional machine learning algorithms.

## Research Paper

**Original publication:**

Zine-dine, I., et al. (2024). *Brain Tumor Classification Using Feature Extraction and Ensemble Learning*. Machine Graphics & Vision, 33(3/4), 3–28.

## Project Objectives

- Understand and reproduce the methodology proposed in the original research.
- Implement handcrafted feature extraction using HOG and DWT.
- Investigate feature selection using Random Forest-based feature importance.
- Reproduce and evaluate the original classification algorithms.
- Introduce additional machine learning algorithms not evaluated in the paper.
- Compare experimental results with the published findings.
- Analyze the strengths, limitations, and possible improvements of the proposed approach.

## Dataset

**Brain MRI Images for Brain Tumor Detection**

- Total images: 253
- Tumor images: 155
- Non-tumor images: 98
- Classification: Binary (Tumor / No Tumor)

The original images were divided into stratified training, validation, and testing subsets before any augmentation.

| Subset | Images |
|---|---:|
| Training | 177 |
| Validation | 38 |
| Testing | 38 |

## Methodology

### 1. Image Preprocessing
- Grayscale conversion
- Image cropping
- Resizing to 128 × 128
- Pixel normalization

### 2. Feature Extraction

**Histogram of Oriented Gradients (HOG)**

Extracts local gradient orientations to represent image structures, edges, and shape information.

**Discrete Wavelet Transform (DWT)**

Extracts multi-scale frequency information using wavelet decomposition.

**Feature Fusion**

Combines HOG and DWT feature vectors through concatenation.

### 3. Feature Selection

RandomForestRegressor-based feature importance is used to rank features and retain the top 300 features.

Feature selection is fitted exclusively on the training data to avoid test-data leakage.

### 4. Classification Algorithms

**Algorithms from the original research:**
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)
- Random Forest
- Gaussian Naive Bayes
- Gradient Boosting
- XGBoost
- Stacking Ensemble

**Additional algorithms introduced in this work:**
- Logistic Regression
- Decision Tree
- Extra Trees
- AdaBoost
- Linear Discriminant Analysis (LDA)
- Multi-Layer Perceptron (MLP)
- Histogram-Based Gradient Boosting

In total, 14 classification approaches were investigated across three feature representations: HOG, DWT, and HOG + DWT.

## Experimental Results

The best results obtained on the held-out test set were:

| Metric | Best result |
|---|---:|
| Test Accuracy | 81.6% |
| Test F1-score | 86.3% |
| Precision | 78.6% |
| Recall | 95.7% |

The best F1-score was obtained by Random Forest and XGBoost using combined HOG + DWT features.

### Main Observations

- HOG outperformed DWT in most comparisons.
- Combining HOG and DWT did not consistently improve classification performance.
- Stacking did not consistently outperform individual classifiers.
- Random Forest and XGBoost achieved competitive results.
- The additional algorithms provided useful comparisons and highlighted differences in model behavior.

## Comparison with the Original Research

The original paper reported 91.7% accuracy for its stacking approach, while this implementation obtained 76.3% with combined HOG + DWT features.

This difference motivated a critical investigation of the experimental protocols, including dataset partitioning, possible data leakage, training-set size, and unspecified implementation parameters.

The results should not be interpreted as a direct benchmark because the evaluation protocols differ.

## Limitations and Future Work

Several improvements remain possible:

- Repeated stratified cross-validation.
- Hyperparameter optimization.
- Comparison of different wavelet families and decomposition levels.
- Alternative feature selection techniques, including PCA and mutual information.
- Systematic evaluation of data augmentation.
- Comparison with CNN architectures and transfer learning.
- Evaluation on larger and more diverse MRI datasets.

**Important:** This project is an academic research experiment, not a clinically validated diagnostic system.

## Technologies

- Python
- NumPy and Pandas
- OpenCV
- Scikit-learn
- Scikit-image
- PyWavelets
- XGBoost
- Matplotlib and Seaborn
- Jupyter Notebook / Google Colab

## Repository Contents

- `notebooks/`: Complete experimental implementation.
- `report/`: Scientific report covering the original research, reproduction, extension, and discussion.
- `results/`: Experimental comparisons and visualizations.
- `references/`: Original research references.

## Author

**Oussama Hassania**

Master's Student in Data & AI Engineering | Machine Learning | Computer Vision | AI Research

- GitHub: [Oussamahassania](https://github.com/Oussamahassania)
- LinkedIn: [Oussama Hassania](https://www.linkedin.com/in/oussama-hassania-425b582b1/)

---

*This project was conducted for academic and research-learning purposes.*
