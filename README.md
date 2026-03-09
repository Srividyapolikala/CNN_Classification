# CNN Classification

## Project Overview

This project implements a Convolutional Neural Network (CNN) to classify animal images. The model learns patterns from the training dataset and predicts the correct class for new input images.

## Technologies Used

* Python
* TensorFlow
* Keras
* Jupyter Notebook
* NumPy
* Pandas

## Dataset

The dataset contains input data and corresponding labels for training and testing the CNN model.

Files included:

* input.csv – training input data
* labels.csv – training labels
* input_test.csv – testing input data
* labels_test.csv – testing labels

## Model

The CNN model is trained using the training dataset and saved as `model.h5`. The model learns image features using convolutional layers and predicts the class of animals.

## Project Files

* animals.ipynb – main notebook containing model building, training, and evaluation
* model.h5 – trained CNN model
* CSV files – dataset used for training and testing

## Objective

The objective of this project is to demonstrate how Convolutional Neural Networks can be used for image classification tasks in machine learning.

## Future Improvements

* Add a web interface for predictions
* Improve model accuracy with more training data
* Deploy the model using Flask or a web application
