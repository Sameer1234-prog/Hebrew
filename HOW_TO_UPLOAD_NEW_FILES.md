# How to Upload New Files

## ✅ Status: Ready to Upload!

The old index files have been deleted. Your system is ready for fresh documents.

---

## Method 1: Using the Web Interface (Easiest)

### Step 1: Open the Web UI
Open your browser and go to:
```
http://localhost:8000
```

### Step 2: Click the "Upload" Tab
You'll see three tabs at the top:
- Search
- Chat
- **Upload** ← Click this one

### Step 3: Upload Your PDF
- **Drag and drop** your PDF file into the upload area, OR
- **Click** the upload area to browse and select a file

### Step 4: Wait for Processing
The system will:
1. Extract text from the PDF
2. Fix Hebrew text direction
3. Create embeddings
4. Add to the search index

### Step 5: Start Searching!
Once uploaded, switch to the "Search" or "Chat" tab and ask questions!

---

## Method 2: Using Python Script (For Multiple Files)

### Option A: Modify `setup_rag.py`

Edit the file to include your new PDFs:

```python
# Open setup_rag.py and modify this section:

pdfs = {
    "your_document_1.pdf": "doc_1",
    "your_document_2.pdf": "doc_2",
    "your_document_3.pdf": "doc_3",
}
```

Then run:
```bash
python setup_rag.py
```

### Option B: Create a Custom Upload Script

Create a new file `upload_my_docs.py`:

```python
from rag_engine import HebrewRAGEngine
import os

# Initialize the engine
engine = HebrewRAGEngine()

# List your PDF files
pdf_files = [
    "document1.pdf",
    "document2.pdf",
    "document3.pdf",
]

# Upload each file
for pdf_file in pdf_files:
    if os.path.exists(pdf_file):
        doc_id = pdf_file.replace(".pdf", "")
        print(f"Processing {pdf_file}...")
        engine.add_document(pdf_file, doc_id)
        print(f"✓ {pdf_file} added successfully!")
    else:
        print(f"✗ {pdf_file} not found!")

# Save the index
engine.save_index("hebrew_rag_index")
print("\n✓ All documents processed and index saved!")
```

Run it:
```bash
python upload_my_docs.py
```

---

## Method 3: Using the API (Programmatic)

### For PDF Files:

```bash
curl -X POST "http://localhost:8000/upload-file" \
  -F "file=@your_document.pdf"
```

### For Raw Text:

```bash
curl -X POST "http://localhost:8000/upload" \
  -H "Content-Type: application/json" \
  -d '{
    "filename": "my_document.txt",
    "content": "Your Hebrew text content here...",
    "metadata": {
      "doc_id": "doc_001",
      "chapter": "Chapter 1"
    },
    "chunk_size": 500,
    "chunk_overlap": 50
  }'
```

---

## What Happens During Upload?

```
Your PDF
   ↓
1. Extract text with pdfplumber
   ↓
2. Fix Hebrew text direction (visual → logical)
   ↓
3. Split into chunks (default: 800 chars with 100 overlap)
   ↓
4. Create embeddings (384-dimensional vectors)
   ↓
5. Add to FAISS index
   ↓
6. Save metadata (doc_id, page, text)
   ↓
✓ Ready to search!
```

---

## Checking Upload Status

### Via Web UI:
- Look for success message after upload
- Try a test search to verify

### Via API:
```bash
curl http://localhost:8000/health
```

Should return:
```json
{
  "status": "ok",
  "provider": "groq"
}
```

### Via Python:
```python
from rag_engine import HebrewRAGEngine
import os

engine = HebrewRAGEngine()

# Check if index exists
if os.path.exists("hebrew_rag_index.index"):
    engine.load_index("hebrew_rag_index")
    print(f"Index loaded with {len(engine.metadata_store)} chunks")
else:
    print("No index found - upload some documents!")
```

---

## Tips for Best Results

### 1. **File Naming**
Use descriptive names:
- ✅ `food_safety_regulations_2024.pdf`
- ❌ `doc1.pdf`

### 2. **Document Quality**
- PDFs with selectable text work best
- Scanned images need OCR first
- Clear Hebrew fonts are better

### 3. **Chunk Size**
Default is 800 characters with 100 overlap. Adjust if needed:
- **Larger chunks** (1000+): Better context, slower search
- **Smaller chunks** (500-): Faster search, less context

### 4. **Multiple Documents**
Upload related documents together for cross-document search

### 5. **Metadata**
Add useful metadata for filtering:
```python
metadata = {
    "doc_id": "food_reg_2024",
    "chapter": "Allergen Labeling",
    "section": "Requirements",
    "date": "2024-01-01"
}
```

---

## Verifying Your Upload

### Test Search:
1. Go to the Search tab
2. Ask a question you know is in your document
3. Check if the answer includes correct page numbers

### Example Test Queries:
```hebrew
"מה כתוב בעמוד הראשון?"
"תן לי סיכום של המסמך"
"מהן הדרישות העיקריות?"
```

---

## Troubleshooting

### Problem: Upload fails
**Solution**: Check file format (must be PDF) and file size

### Problem: Hebrew text looks wrong
**Solution**: The parser automatically fixes this - if still wrong, check PDF encoding

### Problem: Can't find uploaded content
**Solution**: 
1. Check if index files were created
2. Restart the server
3. Try uploading again

### Problem: Slow upload
**Solution**: Large PDFs take time - be patient during first upload

---

## After Upload

### The system creates:
- `hebrew_rag_index.index` (FAISS vectors)
- `hebrew_rag_index_meta.pkl` (metadata)

### You can now:
- ✅ Search your documents
- ✅ Ask questions in Hebrew
- ✅ Get answers with sources
- ✅ Have multi-turn conversations

---

## Next Steps

1. **Upload your documents** using any method above
2. **Test with a simple question** to verify it works
3. **Explore the Chat feature** for conversations
4. **Check source citations** to ensure accuracy

---

## Quick Command Reference

```bash
# Start server (if not running)
python main.py

# Upload via script
python setup_rag.py

# Check server status
curl http://localhost:8000/health

# Test search via API
curl -X POST "http://localhost:8000/search" \
  -H "Content-Type: application/json" \
  -d '{"query": "test question", "top_k": 5}'
```

---

**Ready to upload? The server is running at http://localhost:8000** 🚀
