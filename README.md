# OrgMind - Internal Knowledge Chatbot

A RAG-based chatbot that enables employees to query organization-specific knowledge from internal documents. Built with LangChain, FAISS, OpenAI, and Streamlit.

---

## Overview

OrgMind allows users to upload internal PDF documents and ask questions about their content. The system retrieves relevant information using semantic search and generates accurate, context-aware answers grounded in the uploaded documents. Every answer includes the source filename and page number for easy verification.

---

## Workflow

Document upload → Text chunking → Embedding → FAISS vector store indexing → Semantic retrieval → LLM-grounded response

---

## Project Structure

```
OrgMind/
├── app.py               # Main Streamlit application
├── brain.py             # PDF parsing, chunking, embedding, and vector index logic
├── requirements.txt     # Python dependencies
├── .env                 # Environment variables (OpenAI API key)
├── .gitignore
└── README.md
```

---

## Tech Stack

- **Language:** Python
- **Framework:** Streamlit
- **LLM:** OpenAI GPT-3.5-turbo
- **Embeddings:** OpenAI Embeddings
- **Vector Store:** FAISS
- **RAG Framework:** LangChain

---

## Features

- Upload multiple PDF documents at once
- Semantic search across all uploaded documents
- Context-aware answers grounded in document content
- Source citation with filename and page number in every response
- Clean chat interface with conversation history

---

## How to Run

**1. Clone the repository**

```bash
git clone https://github.com/Pragna-824/OrgMind.git
cd OrgMind
```

**2. Install dependencies**

```bash
pip install -r requirements.txt
```

**3. Add your OpenAI API key**

Create a `.env` file in the project root:

```
OPENAI_API_KEY=your-openai-api-key-here
```

**4. Run the application**

```bash
streamlit run app.py
```

**5. Open in browser**

```
http://localhost:8501
```

---

## Usage

1. Upload one or more PDF files using the file uploader
2. Wait for the documents to be processed and indexed
3. Type your question in the chat input
4. Get answers with source filename and page number references

---

## Requirements

- Python 3.9 or higher
- OpenAI API key (get one at https://platform.openai.com/api-keys)
- Internet connection for OpenAI API calls

---

## Author

**Deva Pragna Mankena**
- GitHub: [github.com/devapragna](https://github.com/Pragna-824)
- LinkedIn: [linkedin.com/in/deva-pragna-mankena](https://linkedin.com/in/deva-pragna-mankena)

---

## License

This project is open source and available under the [MIT License](LICENSE).
