# RAG Chunking Strategies

This project demonstrates different chunking strategies used in Retrieval-Augmented Generation (RAG).  
Chunking is the process of splitting large documents into smaller meaningful pieces before creating embeddings and storing them in a vector database.

## Chunking Methods Covered

- Fixed-size chunking
- Recursive chunking
- Semantic chunking
- Structural / chapter-based chunking

## Project Overview

The notebook reads a PDF document, extracts text using PyMuPDF, and applies multiple chunking techniques.  
Each chunk stores useful metadata such as page number, chunk index, word count, character count, and estimated token count.

## Why Chunking Matters

Large documents cannot be passed directly into an LLM due to context window limits.  
Chunking helps retrieve only the most relevant parts of a document during question answering.

## Folder Structure

```text
rag-chunking-strategies/
│
├── README.md
├── requirements.txt
├── notebooks/
│   └── chunking_strategies_demo.ipynb
└── .gitignore
