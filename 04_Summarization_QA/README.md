# Program 4 - Text Summarization and Question Answering

## Aim

To perform text summarization and question answering using pre-trained transformer models from Hugging Face.

## Description

This program demonstrates two Natural Language Processing tasks:

1. **Text Summarization** - The BART Large CNN model is used to generate a concise summary of an input article.
2. **Question Answering** - The DistilBERT model fine-tuned on the SQuAD dataset is used to answer a question based on the given context.

The program uses the Hugging Face Transformers pipeline API to perform both tasks.

## Technologies Used

- Python
- Hugging Face Transformers
- PyTorch
- BART Large CNN
- DistilBERT

## Models Used

### Summarization

```text
facebook/bart-large-cnn