# Fake News Detector

A machine learning micro-project built in Python that classifies news articles/headlines as real or fake through a clean web frontend.

## Dataset
- Sourced from [Kaggle — Fake News Detection Datasets](https://www.kaggle.com/datasets/emineyetm/fake-news-detection-datasets) (`Fake.csv` and `True.csv`, covering political and world news articles).
- Excluded from this repository via `.gitignore` (`*.csv`); download both files locally before training or running evaluation.

## Features
- Text classification pipeline powered by Python and PyTorch
- Interactive frontend interface for testing sample headlines and articles
- Clear modular structure separating preprocessing/model logic from the UI

## Setup & Usage
1. Clone the repository and install dependencies (large datasets and trained model weights are excluded via `.gitignore`).
2. Download `Fake.csv` and `True.csv` from Kaggle and place them in the expected local directory if running training/inference locally.
3. Launch the application script to open the frontend and test samples.
