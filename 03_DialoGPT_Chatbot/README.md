# Program 3 - Conversational Chatbot using DialoGPT

## Aim

To implement a conversational chatbot using the pre-trained Microsoft DialoGPT-medium language model.

## Description

This program implements a conversational chatbot using the DialoGPT-medium model from Microsoft. The Hugging Face Transformers library is used to load the tokenizer and model.

The chatbot accepts user input, maintains the conversation history, and generates responses using the language model.

The program allows the user to enter up to five messages and provides a generated response for each input.

The user can also type `quit` to terminate the conversation.

## Technologies Used

- Python
- Hugging Face Transformers
- PyTorch
- Microsoft DialoGPT-medium

## Requirements

Install the required libraries using:

```bash
python -m pip install transformers torch