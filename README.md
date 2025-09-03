# Invoice OCR + Gemini Chatbot

## Setup
1. Install Tesseract OCR (Windows: UB Mannheim build) and ensure `tesseract` in PATH.
2. Python deps (inside notebook or manually):
   - pytesseract Pillow pdf2image google-generativeai python-dateutil rich pandas
3. Export Gemini key:
   - PowerShell: `$env:GEMINI_API_KEY='YOUR_KEY'`

## Usage
Open `invoice_chatbot.ipynb` and run cells top-to-bottom. Or run as CLI (see section 22).

## Sample Questions
- How many invoices are due in the next 7 days?
- What is the total value of the invoice from Amazon?
- List all vendors with invoices > $2,000

## Data Flow
Invoices -> OCR -> Cleanup -> Rule Extraction -> LLM Refinement -> Structured JSON -> Query Answering.

## Security
Do not commit API keys. Use environment variables or a `.env` ignored by git.

