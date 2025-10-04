# Performance & Time Complexity

This notebook includes code to measure the performance of invoice OCR, parsing, and query answering. Example timings are printed in the notebook.

**Time Complexity Overview:**
- **OCR and Parsing:** O(N * P), where N = number of invoice files, P = pages per file.
- **Field Extraction:** O(T), where T = total number of text records.
- **Query Answering:** O(M), where M = number of invoices in memory (usually fast).

**How to Measure:**
- Run the performance cell in the notebook to see timing for OCR/parsing and answering a sample query.

This helps you understand how the chatbot scales with more invoices and how quickly it can answer questions.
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

