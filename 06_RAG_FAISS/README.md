# Program 6 - Retrieval-Augmented Generation using FAISS

## Aim

To implement a simple Retrieval-Augmented Generation (RAG) system using sentence embeddings, FAISS similarity search, and the FLAN-T5 text generation model.

## Description

This program demonstrates the basic workflow of Retrieval-Augmented Generation.

A small knowledge base containing four documents is created first. Sentence Transformers are then used to convert the documents into numerical embeddings.

FAISS is used to create a vector index and perform similarity search. When a query is provided, the two most relevant documents are retrieved from the knowledge base.

The retrieved information is then combined with the query to create an augmented prompt. The FLAN-T5 model generates an answer using the retrieved context.

## Technologies Used

- Python
- Sentence Transformers
- FAISS
- NumPy
- Hugging Face Transformers
- PyTorch
- FLAN-T5

## Models Used

### Embedding Model

```text
all-MiniLM-L6-v2