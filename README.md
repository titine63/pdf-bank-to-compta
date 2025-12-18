# pdf-bank-to-compta
Ou comment obtenir un fichier Excel exploitable comptablement à partir d'un Excel raté d'un PDF bancaire


Public repository for transforming messy PDF bank exports into structured accounting entries.

## 🚀 Overview

This Python project reads Excel files converted from bank statement PDFs, extracts transaction lines, normalizes amounts and references, and generates a properly formatted accounting entries file ready for import.

It was created to help accountants and collaborators such as Ludivine quickly generate accounting entries without manual copy-paste.

---

## 🧠 Features

✔ Auto-detects amount columns  
✔ Cleans up text and amounts  
✔ Extracts useful reference patterns  
✔ Outputs balanced accounting entries  
✔ Works across multiple similar bank Excel formats

---

## 📌 Requirements

Make sure you have:

- Python 3.7+
- `pandas`
- `openpyxl`
- `xlrd`

Install dependencies:

```bash
pip install pandas openpyxl xlrd
