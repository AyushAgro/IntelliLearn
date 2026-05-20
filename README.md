# IntelliLearn

A full-stack web application for turning lectures, documents, and notes into study-friendly outputs: transcription, summarisation, translation, flash notes, and quizzes. The UI is a React single-page app; the API is a Flask service with SQLite storage and JWT authentication.

This repository is suitable to share as a **personal portfolio project**. Before publishing, replace any placeholder remote URL after `git remote add`, and **never** commit `.env`, `backend/instance/*.db`, or `backend/uploads/` (they are ignored by `.gitignore`).

Licence: **MIT** — see [LICENSE](LICENSE).

## Highlights

- **Ingest**: PDF, Word, plain text, audio, and video (see backend docs for exact formats and limits).
- **Processing pipelines**: Transcription (Whisper-based stack via `faster-whisper`), text extraction, summarisation and translation (Hugging Face `transformers`), plus quiz and flash-note generation.
- **Account-scoped data**: Sign up / sign in, document library, job history, and dashboard summary.
- **Modern UI**: React 18, React Router, Tailwind CSS, drag-and-drop uploads, and toast feedback.

## Architecture

```
┌──────────────────┐     HTTP (JSON + multipart)     ┌──────────────────┐
│  React frontend  │ ◄──────────────────────────────► │  Flask backend   │
│  (port 3000)     │         `/api/...`, `/health`   │  (port 5001)     │
└──────────────────┘                                └────────┬─────────┘
                                                             │
                                                    SQLite + file storage
                                                    (instance/, uploads/)
```

**Request flow (simplified)**  
The browser obtains a JWT after login and sends `Authorization: Bearer …` on protected routes. File uploads go to document endpoints; long-running work is represented as **jobs** that the frontend polls.

## Technology stack

| Area | Choices |
|------|---------|
| **Frontend** | React 18, React Router 6, Axios, Tailwind CSS, React Dropzone, React Hot Toast, Lucide icons |
| **Backend** | Flask 3, Flask-SQLAlchemy, Flask-CORS, Flask-Bcrypt, Marshmallow, PyJWT |
| **Data** | SQLite (default), local filesystem for uploads |
| **ML / media** | PyTorch, Transformers, Sentence Transformers, Faster Whisper, PDF/DOCX/OCR helpers (see `requirements.txt`) |

## Repository layout

```
IntelliLearn/
├── frontend/                 # React app (Create React App)
│   ├── src/
│   │   ├── components/       # Header, Footer, LoadingSpinner, …
│   │   ├── contexts/         # AuthContext
│   │   ├── pages/            # Home, Auth, Dashboard, Upload, processing pages, …
│   │   └── services/         # authService.js (JWT), apiService.js
│   └── package.json
├── backend/
│   ├── app/
│   │   ├── blueprints/       # auth, documents, processing, quiz, flashnotes, main (/health)
│   │   ├── services/         # transcription, summarisation, translation, quiz, notes
│   │   ├── models.py
│   │   └── config.py
│   ├── docs/                 # Feature notes (transcription, summarisation, …)
│   ├── wsgi.py               # Application entry for `flask run`
│   ├── requirements.txt
│   └── Pipfile
├── frontend-README.md        # Extended frontend notes
├── backend/backend-README.md # Extended backend + API tables
└── README.md                 # This file
```

## Prerequisites

- **Python** 3.10+ and **Pipenv** (or use `pip install -r requirements.txt` in `backend/`).
- **Node.js** 16+ and **npm**.
- **ffmpeg** (and optionally **Tesseract** for OCR-heavy PDFs) — see `backend/backend-README.md` for platform commands.

Heavy ML dependencies download model weights on first use; allow disk space and time for that.

## Local setup

### 1. Backend

```bash
cd backend
pipenv install
```

Create a `.env` file in `backend/` (minimum):

```env
SECRET_KEY=change-me-in-production
JWT_SECRET=change-me-in-production
# Optional overrides:
# DATABASE_URL=sqlite:///absolute/path/to/instance/app.db
# UPLOAD_FOLDER=/absolute/path/to/uploads
```

Initialise the database and start the server:

```bash
pipenv run flask init-db
pipenv run flask --app wsgi.py --debug run -p 5001
```

- **API base**: `http://localhost:5001/api` (blueprints are mounted under `/api`, except `GET /` and `GET /health` on the root app).

### 2. Frontend

From the repository root:

```bash
cd frontend
npm install
```

Optional `.env` in `frontend/`:

```env
REACT_APP_API_BASE=http://localhost:5001/api
```

Start the dev server:

```bash
npm start
```

Open **http://localhost:3000**. The `package.json` `proxy` field targets `http://localhost:5001` for same-origin convenience in development; the Axios client still uses `REACT_APP_API_BASE` (default `http://localhost:5001/api`) for API calls.

### 3. Smoke checks

- Backend health: **http://localhost:5001/health** → `{ "status": "ok" }`
- Register a user via the UI, upload a small text or PDF, and run one operation (e.g. summarisation) to verify models and ffmpeg (if audio/video) are working.

## Frontend and backend integration

| Concern | Detail |
|---------|--------|
| **Auth** | JWT stored in `localStorage` (`il_token`); Axios attaches `Authorization` in `authService.js`. |
| **API prefix** | All JSON endpoints used by the SPA are under **`/api`**: e.g. `/api/auth/login`, `/api/documents/upload`, `/api/transcribe`, `/api/jobs/{id}`. |
| **Documents** | `multipart/form-data` upload; subsequent processing references `document_id` and job IDs. |
| **CORS** | Configured in Flask for `/api/*` and `/health` during development. Tighten origins for production. |

Processing routes registered on the processing blueprint (all prefixed with `/api`) include, among others: `POST /start`, `POST /transcribe`, `POST /summarize`, `POST /translate`, `POST /text/summarize`, `POST /text/translate`, `GET /jobs`, `GET /jobs/<id>`, `GET /dashboard/summary`. Quiz and flash-note routes live under the same `/api` prefix — see `backend/backend-README.md` for fuller tables (verify against the code if you change endpoints).

## Security notes for public repos

- Rotate `SECRET_KEY` and `JWT_SECRET` for any shared or deployed environment.
- Never commit `.env`, database files with real accounts, or the `uploads/` directory if it contains personal files.
- Set `DEBUG=False` and restrict CORS to your frontend origin in production.

## Further reading

- **Backend**: [backend/backend-README.md](backend/backend-README.md) — environment variables, endpoint list, ffmpeg/Tesseract, troubleshooting.
- **Frontend**: [frontend-README.md](frontend-README.md) — pages, scripts, build and deployment notes.
- **Feature notes**: `backend/docs/` — transcription, summarisation, translation, flash notes, quiz.

## Scripts reference

**Frontend** (`frontend/package.json`): `npm start`, `npm run build`, `npm test`.

**Backend**: `pipenv run flask init-db`, `pipenv run flask --app wsgi.py run -p 5001`, or `python wsgi.py` for a direct run (see `wsgi.py` for port/debug behaviour).

---

*IntelliLearn is an independent portfolio-style project for demonstrating full-stack and ML-assisted document workflows.*
