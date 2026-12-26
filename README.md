# MNIST Handwritten Digit Classification using ANN

## Project Overview

This project implements a **Handwritten Digit Classification system using an Artificial Neural Network (ANN)** with TensorFlow and Keras. The model is trained on the MNIST dataset to recognize handwritten digits from 0 to 9.

The project covers image data preprocessing, neural network architecture design, model training, prediction, and performance evaluation.

## Problem Statement

The objective is to develop a deep learning model that can identify handwritten numerical digits from grayscale images. Given an input image of a handwritten digit, the model predicts the corresponding class between 0 and 9.

## Dataset Description

The project uses the **MNIST dataset**, which contains 70,000 grayscale images of handwritten digits.

| Attribute | Description |
|---|---|
| Dataset | MNIST |
| Training images | 60,000 |
| Testing images | 10,000 |
| Image dimensions | 28 × 28 pixels |
| Color format | Grayscale |
| Target classes | 0–9 |
| Input features after flattening | 784 |

The dataset is loaded directly using `tensorflow.keras.datasets.mnist.load_data()`.

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. **Dataset Loading:** Load the MNIST dataset using Keras.
2. **Data Visualization:** Display sample handwritten digit images using Matplotlib.
3. **Normalization:** Scale pixel values from the range 0–255 to 0–1.
4. **Model Architecture:** Build a Sequential Artificial Neural Network.
5. **Model Compilation:** Use Adam optimizer, Sparse Categorical Crossentropy loss, and accuracy as the evaluation metric.
6. **Model Training:** Train the network for 10 epochs with a validation split of 20%.
7. **Prediction:** Generate class probabilities and select the digit with the highest probability.
8. **Evaluation:** Evaluate predictions using accuracy score on the test dataset.

## ANN Model Architecture

The neural network consists of the following layers:

| Layer | Configuration |
|---|---|
| Input | 28 × 28 image |
| Flatten | 784 features |
| Hidden Dense Layer | 128 neurons, ReLU activation |
| Output Dense Layer | 10 neurons, Softmax activation |

### Architecture Flow

```text
Input Image (28 × 28)
        ↓
Flatten Layer (784)
        ↓
Dense Layer (128 neurons)
Activation: ReLU
        ↓
Output Layer (10 neurons)
Activation: Softmax
        ↓
Predicted Digit (0–9)
```

## Model Training

- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy
- Evaluation Metric: Accuracy
- Epochs: 10
- Validation Split: 20%

## Model Performance

The trained ANN achieved the following results:

| Metric | Result |
|---|---:|
| Test Accuracy | **97.54%** |
| Training Epochs | 10 |
| Validation Accuracy (final epoch) | 97.59% |

The model demonstrates effective handwritten digit classification on the MNIST test dataset.

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/Tanishq-Kaushik-123/MNIST-Digit-Classification.git
```

### 2. Navigate to the project directory

```bash
cd MNIST-Digit-Classification
```

### 3. Install the required libraries

```bash
pip install tensorflow numpy matplotlib scikit-learn jupyter
```

### 4. Run the notebook

```bash
jupyter notebook
```

Open `MNIST_Classification.ipynb` and execute the cells.

## Future Improvements

- Experiment with deeper neural network architectures.
- Implement Convolutional Neural Networks (CNNs) for image-based feature extraction.
- Tune hyperparameters to improve model performance.
- Explore dropout and other regularization techniques.