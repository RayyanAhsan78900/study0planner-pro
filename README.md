# StudyAI Pro — Frontend + ML Backend (one deploy)

This repo contains **both** pieces of StudyAI Pro in one project, so a single
deploy gives you a fully working app with the ML backend already connected —
no URLs to copy-paste.

```
studyai-pro-full/
├── index.html        ← the app (frontend)
├── api/index.py       ← the ML API (backend)
├── vercel.json         ← routes /health, /predict, /train to the API;
│                          everything else serves index.html
├── requirements.txt
└── render.yaml         ← alternate deploy target (see below)
```

## Deploy (Vercel — one click)

1. Push this whole folder to a new GitHub repo.
2. Go to [vercel.com/new](https://vercel.com/new) → **Import Project** → pick
   the repo.
3. Don't change any settings — `vercel.json` handles the routing.
4. Click **Deploy**.

You'll get one URL, e.g. `https://studyai-pro.vercel.app`. That's it —
open it, go to **Settings → AI / ML Backend**, turn on **Use ML Backend**,
and **leave the Backend URL field blank**. The app auto-detects that the API
lives at the same domain and starts using it immediately. Click
**Test Connection** to confirm.

## Why no URL is needed

`index.html` and `api/index.py` are served from the same Vercel project, so
they share a domain — `/health`, `/predict/batch`, and `/train` are just
paths on the same site the page is already loaded from. The app's
`mlBackendBase()` function falls back to `window.location.origin` whenever
the Backend URL field is empty, so this works automatically the moment
both pieces are deployed together.

If you ever want to point this same frontend at a *different* backend
(e.g. one hosted separately on Render), just type that URL into the
Backend URL field — it overrides the auto-detect.

## Note on Vercel + training

Vercel is serverless: the Python function can cold-start fresh, which resets
anything learned via **Train on My Data**. This is safe by design — the app
always falls back to its built-in heuristic if the model hasn't been trained
recently. If you want trained weights to persist permanently, deploy `api/`
separately to Render using `render.yaml` (one long-running process), and
point the frontend's Backend URL at that Render URL instead.

## Local development

```bash
pip install -r requirements.txt
python api/index.py
# API on http://localhost:5000
```

Open `index.html` directly in a browser, then in Settings set Backend URL to
`http://localhost:5000` (same-origin auto-detect won't apply since the HTML
is loaded from `file://`, not from the API's origin).
