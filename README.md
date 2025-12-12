# Deep Learning Approaches for Imbalanced Classification
## Comparing Loss Functions and Architectures Across Varying Imbalance Ratios


## Overview

This repository contains a comprehensive study on handling class imbalance in deep learning classification problems.
The project evaluates multiple loss functions, sampling strategies, and neural network architectures across datasets with different imbalance severities.

The notebook explores the behavior of deep learning models under:

Balanced datasets

Moderately imbalanced datasets

Extremely imbalanced datasets

The goal is to analyze which techniques improve performance, stability, and minority-class detection.

## Key Topics Covered
1. Loss Functions

The project evaluates several loss functions widely used for imbalanced classification:

Binary Cross-Entropy (BCE)

Standard loss function for binary classification.
Useful but often insufficient when the minority class is very small.

Weighted Binary Cross-Entropy

Adds class-specific weights to penalize misclassification of minority samples more strongly.

Focal Loss

Down-weights easy examples and focuses the model on hard-to-classify samples.
Effective for extreme imbalance.

Dice Loss

Measures overlap between predicted and true labels.
Works well for segmentation and extreme imbalance.

2. Sampling Techniques

The notebook compares several resampling strategies:

Random Oversampling

Duplicates minority samples to balance the dataset.

Random Undersampling

Removes majority samples to reduce imbalance.

SMOTE

Generates synthetic samples for the minority class using interpolation.

ADASYN

Adaptive version of SMOTE that generates more synthetic samples where the data is harder to learn.

3. Neural Network Architectures

The repository includes experiments using deep neural networks such as:

Fully Connected Neural Networks (MLPs)

CNN-based architectures (if applied in your notebook)

Custom architectures optimized for imbalanced learning

Layers typically include:

Dense layers

Batch Normalization

Dropout

Activation functions (ReLU, Sigmoid)

Optimizers (Adam, RMSprop)

What This Repository Contains

Jupyter Notebook:
Deep_Learning_Approaches_for_Imbalanced_Classification_Comparing_Loss_Functions_and_Architectures_Across_Varying_Imbalance_Ratios.ipynb
Includes:

Data preprocessing

Model definitions

Loss function implementations

Training loops

Evaluation metrics

Visualizations and comparisons

## How to Use This Notebook
1. Install the required libraries
pip install numpy pandas matplotlib scikit-learn tensorflow imbalanced-learn

2. Open the notebook
jupyter notebook "Deep_Learning_Approaches_for_Imbalanced_Classification_Comparing_Loss_Functions_and_Architectures_Across_Varying_Imbalance_Ratios.ipynb"

3. Run each cell sequentially

The notebook is structured to guide you from loading data to training models and analyzing results.

Evaluation Metrics

The project uses standard metrics for imbalanced classification:

Precision

Recall

F1 Score

ROC-AUC

Confusion Matrix

These metrics provide deeper insight than accuracy alone.

Research Questions Explored

How do different loss functions behave as imbalance becomes more extreme

Which sampling techniques improve model performance across imbalance ratios

How do neural network architectures respond to weighting and focal losses

What combinations produce the most robust results

Results Summary

A detailed summary is included inside the notebook.
It compares:

Loss functions

Sampling techniques

Architectures

Dataset imbalance scenarios

## Future Work

Possible extensions include:

Testing transformer-based architectures

Using ensemble learning for imbalanced classification

Applying cost-sensitive learning

Integrating advanced synthetic data generators like GAN-based oversampling

## License

This repository is licensed under the MIT License.
Feel free to use, modify, and distribute.
