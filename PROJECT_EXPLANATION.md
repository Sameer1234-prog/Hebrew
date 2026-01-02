# Hebrew RAG System - Project Explanation

## 🎯 What This Project Does

This is a **Retrieval-Augmented Generation (RAG) system specifically designed for Hebrew documents**. It allows you to upload Hebrew PDF documents (like legal regulations, food safety guidelines, etc.) and ask questions about them in natural Hebrew language. The system will search through the documents and provide accurate, contextual answers with source citations.

## 🏗️ Architecture Overview

### Core Components

1. **FastAPI Backend (`main.py`)**
   - RESTful API server that handles all requests
   - Endpoints for document upload, search, and chat
   - CORS-enabled for web frontend access
   - Runs on `http://localhost:8000`

2. **RAG Engine (`rag_engine.py`)**
   - **Embedding Model**: Uses `paraphrase-multilingual-MiniLM-L12-v2` for Hebrew text embeddings
   - **Vector Database**: FAISS (Facebook AI Similarity Search) for fast similarity search
   - **LLM Integration**: Google Gemini Flash (with Groq Llama-3 fallback)
   - Handles document chunking, indexing, and retrieval

3. **Hebrew PDF Parser (`parser.py`)**
   - Specialized parser for Hebrew PDFs using `pdfplumber`
   - **Critical Feature**: Reverses visual Hebrew text to logical order
   - Extracts both text and tables from PDFs
   - Handles Hebrew character encoding properly

4. **Web Frontend (`index.html`, `static/`)**
   - Modern, RTL (Right-to-Left) interface for Hebrew
   - Three main tabs:
     - **Search**: Single-turn question answering
     - **Chat**: Multi-turn conversational interface
     - **Upload**: Document upload interface
   - Beautiful glassmorphism design with animated background

## 🔄 How It Works

### Document Processing Flow

```
PDF Upload → Hebrew Parser → Text Reversal → Chunking → Embedding → FAISS Index
```

1. **Upload**: User uploads a Hebrew PDF via API or web interface
2. **Parsing**: `HebrewPDFParser` extracts text and tables
3. **Text Fixing**: Reverses visual Hebrew order to logical order (critical for proper processing)
4. **Chunking**: Splits text into overlapping chunks (default: 800 chars with 100 char overlap)
5. **Embedding**: Each chunk is converted to a 384-dimensional vector
6. **Indexing**: Vectors stored in FAISS for fast retrieval

### Query Flow

```
User Question → Embedding → Vector Search → Top-K Retrieval → LLM Context → Answer
```

1. **Query Embedding**: User's question is converted to a vector
2. **Similarity Search**: FAISS finds the most similar document chunks
3. **Context Building**: Top-K chunks are assembled with metadata
4. **LLM Generation**: Gemini/Groq generates answer based on context
5. **Response**: Answer returned with source citations (document ID, page numbers)

## 📁 File Structure

```
HEBREW/
├── main.py                    # FastAPI server & API endpoints
├── rag_engine.py             # Core RAG logic & embeddings
├── parser.py                 # Hebrew PDF parser
├── setup_rag.py              # Initial index creation script
├── challenge.py              # Testing/demo script
├── index.html                # Main web interface
├── static/
│   ├── script.js            # Frontend JavaScript
│   └── style.css            # Styling (RTL, glassmorphism)
├── requirements.txt          # Python dependencies
├── pyproject.toml           # UV package manager config
├── .env                     # API keys (GROQ_API_KEY, GOOGLE_API_KEY)
├── hebrew_rag_index.index   # FAISS vector index
├── hebrew_rag_index_meta.pkl # Metadata store
└── *.pdf                    # Source documents
```

## 🔑 Key Features

### 1. **Hebrew Language Support**
- Proper RTL text handling
- Visual-to-logical text conversion
- Hebrew-optimized embedding model
- RTL web interface

### 2. **Dual LLM Support**
- Primary: Google Gemini Flash (fast, accurate)
- Fallback: Groq Llama-3 (if Gemini fails)
- Configurable via environment variables

### 3. **Smart Document Processing**
- Handles both text and tables
- Preserves document structure
- Page-level metadata tracking
- Chunking with overlap for context preservation

### 4. **Multiple Interfaces**
- **REST API**: Programmatic access
- **Web UI**: User-friendly interface
- **Chat Mode**: Conversational Q&A with history
- **Search Mode**: Single-turn queries

### 5. **Source Attribution**
- Every answer includes source references
- Page numbers and document IDs
- Similarity scores for transparency

## 🚀 API Endpoints

### POST `/upload`
Upload raw text content to the RAG system
```json
{
  "filename": "document.txt",
  "content": "Hebrew text content...",
  "metadata": {
    "doc_id": "doc_001",
    "chapter": "Chapter 1"
  },
  "chunk_size": 500,
  "chunk_overlap": 50
}
```

### POST `/upload-file`
Upload PDF files (handles Hebrew text reversal)
- Accepts: PDF files
- Returns: Document ID and chunk count

### POST `/search`
Single-turn RAG search
```json
{
  "query": "מהן דרישות הסימון?",
  "top_k": 7,
  "include_sources": true
}
```

### POST `/chat`
Multi-turn conversational interface
```json
{
  "session_id": "optional-session-id",
  "message": "ספר לי על אלרגנים",
  "top_k": 7
}
```

### GET `/health`
Health check endpoint
- Returns: System status and LLM provider

## 🧠 Technical Highlights

### Why Hebrew is Challenging
- **Bidirectional Text**: Hebrew is RTL but numbers/English are LTR
- **Visual vs Logical Order**: PDFs store Hebrew in visual order (reversed)
- **Character Encoding**: Requires proper Unicode handling
- **Embedding Models**: Need multilingual support

### Solutions Implemented
1. **Text Reversal**: `fix_hebrew_text()` converts visual → logical
2. **Multilingual Embeddings**: Sentence-transformers model supports Hebrew
3. **RTL UI**: CSS `dir="rtl"` for proper display
4. **Specialized Prompt**: LLM prompt optimized for Hebrew regulatory documents

### Performance Optimizations
- **FAISS**: Fast similarity search (L2 distance)
- **Chunking Strategy**: Balances context vs precision
- **Embedding Caching**: Models loaded once at startup
- **Index Persistence**: Save/load index to avoid reprocessing

## 📊 Use Cases

1. **Legal Document Analysis**: Query Israeli regulations and laws
2. **Food Safety Compliance**: Search food labeling requirements
3. **Research**: Extract information from Hebrew academic papers
4. **Customer Support**: Build Hebrew chatbots with document knowledge
5. **Education**: Create Q&A systems for Hebrew textbooks

## 🔧 Configuration

### Environment Variables (.env)
```bash
GROQ_API_KEY=your_groq_key_here
GOOGLE_API_KEY=your_google_key_here  # Optional
```

### Customization Points
- **Chunk Size**: Adjust in `chunk_content()` (default: 800)
- **Top-K Results**: Change retrieval count (default: 7)
- **Embedding Model**: Swap in `HebrewRAGEngine.__init__()`
- **LLM Prompt**: Modify system prompt in `search()`

## 🎨 Frontend Features

- **Glassmorphism Design**: Modern, translucent UI elements
- **Animated Background**: Floating gradient blobs
- **Real-time Status**: API connection indicator
- **Responsive Layout**: Works on desktop and mobile
- **Hebrew Typography**: Assistant font family for readability

## 🔍 Example Queries

```hebrew
"מהן הדרישות לסימון אלרגנים במזון?"
"איזה מידע חובה להופיע על תווית מזון?"
"מה ההגדרה של 'שם המזון' בתקנות?"
"אילו אלרגנים חייבים להיות מסומנים?"
```

## 🛠️ Setup & Running

1. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

2. **Set API Keys** in `.env`

3. **Initialize Index** (first time):
   ```bash
   python setup_rag.py
   ```

4. **Run Server**:
   ```bash
   python main.py
   ```

5. **Access UI**: Open `http://localhost:8000` in browser

## 📈 Future Enhancements

- MongoDB integration for session persistence
- Multi-document filtering by metadata
- Advanced chunking strategies (semantic splitting)
- Support for more document formats (DOCX, TXT)
- Batch upload capabilities
- User authentication
- Query analytics and logging

---

**Built with**: FastAPI, FAISS, Sentence-Transformers, Google Gemini, Groq, pdfplumber
