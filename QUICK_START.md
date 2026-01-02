# Quick Start Guide

## What This Project Does (Simple Version)

This is a **smart search system for Hebrew documents**. Think of it as "ChatGPT for your Hebrew PDFs":

1. **Upload** Hebrew PDF documents (regulations, manuals, etc.)
2. **Ask questions** in natural Hebrew
3. **Get answers** with exact sources and page numbers

## Real-World Example

**You have**: Israeli food safety regulations (PDF in Hebrew)

**You ask**: "מהן דרישות הסימון לאלרגנים?" (What are the allergen labeling requirements?)

**System does**:
- Searches through the entire document
- Finds relevant sections
- Uses AI to generate a comprehensive answer
- Shows you exactly which pages the info came from

## How It Works (3 Steps)

### 1. Document Processing
```
PDF → Extract Text → Fix Hebrew Direction → Split into Chunks → Create Embeddings
```

### 2. Question Answering
```
Your Question → Find Similar Chunks → Send to AI → Get Answer with Sources
```

### 3. Display Results
```
Answer in Hebrew + Source Citations (Document Name, Page Numbers)
```

## Key Technologies

- **FastAPI**: Web server
- **FAISS**: Fast search engine
- **Sentence Transformers**: Converts text to numbers for searching
- **Google Gemini / Groq**: AI that generates answers
- **pdfplumber**: Reads PDF files

## Why Hebrew is Special Here

Hebrew text in PDFs is stored **backwards** (visual order). This system:
- Automatically reverses it to logical order
- Uses Hebrew-compatible AI models
- Has a proper right-to-left interface

## Running the Project

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Add your API key to .env file
GROQ_API_KEY=your_key_here

# 3. Run the server
python main.py

# 4. Open browser
http://localhost:8000
```

## What You Can Do

✅ Upload Hebrew PDFs
✅ Ask questions in Hebrew
✅ Get AI-generated answers
✅ See source citations
✅ Have multi-turn conversations
✅ Search across multiple documents

## Current Status

The system is **running** and downloading the AI model (first time only, ~471MB).
Once complete, you can access it at `http://localhost:8000`

## Files You Care About

- `main.py` - The server (runs everything)
- `index.html` - The web interface
- `.env` - Your API keys
- `*.pdf` - Your documents
- `hebrew_rag_index.*` - The search index (auto-generated)
