# Deep Neural Network for Diabetes Prediction

## Project Overview

This project builds a Deep Neural Network using TensorFlow and Keras to perform binary classification on the Pima Indians Diabetes dataset. The goal is to predict whether a patient has diabetes based on medical attributes.

## Dataset

Pima Indians Diabetes Dataset  

Features include glucose level, BMI, age, insulin, etc.  

Target variable: Outcome (0 = No diabetes, 1 = Diabetes)

## Model Architecture

- Sequential Neural Network

- 3 Hidden Layers (64, 32, 16 neurons)

- ReLU activation in hidden layers

- Sigmoid activation in output layer

- Adam optimizer

- Binary Cross-Entropy loss

## Training Strategy

- 60/20/20 train-validation-test split

- StandardScaler for feature scaling

- EarlyStopping to prevent overfitting

- ModelCheckpoint to save best model

## Results

- Accuracy ≈ 79%

- F1 Score ≈ 0.67

- ROC-AUC ≈ 0.82

The ROC-AUC indicates good classification capability for this dataset.

## How to Run

1. Install libraries from requirements.txt

2. Open the notebook

3. Run all cells in order



