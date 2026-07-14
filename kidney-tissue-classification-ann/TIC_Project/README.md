# Kidney Tissue Image Classification using ANN

**Developed by Salman Alharbi**

A deep learning project that classifies kidney tissue microscopic images using an Artificial Neural Network (ANN) built with PyTorch, trained on the MedMNIST **TissueMNIST** dataset.

## Overview

This project explores medical image classification using a fully connected ANN (no convolutional layers), covering the full pipeline from data preprocessing to model training and evaluation. It was developed as part of the ANN_CAI321 course.

## Dataset

- **Source:** [MedMNIST](https://medmnist.com/) — TissueMNIST
- **Task:** Multi-class classification of kidney tissue microscopy images
- **Splits:** Train / Validation / Test

## Tech Stack

- Python 3.13
- PyTorch & Torchvision
- MedMNIST
- NumPy, Matplotlib
- Jupyter Notebook
- Git & GitHub (version control)

## Results

| Metric | Score |
|---|---|
| Validation Accuracy | 63.2% |
| Test Accuracy | 63.0% |
| Benchmark (ResNet-18) | ~67.6% |

The ANN achieved results close to the ResNet-18 benchmark despite using no convolutional layers, demonstrating solid performance for a simple feedforward architecture on image data.

## Project Structure

```
TIC_Project/
├── Image_classifi.ipynb   # Main notebook: data prep, training, evaluation
├── main.py
├── pyproject.toml         # Project dependencies
└── README.md
```

## Skills Demonstrated

- Artificial Neural Networks & Deep Learning
- Image classification & data preprocessing
- Model training and performance evaluation
- Collaborative software development with Git/GitHub

## Setup

```bash
git clone <repo-url>
cd TIC_Project
uv sync   # or pip install -r requirements
jupyter notebook Image_classifi.ipynb
```
