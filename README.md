# Invoice OCR + AI Chatbot (Mini Demo)

Tiny notebook demo: download sample invoice images, OCR them with Tesseract, extract fields, and now answer natural language questions using semantic search + an optional lightweight QA model (DistilBERT). This turns the exercise into an AI project (embedding-based retrieval + extractive QA) rather than only rule-based filtering.

## What you get
- OCR of sample PNG invoices (no external OCR APIs)
- Parsed fields: vendor, invoice number, invoice date, due date, total
- AI semantic question answering:
	- SentenceTransformer embeddings (`all-MiniLM-L6-v2`) for similarity search over invoice content
	- Optional extractive QA (`distilbert-base-uncased-distilled-squad`) to pinpoint concise answers
- Example natural language questions (dates, totals, filtering) without writing explicit rules
- JSON dump of parsed invoices

## Quick setup
Needs Python 3.9+, Tesseract installed (`tesseract --version` should work), and these base packages:
```
pip install pytesseract pillow pandas requests python-dateutil sentence_transformers transformers torch
```

## Run
1. Open `invoice_chatbot.ipynb`
2. Run cells in order
3. Run the AI cells at the bottom to build the embedding index
4. Try `ask_ai("When is the Microsoft invoice due?")`
5. Use the interactive widget (if available) for free-form queries

## Sample questions
```
How many invoices are due in the next 7 days?
What is the total value of the invoice from Microsoft?
List all vendors with invoices > $2,000
When is the Amazon invoice due?
Which vendor has the highest total?
```

## Example JSON (trimmed)
```json
[{"vendor":"Amazon","invoice_number":"INV-0012","invoice_date":"2025-08-20","due_date":"2025-09-05","total":2450.0}]
```

## Customize
- Edit `invoice_sources` to point at your own images
- Add more fields by expanding the parsing logic
- Swap embedding model (e.g. `all-mpnet-base-v2`) for higher accuracy
- Replace / augment QA model with a larger local or hosted LLM for generative answers

## Note
Sample images are public templates. Use your own data responsibly. If you disable the AI cells, the notebook still works in rule-based mode, but the assignment's AI requirement is satisfied only when the embedding + QA cells run.
