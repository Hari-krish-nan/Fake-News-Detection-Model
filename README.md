# Fake News Detector

A machine learning micro-project built in Python and PyTorch that classifies news articles and headlines as real or fake using a fine-tuned `distilbert-base-uncased` model paired with a Gradio web interface (`Fake_news_detector.ipynb`).

## Dataset
- Sourced from [Kaggle — Fake News Detection Datasets](https://www.kaggle.com/datasets/emineyetm/fake-news-detection-datasets) (`Fake.csv` and `True.csv`, covering political and world news articles).
- Excluded from this repository via `.gitignore` (`*.csv`); download both files locally before training or running evaluation.

## Model & Results
- Balanced sample of `2,000` rows (`1,000` Fake, `1,000` Real), split `80/20` (`random_state=42`)
- Tokenizer/Model: `distilbert-base-uncased` (`max_length=128`, `batch_size=16`, `lr=5e-5`, `2` epochs)
- Test metrics: `0.9975` accuracy, `1.0000` precision, `0.9950` recall, `0.9975` F1

## Scope & Limitations
- Near-perfect test scores likely reflect dataset/source artifacts (such as Reuters datelines in `True.csv` and sensationalized phrasing in `Fake.csv`) rather than verified real-world generalization.
- Trained and evaluated on a small balanced subset without a separate validation split.

## Setup & Usage
1. Open `Fake_news_detector.ipynb` (Colab GPU recommended).
2. Install dependencies:
   ```bash
   pip install torch transformers scikit-learn pandas gradio
