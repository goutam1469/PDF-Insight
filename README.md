**PDF Question Answering System**

A simple RAG (Retrieval-Augmented Generation) application that lets you upload PDF documents and ask questions about them.
Features

Upload any PDF document

Ask questions about the content

Get AI-powered answers based on the document

**Installation**

_Clone this repository_

git clone https://github.com/goutam1469/PDF-Insight.git

cd PDF-Insight

_Install dependencies_

pip install -r requirements.txt

Set up your Groq API key

Get your free API key at: https://console.groq.com/keys

**Usage**
Run the application:
python app.py

Open your browser and go to the displayed URL (usually http://127.0.0.1:7860)

**How It Works**

Upload a PDF document

Click "Process PDF" and wait for confirmation

Ask questions about the document

Get AI-generated answers

**Tech Stack**

LangChain - Document processing

ChromaDB - Vector database

SentenceTransformers - Embeddings

Groq - LLM (Llama 3.1)

Gradio - Web interface

**Project Structure**

├── rag_pipeline.py      # Core RAG logic

├── gradio_app.py        # Web interface

├── requirements.txt     # Dependencies

└── README.md
