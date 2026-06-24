# SoundMatter — AI Inventory Scanner

Mouser Electronics invoice scanner with AI categorization.

## Quick Setup

### Backend
```bash
cd backend
pip install -r requirements.txt
cp .env.example .env
# Fill in SUPABASE_URL, SUPABASE_KEY, JWT_SECRET in .env
uvicorn main:app --reload --port 8000
```

**System dependencies for OCR (image PDFs):**
```bash
# Ubuntu/Debian
sudo apt install tesseract-ocr poppler-utils

# macOS
brew install tesseract poppler
```

### Frontend
```bash
cd frontend
npm install
npm start
```

### Database
Run `database/schema.sql` in your Supabase SQL Editor.

---

## What was fixed in v2

| Problem | Fix |
|---|---|
| pdfplumber not used | pdfplumber is now the **primary** parser for text PDFs |
| Image PDF slow + qty=0 | PyMuPDF + pytesseract OCR at 150 DPI with grayscale threshold for speed and accuracy |
| AI category wrong (Solder → Resistors) | Rule-based classifier runs **first**, zero-shot AI only for ambiguous items |
| Duplicate pages (OKScanner) | Page deduplication by text fingerprint |
| No Tariff field | Tariff/HTS code extracted from PDF and stored in `stock_batches.tariff` |
| Project branding | SoundMatter logo + favicon throughout |

## PDF Scanner — how it works

```
Upload PDF
    │
    ▼
pdfplumber (text PDF?)
    │ yes → fast extraction (<2s)
    │ no  → PyMuPDF + pytesseract OCR (30-60s for image PDFs)
    │
    ▼
AI category classification
    │
    ▼
Match against Products table
    │
    ▼
Preview → Add to Stock
```

## Tech Stack

- **Backend**: FastAPI + Python
- **PDF**: pdfplumber (text) + PyMuPDF + pytesseract (image/OCR)
- **AI**: HuggingFace zero-shot classification + rule-based fallback
- **NL Query**: LangChain + flan-t5-base (or OpenAI if key set)
- **Database**: Supabase (PostgreSQL)
- **Frontend**: React
