# Invoice OCR Chatbot (Mini Demo)

Tiny notebook demo: download 3 sample invoice images, OCR them with Tesseract, extract a few fields, ask simple questions.

## What you get
- OCR of sample PNG invoices (no external APIs)
- Fields: vendor, invoice number, invoice date, due date, total
- Q&A examples (due soon, total from vendor, vendors over amount)
- JSON dump of parsed invoices

## Quick setup
Needs Python 3.9+, Tesseract installed (`tesseract --version` should work), and these packages:
```
pip install pytesseract pillow pandas requests python-dateutil
```

## Run
1. Open `invoice_chatbot.ipynb`
2. Run cells in order
3. See sample answers
4. Use the last cell for your own questions (type `help` there)

## Sample questions
```
How many invoices are due in the next 7 days?
What is the total value of the invoice from Microsoft?
List all vendors with invoices > $2,000
```

## Example JSON (trimmed)
```json
[{"vendor":"Amazon","invoice_number":"INV-0012","invoice_date":"2025-08-20","due_date":"2025-09-05","total":2450.0}]
```

## Customize
- Edit `invoice_sources` to point at your own images
- Add more fields by expanding the parsing logic

## Note
Sample images are public templates. Use your own data responsibly.
