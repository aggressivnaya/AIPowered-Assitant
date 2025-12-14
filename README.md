# AI Personal Knowledge & Decision Assistant

An AI-powered backend service that **understands, analyzes, and reasons over your personal data** (notes, documents, logs, ideas) to provide **semantic search, summaries, insights, and decision support**.

Think of it as **ChatGPT + analytics for your own data**, built with clean architecture and real-world AI techniques.

---

## 🚀 Key Features

* 📄 Upload and ingest text files (notes, PDFs, docs, logs)
* 🔍 Semantic search (meaning-based, not keyword-based)
* 🧠 Ask natural-language questions about your data
* 🔗 Automatic linking of related ideas
* 📊 Insight generation (patterns, trends, recurring topics)
* 🧩 Modular AI design (swap models easily)
* 🏗️ Clean layered architecture (API / Application / Domain / Infrastructure)

---

## 🧠 Core AI Concepts Used

* **Embeddings** – Convert text into vectors that represent meaning
* **Vector Search** – Retrieve relevant content using similarity search
* **RAG (Retrieval-Augmented Generation)** – Combine search + LLM reasoning
* **NLP Analysis** – Topic detection, sentiment, keyword extraction
* **LLMs** – Summaries, explanations, and insights

---

## 🏗️ Architecture

This project uses a **Layered Architecture** for clarity, testability, and scalability.

```
API Layer
├── Handles HTTP requests, validation, auth
│
Application Layer
├── Use cases & orchestration logic
│
Domain Layer
├── Core business logic & models
│
Infrastructure Layer
├── Databases, AI models, vector stores, parsers
```

### Why layered?

* Clean separation of concerns
* AI providers can be swapped easily
* Business logic is framework-independent
* Easy to extend into a SaaS or UI app

---

## 📁 Project Structure

```
app/
├── api/
│   ├── routes/
│   │   ├── documents.py
│   │   ├── queries.py
│   │   └── insights.py
│   └── dependencies.py
│
├── application/
│   ├── use_cases/
│   │   ├── ingest_document.py
│   │   ├── ask_question.py
│   │   └── generate_insights.py
│   └── services/
│       ├── embedding_service.py
│       ├── llm_service.py
│       └── analysis_service.py
│
├── domain/
│   ├── models/
│   │   ├── document.py
│   │   ├── insight.py
│   │   └── query.py
│   └── logic/
│       ├── chunking.py
│       └── scoring.py
│
├── infrastructure/
│   ├── ai/
│   │   ├── llm_client.py
│   │   └── embeddings.py
│   ├── vector_store/
│   │   ├── chroma.py
│   │   └── faiss.py
│   ├── db/
│   │   ├── models.py
│   │   └── session.py
│   └── parsers/
│       ├── pdf.py
│       └── text.py
│
├── config/
│   └── settings.py
│
└── main.py
```

---

## 🧰 Tech Stack

### Backend

* **Python 3.10+**
* **FastAPI** – API layer
* **Pydantic** – Validation & schemas

### AI & NLP

* **sentence-transformers** – Embeddings
* **FAISS** or **ChromaDB** – Vector search
* **OpenAI** or **Ollama** – LLMs
* **spaCy / NLTK** – NLP processing
* **BERTopic** (optional) – Topic modeling

### Data

* **SQLite** (dev) / **PostgreSQL** (prod)
* **SQLAlchemy** – ORM

---

## 🔄 Data & AI Flow (RAG)

1. User uploads document
2. Text is parsed and cleaned
3. Document is chunked
4. Embeddings are generated
5. Chunks are stored in vector DB
6. User asks a question
7. Relevant chunks are retrieved
8. LLM generates a grounded answer
9. Insight is stored and returned

---

## ▶️ Running the Project

### 1. Clone the repository

```bash
git clone https://github.com/your-username/ai-knowledge-assistant.git
cd ai-knowledge-assistant
```

### 2. Create virtual environment

```bash
python -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the server

```bash
uvicorn app.main:app --reload
```

API will be available at:

```
http://localhost:8000
```

Swagger docs:

```
http://localhost:8000/docs
```

---

## 🧪 Example Use Cases

* "Summarize everything related to security"
* "What topics do I write about the most?"
* "Find similar ideas to this note"
* "What problems keep repeating in my logs?"
* "Give insights based on the last 30 days"

---

## 🧠 Future Enhancements

* Web UI (React)
* User authentication
* Timeline & trend visualization
* Local-first mode
* Multi-user support
* Docker & deployment setup
* Scheduled insight generation

---

## 🎯 Why This Project Matters

This is **not a toy AI project**.

It demonstrates:

* Real-world AI usage (RAG)
* Backend system design
* Clean architecture
* Scalable foundations
* Practical ML + LLM integration

Perfect for:

* Portfolio
* Learning AI systems
* Expanding into a SaaS product
