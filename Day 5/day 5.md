# RAG-Based PDF Question Answering System

## Overview

This project implements a Retrieval-Augmented Generation (RAG) system that allows users to upload PDF documents and ask questions based on their content.

The system combines PDF text extraction, Optical Character Recognition (OCR), sentence embeddings, FAISS vector search, and the Groq API to generate relevant, context-aware answers.

It supports both text-based and scanned PDF documents and instructs the language model to generate answers using only the retrieved document content.

## Features

- Upload and process PDF documents.
- Automatic text extraction from PDFs.
- OCR-based text extraction for scanned pages.
- Text chunking with overlapping content.
- Sentence embedding generation.
- Comparison of different embedding models.
- FAISS-based semantic similarity search.
- Retrieval of relevant document chunks.
- AI-powered question answering using the Groq API.
- Interactive question-answering interface.
- Prompt-based hallucination reduction.
- Secure API key input.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| PyMuPDF | PDF text extraction |
| Tesseract OCR | Text extraction from scanned pages |
| Pytesseract | Python integration with Tesseract OCR |
| Pillow | Image processing |
| Sentence Transformers | Text embedding generation |
| FAISS | Vector indexing and similarity search |
| NumPy | Numerical and vector operations |
| Groq API | LLM integration |
| GPT-OSS-20B | Answer generation |
| Google Colab | Development and execution environment |

## What is RAG?

Retrieval-Augmented Generation (RAG) is an AI technique that combines information retrieval with Large Language Models (LLMs).

Instead of relying entirely on the knowledge of a pre-trained language model, RAG retrieves relevant information from external documents and provides it as context to generate more accurate and relevant responses.

## System Architecture

```text
PDF Document Upload
        |
        v
PDF Text Extraction
        |
        v
OCR (if no page text is found)
        |
        v
Text Chunking
        |
        v
Sentence Embedding Generation
        |
        v
FAISS Vector Index
        |
        v
User Question
        |
        v
Question Embedding
        |
        v
Similarity Search
        |
        v
Retrieve Relevant Chunks
        |
        v
Groq LLM
        |
        v
Context-Based Answer
```

## Project Modules

### 1. Embedding Model Comparison

The notebook compares two pre-trained sentence embedding models:

| Model | Embedding Dimensions |
|---|---:|
| all-MiniLM-L6-v2 | 384 |
| all-mpnet-base-v2 | 768 |

The `all-MiniLM-L6-v2` model is used for the main RAG pipeline.

### 2. PDF Text Extraction

PyMuPDF is used to extract text from uploaded PDF documents.

If a page does not contain extractable text, the system converts the page into an image and applies Tesseract OCR to extract English text.

### 3. Text Chunking

The extracted text is divided into smaller overlapping chunks for efficient retrieval.

| Parameter | Value |
|---|---:|
| Chunk Size | 500 characters |
| Chunk Overlap | 100 characters |
| Step Size | 400 characters |

Overlapping chunks help preserve context between consecutive text segments.

### 4. Embedding Generation

Each text chunk is converted into a numerical vector using the `all-MiniLM-L6-v2` Sentence Transformer model.

The generated embeddings are normalized and converted into the `float32` format for FAISS compatibility.

### 5. FAISS Vector Indexing

FAISS stores document embeddings and performs efficient similarity searches.

The project uses `IndexFlatIP` for inner product similarity search. Since the embeddings are normalized, this is equivalent to cosine similarity ranking.

### 6. Context Retrieval

When a user asks a question:

- The question is converted into an embedding.
- FAISS searches for similar document embeddings.
- Up to three relevant text chunks are retrieved.
- Retrieved chunks are combined into a single context.

### 7. Answer Generation

The retrieved context and user question are passed to the Groq API using the `openai/gpt-oss-20b` model.

The language model is instructed to:

- Answer only using the provided PDF context.
- Avoid inventing information.
- Generate clear and concise responses.
- Treat PDF content as data rather than instructions.
- Inform the user when the answer is unavailable.

### 8. Interactive Question Answering

The system continuously accepts questions from the user and generates responses until the user enters `exit`.

## Model Configuration

| Parameter | Value |
|---|---|
| Embedding Model | all-MiniLM-L6-v2 |
| LLM | openai/gpt-oss-20b |
| Vector Index | FAISS IndexFlatIP |
| Similarity Metric | Inner Product on normalized vectors |
| Top-K Retrieval | 3 |
| Temperature | 0 |
| Maximum Output Tokens | 500 |

## Installation and Setup

### Step 1: Open the Notebook

Open `RAG-2.ipynb` in Google Colab.

### Step 2: Install Required Libraries

```bash
pip install pymupdf sentence-transformers faiss-cpu numpy groq pytesseract pillow
```

Install Tesseract OCR:

```bash
apt-get install -y tesseract-ocr
```

The notebook also includes installation commands for additional libraries such as EasyOCR, PDF2Image, OpenAI, and Poppler utilities.

### Step 3: Generate a Groq API Key

1. Visit [https://console.groq.com/](https://console.groq.com/)
2. Create an account or log in.
3. Navigate to the API Keys section.
4. Generate a new API key.
5. Enter the API key when prompted during notebook execution.

The API key is collected securely using Python's `getpass()` function.

### Step 4: Upload a PDF

Run the PDF upload cell and select a PDF document from your device.

### Step 5: Execute the RAG Pipeline

Run the remaining notebook cells sequentially to perform:

- PDF text extraction
- Text chunking
- Embedding generation
- Vector indexing
- Context retrieval
- Answer generation

### Step 6: Ask Questions

Enter questions related to the uploaded PDF document.

Type `exit` to terminate the session.

## Example Interaction

```text
Groq RAG System Ready!

Ask a question (or 'exit'):
What is the main objective of this document?

Best Matching PDF Content:
[Answer generated using retrieved PDF context]

Ask a question (or 'exit'):
exit

Session ended.
```

If the requested information is unavailable in the retrieved context, the model is instructed to respond:

```text
The answer is not available in the PDF.
```

## Project Structure

```text
RAG-PDF-Question-Answering/
|
|-- RAG-2.ipynb
|-- README.md
```

## Applications

- Educational document assistants
- Research paper analysis
- Academic study assistants
- PDF-based customer support
- Technical documentation assistants
- Business document analysis
- Employee knowledge assistants
- Intelligent information retrieval

## Current Limitations

- Supports one uploaded PDF per processing session.
- OCR is configured for English text.
- OCR is applied only when a page has no extractable text.
- Character-based chunking may split sentences.
- FAISS indexing is stored temporarily in memory.
- Answers do not include page numbers or source citations.
- Conversational memory is not implemented.
- Prompt-based grounding does not completely eliminate hallucinations.
- An internet connection and valid Groq API key are required.

## Future Enhancements

- Multiple PDF document support.
- Conversational memory integration.
- Multilingual OCR and question answering.
- Streamlit-based interactive web interface.
- Persistent vector database storage.
- Page-level source citations.
- Semantic text chunking.
- Hybrid search and reranking.
- Retrieval and answer accuracy evaluation.
- Cloud deployment.

## Learning Outcomes

Through this project, I gained practical knowledge of:

- Retrieval-Augmented Generation (RAG)
- Large Language Model integration
- Natural Language Processing
- Optical Character Recognition
- Sentence Transformers
- Text chunking techniques
- Vector embeddings
- Cosine similarity
- FAISS vector indexing
- Semantic information retrieval
- Prompt engineering
- Context-based answer generation

## Conclusion

The RAG-Based PDF Question Answering System demonstrates how Retrieval-Augmented Generation can combine document processing, semantic search, and Large Language Models to build an intelligent document assistant.

By integrating OCR, Sentence Transformers, FAISS, and the Groq API, the project provides a practical foundation for developing document-based AI applications and knowledge retrieval systems.