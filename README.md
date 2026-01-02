# Hebrew RAG System 🇮🇱

A powerful Retrieval-Augmented Generation (RAG) system specifically designed for Hebrew documents. Upload Hebrew PDFs and ask questions in natural Hebrew language with AI-powered answers and source citations.

## 🌟 Features

- **Hebrew Language Support**: Proper RTL text handling and visual-to-logical text conversion
- **Smart Document Processing**: Extracts text and tables from Hebrew PDFs
- **Semantic Search**: FAISS-powered vector search for accurate retrieval
- **Dual LLM Support**: Google Gemini Flash with Groq Llama-3 fallback
- **Beautiful Web UI**: Modern glassmorphism design with RTL interface
- **Multiple Interfaces**: REST API, Web UI, Chat mode, and Search mode
- **Source Attribution**: Every answer includes document references and page numbers

## 🚀 Quick Start

### Prerequisites

- Python 3.13+
- API key from [Groq](https://console.groq.com/) or [Google AI Studio](https://makersuite.google.com/app/apikey)

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/Sameer1234-prog/Hebrew.git
cd Hebrew
```

2. **Install dependencies**
```bash
pip install -r requirements.txt
```

3. **Set up environment variables**

Create a `.env` file in the project root:
```bash
GROQ_API_KEY=your_groq_api_key_here
# Optional: GOOGLE_API_KEY=your_google_api_key_here
```

4. **Run the server**
```bash
python main.py
```

5. **Open the web interface**

Navigate to `http://localhost:8000` in your browser

## 📖 Usage

### Upload Documents

**Via Web UI:**
1. Open `http://localhost:8000`
2. Click the "Upload" tab
3. Drag & drop your Hebrew PDF or click to browse
4. Wait for processing

**Via API:**
```bash
curl -X POST "http://localhost:8000/upload-file" \
  -F "file=@your_document.pdf"
```

### Ask Questions

**Via Web UI:**
- Use the "Search" tab for single questions
- Use the "Chat" tab for conversations

**Via API:**
```bash
curl -X POST "http://localhost:8000/search" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "מהן דרישות הסימון?",
    "top_k": 7
  }'
```

## 🏗️ Architecture

```
PDF Upload → Hebrew Parser → Text Reversal → Chunking → Embedding → FAISS Index
                                                                          ↓
User Question → Embedding → Vector Search → Top-K Retrieval → LLM → Answer + Sources
```

### Core Components

- **FastAPI Backend** (`main.py`): RESTful API server
- **RAG Engine** (`rag_engine.py`): Embedding, indexing, and retrieval logic
- **Hebrew PDF Parser** (`parser.py`): Specialized parser for Hebrew PDFs
- **Web Frontend** (`index.html`, `static/`): Modern RTL interface

## 📁 Project Structure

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
├── .env                     # API keys (create this!)
└── docs/                    # Additional documentation
```

## 🔑 API Endpoints

### POST `/upload-file`
Upload PDF files
- **Input**: PDF file
- **Output**: Document ID and chunk count

### POST `/upload`
Upload raw text content
- **Input**: JSON with text, metadata, chunk settings
- **Output**: Document ID and chunk count

### POST `/search`
Single-turn RAG search
- **Input**: Query, top_k, include_sources
- **Output**: Answer with source citations

### POST `/chat`
Multi-turn conversational interface
- **Input**: Session ID, message, top_k
- **Output**: Answer, conversation history, sources

### GET `/health`
Health check endpoint
- **Output**: System status and LLM provider

## 🛠️ Configuration

### Environment Variables

```bash
# Required: At least one LLM API key
GROQ_API_KEY=your_groq_key          # Groq (Llama-3)
GOOGLE_API_KEY=your_google_key      # Google Gemini (optional)
```

### Customization

- **Chunk Size**: Modify in `rag_engine.py` → `chunk_content()` (default: 800)
- **Top-K Results**: Adjust in search requests (default: 7)
- **Embedding Model**: Change in `HebrewRAGEngine.__init__()`
- **LLM Prompt**: Customize in `rag_engine.py` → `search()`

## 🧠 Technical Highlights

### Why Hebrew is Challenging

- **Bidirectional Text**: Hebrew is RTL but numbers/English are LTR
- **Visual vs Logical Order**: PDFs store Hebrew in visual order (reversed)
- **Character Encoding**: Requires proper Unicode handling

### Our Solutions

1. **Text Reversal**: Automatic visual → logical conversion
2. **Multilingual Embeddings**: `paraphrase-multilingual-MiniLM-L12-v2`
3. **RTL UI**: Proper CSS `dir="rtl"` implementation
4. **Specialized Prompts**: Optimized for Hebrew regulatory documents

## 📊 Use Cases

- Legal document analysis (Israeli regulations)
- Food safety compliance queries
- Research paper exploration
- Customer support chatbots
- Educational Q&A systems

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📝 License

This project is open source and available under the MIT License.

## 🙏 Acknowledgments

- **FAISS**: Facebook AI Similarity Search
- **Sentence Transformers**: Multilingual embedding models
- **Google Gemini & Groq**: LLM providers
- **pdfplumber**: PDF text extraction

## 📚 Documentation

For detailed documentation, see:
- [Project Explanation](PROJECT_EXPLANATION.md) - Complete technical overview
- [Quick Start Guide](QUICK_START.md) - Simple getting started guide
- [Index Files Explained](INDEX_FILES_EXPLAINED.md) - Understanding the index files
- [Upload Guide](HOW_TO_UPLOAD_NEW_FILES.md) - How to upload documents

## 🐛 Troubleshooting

### Server won't start
- Check if port 8000 is available
- Verify Python version (3.13+)
- Ensure all dependencies are installed

### Hebrew text looks wrong
- The parser automatically fixes text direction
- Check PDF encoding if issues persist

### Upload fails
- Verify file is a valid PDF
- Check file size (large files take longer)
- Ensure API keys are set in `.env`

## 📧 Contact

For questions or support, please open an issue on GitHub.

---

**Built with ❤️ for the Hebrew NLP community**
