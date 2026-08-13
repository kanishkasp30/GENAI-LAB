# Program 1 - Text Generation using GPT-2

## Aim

To generate text using a pre-trained GPT-2 language model with the Hugging Face Transformers library.

## Description

This program uses the GPT-2 pre-trained language model to generate text based on a given input prompt. The `text-generation` pipeline from Hugging Face Transformers is used for text generation.

The program generates two different text sequences from the prompt:

> Artificial Intelligence will transform the future of

Text generation is controlled using parameters such as temperature, top-k, and top-p sampling.

## Technologies Used

- Python
- Hugging Face Transformers
- PyTorch
- GPT-2

## Requirements

Install the required libraries using:

```bash
python -m pip install transformers torch