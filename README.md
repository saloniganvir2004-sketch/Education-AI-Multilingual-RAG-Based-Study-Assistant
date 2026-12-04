# EduNexus AI

### Multilingual RAG-Based Study Assistant

## Overview

EduNexus AI is a multilingual Retrieval-Augmented Generation (RAG) based educational assistant that enables students to ask questions from uploaded study materials. The system supports English, Hindi, and Hinglish queries and retrieves relevant information from uploaded documents before generating accurate, context-aware answers using OpenAI models.

## Project Preview

![EduNexus AI](frontend/public/screenshots/edunexus-ai-banner.png)


The project consists of a FastAPI backend and a React frontend, using PostgreSQL with pgvector for semantic search and Redis for caching.

---

# Features

- AI-powered educational question answering
- Retrieval-Augmented Generation (RAG)
- Multilingual support (English, Hindi, Hinglish)
- PDF, DOCX and TXT upload support
- Audio transcription
- OCR support for scanned documents
- Semantic vector search using pgvector
- Redis caching
- Conversation memory
- Follow-up question handling
- Background task processing
- QA pair storage
- Automatic translation pipeline
- Interactive Swagger API documentation

---

# Technology Stack

## Backend

- Python 3.13
- FastAPI
- PostgreSQL
- pgvector
- Redis
- OpenAI API
- AssemblyAI
- PyMuPDF
- python-docx
- pytesseract
- pdf2image
- SQLAlchemy
- Uvicorn

## Frontend

- React
- Vite
- Tailwind CSS
- React Router

---

# Project Structure

```text
education-ai/
│
├── backend/
│   ├── api.py
│   ├── launcher.py
│   ├── config.py
│   ├── database.py
│   ├── cache.py
│   ├── embeddings.py
│   ├── vector_store.py
│   ├── retriever.py
│   ├── translator.py
│   ├── answer_translator.py
│   ├── task_db.py
│   ├── qa_db.py
│   ├── conversation_db.py
│   ├── upload_api.py
│   ├── voice_api.py
│   ├── file_processor.py
│   ├── transcriber.py
│   ├── unanswered_db.py
│   ├── requirements.txt
│   ├── .env.example
│   └── README.md
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.js
│
├── uploads/
├── .gitignore
└── README.md
```

---

# Prerequisites

- Python 3.13 or above
- Node.js 18 or above
- PostgreSQL 15+
- Redis
- Tesseract OCR

---

# Backend Setup

Create a virtual environment:

```bash
cd backend
python -m venv venv
```

Activate it.

### macOS/Linux

```bash
source venv/bin/activate
```

### Windows

```bash
venv\Scripts\activate
```

Install dependencies.

```bash
pip install -r requirements.txt
```

Copy the environment file.

```bash
cp .env.example .env
```

Create the PostgreSQL database.

```sql
CREATE DATABASE education_ai;
```

Enable pgvector.

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

Start the backend.

```bash
uvicorn api:app --reload
```
---
# Frontend Setup

Navigate to the frontend directory.

```bash
cd frontend
```

Install dependencies.

```bash
npm install
```

Start the development server.

```bash
npm run dev
```

The frontend will run at:

```
http://localhost:5173
```

---

# Environment Variables

Copy the example environment file.

```bash
cp .env.example .env
```

Configure the following variables:

```env
OPENAI_API_KEY=

ASSEMBLYAI_API_KEY=

POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DB=education_ai
POSTGRES_USER=postgres
POSTGRES_PASSWORD=

REDIS_HOST=localhost
REDIS_PORT=6379

TOP_K=10
FINAL_CONTEXT_CHUNKS=5

LLM_MODEL=gpt-5-nano
EMBEDDING_MODEL=text-embedding-3-small
```

---

# Running the Application

Start the backend.

```bash
cd backend
uvicorn api:app --reload
```

Start the frontend.

```bash
cd frontend
npm run dev
```

Open your browser.

Frontend:

```
http://localhost:5173
```

Backend API:

```
http://127.0.0.1:8000
```

Swagger Documentation:

```
http://127.0.0.1:8000/docs
```

---

# API Overview

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/upload` | POST | Upload study material |
| `/ask` | POST | Ask a text question |
| `/ask-voice` | POST | Ask a voice question |
| `/task/{task_id}` | GET | Retrieve task status and answer |
| `/docs` | GET | Swagger API Documentation |

---

# System Workflow

### Upload Pipeline

1. Upload study material.
2. Extract text from the uploaded file.
3. Perform OCR if required.
4. Split text into chunks.
5. Generate embeddings.
6. Store vectors inside PostgreSQL using pgvector.

### Question Answering Pipeline

1. User submits a question.
2. Language is detected automatically.
3. Question is translated to English internally.
4. QA database is searched.
5. Redis cache is checked.
6. Relevant chunks are retrieved using semantic search.
7. OpenAI generates the response using retrieved context.
8. Response is translated back to the original language.
9. QA pair is stored for future retrieval.

---

# Supported Languages

- English
- Hindi
- Hinglish

---

# Security

To protect sensitive information, the following files and folders are excluded from version control:

- `.env`
- `uploads/`
- `node_modules/`
- `venv/`
- `__pycache__/`
- Database dumps
- Redis dump files

Never commit API keys or other sensitive credentials to GitHub.

---

# Performance Optimizations

- Redis caching for repeated queries
- Semantic retrieval using pgvector
- Conversation-aware follow-up handling
- QA pair reuse for instant responses
- Multilingual translation pipeline
- Background task processing for long-running requests

---

# Future Enhancements

- Subject-wise document organization
- Topic-wise retrieval
- Editable QA pair management
- Confidence score visualization
- Background worker queue
- Advanced analytics dashboard
- Real-time task progress tracking
- Quiz generation
- Automatic notes generation
- Mind map generation

---

# Contributing

1. Fork the repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push your branch.
5. Create a Pull Request.

---

# License

This project has been developed for educational and academic purposes.

---

# Author

**Saloni Ganvir**

M.Sc. Artificial Intelligence & Data Analytics

Amity University Uttar Pradesh, Noida

---

## Contact

For queries or collaboration, please connect through GitHub or LinkedIn.

---

## Acknowledgements

- OpenAI
- FastAPI
- PostgreSQL
- pgvector
- Redis
- AssemblyAI
- React
- Tailwind CSS

---

⭐ If you found this project useful, consider giving the repository a star.