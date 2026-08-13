# Program 5 - Sentiment Analysis and Zero-Shot Classification

## Aim

To perform sentiment analysis on text reviews and classify a document into predefined categories using zero-shot classification.

## Description

This program demonstrates two Natural Language Processing tasks using Hugging Face Transformers:

1. **Sentiment Analysis** - Determines whether customer reviews express a positive or negative sentiment.
2. **Zero-Shot Classification** - Classifies a document into candidate categories without requiring task-specific training.

The program analyzes two smartphone-related reviews and classifies a document about interest rates and inflation into categories such as Politics, Economy, Sports, and Technology.

## Technologies Used

- Python
- Hugging Face Transformers
- PyTorch
- BART

## Models Used

### Sentiment Analysis

The default sentiment-analysis pipeline model is used.

### Zero-Shot Classification

```text
facebook/bart-large-mnli