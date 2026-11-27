# Meridian Air – Airline Operations & Passenger Policy Assistant

A GenAI-powered airline assistant that helps passengers find answers to airline policy and travel-related questions using Retrieval-Augmented Generation (RAG).

The system processes airline policy documents, retrieves relevant information, and generates context-aware responses with an emphasis on accuracy, safety, and reliable information retrieval.

## Key Features

- **PDF Processing:** Extracts text and tables from airline policy documents using Docling.
- **Document Chunking:** Splits documents into manageable chunks for effective retrieval.
- **Semantic Search:** Generates embeddings using Hugging Face Sentence Transformers and stores them in ChromaDB.
- **Hybrid Retrieval:** Combines vector similarity search with BM25 keyword-based retrieval.
- **Reranking:** Uses FlashRank to improve the relevance of retrieved documents.
- **LLM Integration:** Uses Google Gemini through LangChain to generate responses based on retrieved context.
- **API Integration:** Provides backend endpoints using FastAPI.
- **Streaming Responses:** Supports Server-Sent Events (SSE) for delivering responses in chunks.
- **PII Protection:** Includes personally identifiable information redaction.
- **Prompt Injection Detection:** Checks document content for suspicious instructions before storing it for retrieval.
- **Guardrails:** Includes NeMo Guardrails and output validation components.
- **Evaluation:** Includes evaluation components for faithfulness, answer relevancy, contextual precision, and contextual recall.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| LLM | Google Gemini |
| Frameworks | LangChain, FastAPI |
| Document Processing | Docling |
| Embeddings | Hugging Face Sentence Transformers |
| Vector Database | ChromaDB |
| Retrieval | BM25, Hybrid Search |
| Reranking | FlashRank |
| Safety | PII Redaction, Prompt Injection Detection, NeMo Guardrails |
| Evaluation | DeepEval |
| API Communication | REST API, SSE |

## Project Architecture

1. **Document Ingestion:** Airline policy PDFs are processed using Docling.
2. **Chunking:** Extracted text is split into smaller chunks.
3. **Data Protection:** PII redaction and prompt-injection checks are applied.
4. **Embedding & Storage:** Safe document chunks are converted into embeddings and stored in ChromaDB.
5. **Retrieval:** Relevant information is retrieved using hybrid search.
6. **Reranking:** Retrieved documents are reranked to improve relevance.
7. **Response Generation:** Google Gemini generates answers using the retrieved context.
8. **API Delivery:** FastAPI exposes the assistant through API endpoints, including SSE streaming.
9. **Evaluation:** Evaluation components assess response quality and retrieval performance.

## Project Structure

```text
Meridian-Air/
│
├── api.py
├── main.py
├── chunkmanager.py
├── storagemanager.py
├── retrievemanager.py
├── hybrid_retrieval.py
├── reranker.py
├── eval_reranker.py
├── lcel_chain.py
├── redact_manager.py
├── prompt_injection_checker.py
├── security_validator.py
│
├── evaluation/
├── guardrails/
├── tests/
│
├── config.yaml
├── config_poison_test.yaml
├── requirements.txt
└── .gitignore
```

## Setup and Installation

### 1. Clone the repository

```bash
git clone https://github.com/MonishaaFranklin/Meridian-Air.git
cd Meridian-Air
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Configure the required API credentials and settings using environment variables. Never commit API keys or other secrets to GitHub.

### 5. Add the required airline policy PDF

Place the airline policy PDF in the project directory and ensure its filename matches the `metadata.source` value in `config.yaml`.

### 6. Process the documents

```bash
python main.py
```

### 7. Start the application

```bash
uvicorn api:app --reload
```

*Note: The API startup command assumes `api.py` exposes a FastAPI instance named `app`.*

## Future Enhancements

- Improve retrieval accuracy and response quality.
- Expand airline document coverage.
- Enhance evaluation and safety testing.
- Improve API performance and scalability.

## Author

**Monisha A.**

GitHub: [MonishaaFranklin](https://github.com/MonishaaFranklin)
