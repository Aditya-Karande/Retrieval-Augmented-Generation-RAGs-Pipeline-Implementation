# 🧠 RAG Pipeline Implementation

A beginner-friendly implementation of a Retrieval-Augmented Generation (RAG) pipeline using LangChain, ChromaDB, Sentence Transformers, and Groq.

This project demonstrates how modern AI systems retrieve relevant information from documents before generating responses.

---

## 🚀 Features

- PDF Document Ingestion
- Text Cleaning & Preprocessing
- Recursive Text Chunking
- Embedding Generation
- ChromaDB Vector Storage
- Semantic Search & Retrieval
- Similarity Score Filtering
- Prompt Engineering
- Response Generation using Groq
- Response Post-Processing

---

## 🏗️ Workflow

```text
PDF Documents
      ↓
Text Cleaning
      ↓
Chunking
      ↓
Embedding Generation
      ↓
ChromaDB Vector Store
      ↓
Semantic Retrieval
      ↓
Context Construction
      ↓
Prompt Generation
      ↓
LLM Response
      ↓
Output Cleaning
```

---

## 🛠️ Tech Stack

- Python
- LangChain
- ChromaDB
- Sentence Transformers
- Groq API
- Jupyter Notebook

---

## 📂 Pipeline Components

### 1. PDF Ingestion
- Load PDF documents
- Extract text content
- Clean and normalize text

### 2. Chunking
- Split documents into smaller chunks
- Maintain chunk overlap for context preservation

### 3. Embedding Generation
- Convert text chunks into vector embeddings
- Use Sentence Transformers for semantic representation

### 4. Vector Storage
- Store embeddings in ChromaDB
- Enable efficient similarity search

### 5. Retrieval
- Convert user query into embeddings
- Perform semantic search
- Filter low-quality results using similarity thresholds

### 6. Generation
- Build context from retrieved chunks
- Create structured prompts
- Generate grounded answers using Groq LLM

### 7. Response Cleaning
- Remove unnecessary model outputs
- Return clean and readable responses

---

## 📚 What I Learned

Through this project, I learned:

- Retrieval-Augmented Generation (RAG)
- PDF Processing
- Text Chunking Strategies
- Embedding Models
- Vector Databases
- Semantic Search
- Prompt Engineering
- LLM Integration
- Context-Aware Response Generation

---

## 🔮 Future Improvements

- Multi-PDF Support
- PDF Summarization
- Source Citations
- Conversation Memory
- FastAPI Backend
- React Frontend
- Local LLM Support using Ollama

---

## ⚠️ Setup

Create a `.env` file:

```env
GROQ_API_KEY=your_api_key_here
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## 🙏 Acknowledgement

This project was built as part of my Generative AI learning journey to understand how modern AI assistants retrieve relevant context before generating responses.