# IntelliLearn frontend

React (Create React App) client for IntelliLearn: authentication, uploads, processing flows, dashboard, study aids (quizzes, flash notes), and text tools.

## Prerequisites

- **Node.js** 16+ and **npm**
- Backend running with API base `http://localhost:5001/api` (see root [README.md](../README.md))

## Setup

```bash
cd frontend
npm install
cp .env.example .env   # optional; defaults match local backend
npm start
```

Application: **http://localhost:3000**

## Environment

| Variable | Purpose |
|----------|---------|
| `REACT_APP_API_BASE` | Axios base URL (default `http://localhost:5001/api`) |

`package.json` includes `"proxy": "http://localhost:5001"` for CRA dev-server forwarding; API calls still use `REACT_APP_API_BASE` for `/api/...` routes.

## Scripts

From `package.json`:

```bash
npm start      # development server
npm run build  # production build → build/
npm test       # Jest / RTL
```

There are no `lint` or `format` npm scripts in this project; rely on your editor or add tooling if you prefer.

## Project layout

```
frontend/
├── public/
├── src/
│   ├── App.js
│   ├── index.js
│   ├── index.css
│   ├── components/     # Header, Footer, LoadingSpinner
│   ├── contexts/       # AuthContext
│   ├── pages/          # Home, Auth, Dashboard, Upload, Process, Study aids, …
│   ├── services/
│   │   ├── authService.js   # JWT in localStorage (`il_token`), Axios instance
│   │   └── apiService.js   # Documents, jobs, processing, quizzes, flash notes
│   └── utils/
├── package.json
├── tailwind.config.js
├── postcss.config.js
└── .env.example
```

## Behaviour

- **Auth**: On login/signup the API returns a `token`; it is stored as `il_token` and sent on each request. A **401** response clears storage and redirects to `/auth`.
- **Health check**: `apiService.healthCheck()` calls `GET {origin}/health`, where `origin` is derived from `REACT_APP_API_BASE`.

## Build and deploy

```bash
npm run build
```

Deploy the `build/` folder to any static host (Netlify, Vercel, S3 + CloudFront, etc.). Set `REACT_APP_API_BASE` to your **production API** URL at build time.

## Licence

MIT — see [LICENSE](../LICENSE) in the repository root.
