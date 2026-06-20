# RAG_GENAI_PROJECT

## Overview

RAG_GENAI_PROJECT is a Retrieval-Augmented Generation (RAG) application built using Python, LangChain, FAISS, and Google Gemini. The system retrieves relevant information from uploaded documents and generates context-aware responses using a Large Language Model (LLM).

## Features

* Document ingestion and processing
* Semantic document chunking
* Vector embeddings generation
* FAISS-based vector storage and similarity search
* Retrieval-Augmented Generation (RAG) pipeline
* Google Gemini integration for response generation
* Modular and scalable project architecture

## Tech Stack

* Python
* LangChain
* FAISS
* Google Gemini
* Vector Embeddings
* Retrieval-Augmented Generation (RAG)

## Project Structure

```text
RAG_GENAI_PROJECT/
│
├── agents/
├── chains/
├── chunkers/
├── embeddings/
├── loaders/
├── memory/
├── prompts/
├── tools/
├── vectorstore/
│
├── app.py
├── config.py
├── config_validator.py
├── requirements.txt
└── README.md
```

## Installation

1. Clone the repository

```bash
git clone https://github.com/rennafemin-creator/RAG_GENAI-PROJECT.git
cd RAG_GENAI-PROJECT
```

2. Create a virtual environment

```bash
python -m venv env
```

3. Activate the environment

Windows PowerShell:

```bash
env\Scripts\Activate.ps1
```

Windows CMD:

```bash
env\Scripts\activate.bat
```

4. Install dependencies

```bash
pip install -r requirements.txt
```

## Configuration

Create a `.env` file and add the required API keys:

```env
GOOGLE_API_KEY=your_api_key
OPENAI_API_KEY=your_api_key
```

## Usage

Run the application:

```bash
python app.py
```

## Future Enhancements

* Multi-document support
* Conversation memory
* Web-based user interface
* Advanced retrieval strategies
* Support for additional LLM providers

## Author

Renna Femin
B.Tech Computer Science (2025)
Data Science & AI Enthusiast
