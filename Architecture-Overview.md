# 🏛 Architecture Overview

## System Diagram

```
Browser (User)
    │
    ▼
FastAPI Backend
    ├─ Authentication (JWT)
    ├─ PDF Parser (PyMuPDF)
    ├─ GPT-4o Integration
    ├─ S3 File Upload
    └─ PostgreSQL DB
```

## Components

- `main.py`: Main FastAPI app and route handlers
- `trivia_generator.py`: Extracts text and generates trivia via OpenAI
- `aws_file_utils.py`: Uploads PDFs to S3 and generates presigned URLs
- `templates/`: HTML rendered with Jinja2
- `static/`: Styles and assets