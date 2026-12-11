# nn_from_scratch

A binary classification project implementing a two-layer neural network from scratch using NumPy, without using deep-learning frameworks.

## Objective
To build a neural network that classifies breast tumours as malignant or benign using the Breast Cancer Wisconsin dataset.

## Neural Network Architecture

The project implements a two-layer neural network:

Input Layer (30 neurons)
        |
        v
Hidden Layer (16 neurons)
        |
      ReLU
        |
        v
Output Layer (1 neuron)
        |
     Sigmoid
        |
        v
Prediction (0 or 1)