# Metal Surface Defect Detection using CNN (PyTorch)

## Overview
This project implements a custom Convolutional Neural Network (CNN) using PyTorch for multi-class classification of metal surface defects.

## Dataset
NEU Metal Surface Defect Dataset
- 6 defect classes
- 1800 grayscale images
- 80–20 train-test split

## Model Architecture
- Conv2D (32 filters, 3x3) + ReLU + MaxPooling
- Conv2D (64 filters, 3x3) + ReLU + MaxPooling
- Fully Connected Layer (128 neurons)
- Output Layer (6 classes)

## Training Configuration
- Loss Function: CrossEntropyLoss
- Optimizer: Adam (lr=0.001)
- Epochs: 10
- Image Size: 128x128

## Results
Achieved near-perfect classification performance on the structured NEU dataset.
Evaluation performed using confusion matrix.

## Technologies Used
- Python
- PyTorch
- NumPy
- Matplotlib
- Scikit-learn
