# distilbert-sentiment-analysis

# Tweet Sentiment Classification with DistilBERT

Fine-tuning a pre-trained `distilbert-base-uncased` model with Hugging Face `Transformers` and `PyTorch` on the Twitter US Airline Sentiment dataset (14,640 tweets across negative, neutral, and positive classes).

## Stack
- Python, PyTorch, Hugging Face Transformers (`DistilBertForSequenceClassification`, `Trainer`)
- `pandas`, `scikit-learn`

## How to Run
Open `sentiment_distilbert.ipynb` (or your notebook filename) in **Google Colab** with a GPU runtime (`Runtime > Change runtime type > T4 GPU`) and run all cells sequentially.
