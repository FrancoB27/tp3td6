# TP3 - Satellite Image Classification

University group project for the course **Tecnología Digital VI - Artificial Intelligence** at Universidad Torcuato Di Tella (UTDT).

## Overview

This project focuses on satellite image classification using Deep Learning techniques and Convolutional Neural Networks (CNNs).

Using the EuroSAT RGB dataset, the objective is to classify satellite images into ten land-use and land-cover categories.

The project explores different neural network architectures, comparing a custom CNN trained from scratch against a pretrained ResNet18 using Transfer Learning.

## Dataset

The project uses the **EuroSAT RGB** dataset, consisting of 27,000 satellite images (64 × 64 pixels) across ten classes:

- AnnualCrop
- Forest
- HerbaceousVegetation
- Highway
- Industrial
- Pasture
- PermanentCrop
- Residential
- River
- SeaLake

The dataset is divided into:
- 70% Training
- 15% Validation
- 15% Testing

## Project Contents

### 1. Custom CNN Architecture

- Design and implementation of a custom Convolutional Neural Network.
- Three convolutional blocks with Batch Normalization, LeakyReLU and Pooling.
- Dropout regularization.
- Training from scratch without pretrained weights.
- Monitoring of training and validation loss and accuracy.
- Gradient flow analysis.

### 2. Hyperparameter Optimization

- Hyperparameter search using Optuna.
- Comparison of SGD and Adam optimizers.
- Optimization of learning rate, weight decay, dropout, pooling and data augmentation strategies.
- Bayesian optimization using TPE.
- Early stopping of unpromising trials through pruning.

### 3. Transfer Learning

- Implementation of a pretrained ResNet18 model using ImageNet weights.
- Adaptation of the final classification layer for the ten EuroSAT classes.
- Fine-tuning of the final convolutional block and classifier.
- Hyperparameter optimization for the fine-tuning process.
- Comparison against the custom CNN.

### 4. Latent Space Analysis

- Feature extraction from the trained CNN.
- Dimensionality reduction using Principal Component Analysis (PCA).
- t-SNE visualization of learned feature representations.
- Analysis of class clusters and misclassified images.
- Silhouette score evaluation.

## Results

Final test performance:

| Model | Test Accuracy | Test Loss |
|---|---:|---:|
| Custom CNN | 95.83% | 0.1259 |
| ResNet18 (Transfer Learning) | 97.09% | 0.0880 |

The pretrained ResNet18 achieved better classification performance and faster convergence compared to the custom CNN.

## Technologies & Libraries

- Python
- PyTorch
- Torchvision
- Scikit-learn
- Optuna
- NumPy
- Pandas
- Matplotlib
- KaggleHub
- Google Colab

## Academic Context

Developed as part of a university group assignment at Universidad Torcuato Di Tella.
