# QR Code Generator

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![PDF](https://img.shields.io/badge/Export-PDF-red)

## About the project

A Python application for batch QR code generation
from Excel spreadsheets with automatic PDF export.

The original solution was developed to automate
a real operational task involving vehicle identification.

This repository contains a demonstration version
with fictional data only.

## Features

- Reading data from Excel spreadsheets
- Batch QR code generation
- Matching QR codes with identifiers
- Automatic placement of QR codes on A4 pages
- PDF generation for printing
- Temporary file cleanup

## Tech stack

- Python
- Pandas
- OpenPyXL
- QRCode
- ReportLab
- Git / GitHub

## Installation

Clone the repository:

```bash
git clone https://github.com/VanoZavR/qr-generator.git
cd qr-generator
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

Run the application:

```bash
python main.py
```

## Input format

The Excel file contains two columns without headers:

| Identifier | URL |
|---|---|
| DEMO-001 | https://upload.wikimedia.org |
| DEMO-002 | https://upload.wikimedia.org |

## Output

The application generates a PDF document
containing QR codes and their identifiers.

## QA focus

Planned test scenarios:

- Valid Excel input
- Empty Excel file
- Missing identifiers
- Missing or invalid URLs
- Duplicate records
- Large datasets
- PDF pagination
- QR code readability

## Privacy

All example data is fictional.
No employer data is included.

## Author

Ivan Gauzer

[GitHub profile](https://github.com/VanoZavR)
