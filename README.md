# Deep Learning Notebooks

A collection of hands-on deep learning notebooks implementing core neural network architectures from scratch using PyTorch.

## Overview

This repository contains interactive Jupyter notebooks that demonstrate the implementation and training of fundamental deep learning architectures. Each notebook provides a complete, self-contained workflow—from data loading and model definition to training, evaluation, and visualization.

## Description 

| Notebook | Architecture | Description |
|----------|-------------|-------------|
| `MLP.ipynb` | Multi-Layer Perceptron | Fully connected neural network for MNIST classfication |
| `CNN.ipynb` | Convolutional Neural Network | Feature extraction via convolutional layers for CIFAR-10 image recognition |
| `ResNet.ipynb` | Residual Network | 18-Layer Deep network with skip connections to mitigate vanishing gradients |

## Usage

Run as a Jupyter Notebook on Google Collab or local machine


## Key Features

- **From-scratch implementations** — Build architectures manually to understand internal mechanics
- **GPU-accelerated training** — Leverage CUDA-enabled GPUs for faster computation
- **Visualization tools** — Track loss curves, accuracy metrics, and sample predictions
- **Modular code** — Easy to extend and experiment with hyperparameters

## Results

| Architecture | Accuracy | Dataset |
| -------------|----------|---------|
| MLP | 97.00% | MNIST |
| CNN | 68.40% | CIFAR-10 |
| ResNet | 88.91% | CIFAR-10 |
