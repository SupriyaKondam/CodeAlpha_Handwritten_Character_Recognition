# Handwritten Character Recognition using CNN

## Overview

This project was completed as part of the **CodeAlpha Machine Learning Internship (Task 3)**.

The goal of this project is to recognize handwritten digits using a **Convolutional Neural Network (CNN)**. The model is trained on the **MNIST dataset**, which contains thousands of handwritten digit images. After training, the model can accurately predict digits from 0 to 9.

---

## Objective

The objective of this project is to build a deep learning model that can classify handwritten digit images with high accuracy using Convolutional Neural Networks.

---

## Dataset

This project uses the MNIST Handwritten Digits Dataset provided by TensorFlow/Keras.

- Training Images: 60,000
- Testing Images: 10,000
- Image Size: 28 × 28 pixels
- Number of Classes: 10 (Digits 0–9)

The dataset is loaded directly from the TensorFlow/Keras library.



## Technologies Used

- Python
- Google Colab
- TensorFlow
- Keras
- NumPy
- Matplotlib

---

## Model Architecture

The handwritten digit recognition model consists of:

- Convolutional Layers (CNN)
- Max Pooling Layers
- Flatten Layer
- Dense Hidden Layer
- Softmax Output Layer

---

## Project Workflow

- Import required libraries
- Load the MNIST dataset
- Visualize sample images
- Preprocess the data
- Build the CNN model
- Train the model
- Evaluate model performance
- Predict handwritten digits

---

## Results

The CNN model successfully learned the handwritten digit patterns and achieved high accuracy on the test dataset. The predictions demonstrate that CNN is an effective approach for handwritten digit recognition.

---

## Future Improvements

- Train on larger handwritten character datasets such as EMNIST.
- Extend the model to recognize handwritten letters and words.
- Deploy the trained model as a web application using Streamlit or Flask.

---

## Author

**Kondam Supriya**

CodeAlpha Machine Learning Internship