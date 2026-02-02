# RAG Agentic AI Project

This project implements a **Retrieval-Augmented Generation (RAG)** pipeline using Python and FastAPI.  
It allows users to ask questions based on the content of a PDF document and get accurate, context-aware responses.

---

## Project Architecture

1. **Document Ingestion**
   - PDF text is extracted.
   - Text is split into smaller chunks for better retrieval.

2. **Vector Store**
   - Each text chunk is converted into embeddings.
   - Embeddings are stored in a lightweight in-memory vector store.

3. **Retrieval**
   - User queries are matched with the most relevant text chunks using similarity search.

4. **Response Generation**
   - Retrieved content is used as context to generate the final answer.

5. **API Layer**
   - FastAPI exposes endpoints to interact with the RAG pipeline.

---

## Project Structure

# Punya
