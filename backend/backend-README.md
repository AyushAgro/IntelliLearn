# IntelliLearn backend

Flask REST API for authentication, documents, asynchronous-style **processing jobs**, quizzes, and flash notes. Uses SQLAlchemy (SQLite by default), JWT Bearer auth on protected routes, and local disk for uploads.

> Routes are mounted as in `app/__init__.py`. All API JSON lives under **`/api`** except `GET /` and **`GET /health`**.

## Features

- JWT signup/login and optional password-reset endpoints (reset flow returns a token in development).
- Document upload, list, detail, download, and delete.
- Processing: start pipeline, transcribe, summarise, translate (document or raw text), job listing and status, dashboard summary.
- Quiz generation and attempts; flash note generation and listing.

## Prerequisites

- Python **3.10+**
- **ffmpeg** (audio/video). Optional: **Tesseract** for OCR-heavy PDFs.

**macOS**

```bash
brew install ffmpeg tesseract-all
```

**Ubuntu / Debian**

```bash
sudo apt update && sudo apt install -y ffmpeg tesseract-ocr
```

## Setup

```bash
cd backend
pipenv install
# or: python -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt
```

Copy `.env.example` to `.env` and set `SECRET_KEY` and `JWT_SECRET` (**change both** for any shared host).

```bash
cp .env.example .env
pipenv run flask init-db
pipenv run flask --app wsgi.py --debug run -p 5001
```

- **Health**: `GET http://localhost:5001/health` → `{"status":"ok"}`
- **API base**: `http://localhost:5001/api`

First runs download Hugging Face / Whisper artefacts; allow time and disk space.

## Project layout

```
backend/
├── app/
│   ├── __init__.py          # blueprints, CORS, init-db CLI
│   ├── config.py
│   ├── models.py
│   ├── extensions.py
│   ├── blueprints/
│   │   ├── main.py          # / , /health
│   │   ├── auth.py          # /api/auth/...
│   │   ├── documents.py     # /api/documents/...
│   │   ├── processing.py    # /api/... jobs, transcribe, summarise, ...
│   │   ├── quiz.py          # /api/quizzes/...
│   │   └── flashnotes.py    # /api/flashnotes/...
│   ├── services/            # ML and text pipelines
│   └── utils/
├── docs/                    # feature notes
├── wsgi.py
├── requirements.txt
├── Pipfile
└── .env.example
```

## API reference (summary)

All paths below are **relative to** `http://localhost:5001`. Protected routes expect `Authorization: Bearer <token>`.

### Auth — prefix `/api/auth/`

| Method | Path | Notes |
|--------|------|--------|
| POST | `/api/auth/signup` | Body: `email`, `password`, optional `name` |
| POST | `/api/auth/login` | Body: `email`, `password` |
| POST | `/api/auth/logout` | Stateless; client discards token |
| POST | `/api/auth/forgot-password` | Body: `email` |
| POST | `/api/auth/reset-password` | Body: `token`, `password` |

### Documents — prefix `/api/documents`

| Method | Path | Notes |
|--------|------|--------|
| GET | `/api/documents` | List current user’s documents |
| POST | `/api/documents/upload` | `multipart/form-data`, field `file` |
| GET | `/api/documents/<id>` | Document metadata |
| DELETE | `/api/documents/<id>` | |
| GET | `/api/documents/download/<id>` | File download |

### Processing — prefix `/api`

| Method | Path | Notes |
|--------|------|--------|
| POST | `/api/start` | Start combined processing; body includes `document_id`, `operations` |
| POST | `/api/transcribe` | Body: `document_id`, optional `force` |
| POST | `/api/summarize` | Body: `document_id` and/or `text`, `mode`, optional `force` |
| POST | `/api/translate` | Body: target language, `document_id` and/or `text`, optional `source_lang`, `force` |
| POST | `/api/text/summarize` | Raw text summarisation |
| POST | `/api/text/translate` | Raw text translation |
| GET | `/api/jobs` | Query: `document_id`, `type`, `limit` |
| GET | `/api/documents/<id>/jobs` | Jobs for one document |
| GET | `/api/jobs/<id>` | Single job |
| GET | `/api/dashboard/summary` | Dashboard aggregates |

See `app/blueprints/processing.py` for exact JSON schemas and statuses.

### Quizzes — prefix `/api`

| Method | Path | Notes |
|--------|------|--------|
| POST | `/api/quizzes` | Generate quiz (e.g. `document_id`, `num_questions`, `difficulty`, `title`) |
| GET | `/api/quizzes` | List |
| GET | `/api/quizzes/<id>` | Detail |
| POST | `/api/quizzes/<id>/attempt` | Submit answers |
| GET | `/api/quizzes/<id>/attempts` | List attempts |
| GET | `/api/quizzes/<id>/attempts/<attempt_id>` | One attempt |

### Flash notes — prefix `/api`

| Method | Path | Notes |
|--------|------|--------|
| POST | `/api/flashnotes` | Generate from `document_id` and/or `text`; optional `count`, `density`, `title`, `force` |
| GET | `/api/flashnotes` | Query: `document_id`, `limit`, `offset` |
| GET | `/api/flashnotes/<id>` | Single note |

## Configuration

Key environment variables (see `app/config.py`):

| Variable | Purpose |
|----------|---------|
| `SECRET_KEY` | Flask session/signing |
| `JWT_SECRET` | JWT signing |
| `DATABASE_URL` | SQLAlchemy URL (default: SQLite under `backend/instance/`) |
| `UPLOAD_FOLDER` | Absolute path for uploads |
| `MAX_CONTENT_LENGTH` | Max upload bytes (default 50 MB) |

## Stack (high level)

- **Web**: Flask 3, Flask-CORS, Marshmallow
- **Auth**: PyJWT, Flask-Bcrypt
- **Files / text**: PyMuPDF, pdfplumber, python-docx, pypdf, optional pytesseract
- **ML** (from `requirements.txt`): PyTorch, Transformers, Sentence Transformers, Faster Whisper, etc.

## Production notes

- Set `DEBUG=False`, strong secrets, and a production database (e.g. PostgreSQL) if you scale beyond SQLite.
- Restrict CORS `origins` to your frontend URL (see `app/__init__.py`).
- Serve with **gunicorn** (from `backend/`):

```bash
pip install gunicorn
gunicorn -w 4 -b 0.0.0.0:5001 wsgi:app
```

## Troubleshooting

**ffmpeg not found** — Install per prerequisites; ensure `ffmpeg` is on `PATH`.

**SQLite permission errors** — Ensure `backend/instance/` exists and is writable; run `flask init-db` from `backend/`.

**Out of memory / slow first request** — Model load and first inference are heavy; use smaller Whisper checkpoints if needed (see services and env defaults in code).

## Licence

This project is licensed under the MIT Licence — see the [LICENSE](../LICENSE) file in the repository root.
