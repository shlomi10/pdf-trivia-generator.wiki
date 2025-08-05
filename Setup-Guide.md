# ⚙️ Setup Guide

## Prerequisites

- Docker & Docker Compose
- OpenAI API key
- AWS S3 credentials
- PostgreSQL database
- Python 3.13+ (for development)

---

## Local Setup with Docker

```bash
git clone https://github.com/shlomi10/pdf-trivia-generator.git
cd pdf-trivia-generator
```

Create a `.env` file:

```env
OPENAI_API_KEY=your_openai_key
AWS_ACCESS_KEY_ID=your_aws_key
AWS_SECRET_ACCESS_KEY=your_aws_secret
```

Run:

```bash
docker-compose up -d
```

Then visit: [http://localhost:8000](http://localhost:8000)

---

## Manual Setup (for development)

```bash
pip install -r requirements.txt
python db/db.py  # setup DB schema
uvicorn main:app --reload
```