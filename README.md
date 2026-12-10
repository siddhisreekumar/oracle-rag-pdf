# 📄🤖 Oracle RAG Assistant

A Retrieval-Augmented Generation (RAG) application powered by **Oracle AI Vector Database**, **OpenAI**, and **LangChain**.
Users can upload a **PDF** or scrape a **webpage**, store the extracted content in a vector database, and ask natural language questions with accurate, source-grounded answers.

---

## 🖼️ Application Preview

![Oracle RAG Assistant UI 1](Oracle_Rag_1.jpeg)
![Oracle RAG Assistant UI 2](Oracle_Rag_2.png)
![Oracle RAG Assistant UI 3](Oracle_Rag_3.png)

---

## 🚀 Features

### 🧩 Multi-Source Document Ingestion
- 📄 **PDF ingestion** (automatic text extraction & chunking)
- 🌐 **Webpage ingestion** (URL scraping and content extraction)

### 🧠 AI-Powered Search
- Embeds text using **OpenAI text-embedding-3-small**
- Stores embeddings in **Oracle AI Vector Search**
- Fast semantic retrieval using **HNSW vector index**

### 🤖 RAG Question Answering
- Retrieves the most relevant chunks from Oracle
- Sends context + question to **GPT-4.1-mini**
- Minimizes hallucinations with source-grounded, factual answers

### 🖥 Clean Streamlit UI
- PDF upload panel
- Webpage URL ingestion
- Query interface
- Status messages & progress indicators

---

## 🛠️ Project Structure

- `app.py` — Streamlit web interface for document ingestion and Q&A
- `rag_oracle.py` — Oracle AI Vector Search connection, embedding pipeline, and LangChain retrieval logic
- `Oracle_DB_steps.txt` — SQL setup steps for Oracle AI Vector Search tables and HNSW indexing
- `requirements.txt` — Python dependencies

---

## ⚙️ Setup & Running Locally

1. **Clone the repository**
   ```bash
   git clone [https://github.com/siddhisreekumar/oracle-rag-pdf.git](https://github.com/siddhisreekumar/oracle-rag-pdf.git)
   cd oracle-rag-pdf
