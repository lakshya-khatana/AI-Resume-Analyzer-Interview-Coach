# AI Resume Analyzer & Interview Coach

Upload a PDF resume, get an ATS compatibility score, see which skills were
detected, compare them against a target job role, and get personalized
interview questions to prepare with.

**Stack:** React (Vite) · Django + DRF · MongoDB · spaCy (NLP) · pdfplumber

---

## How it works

1. User uploads a PDF resume and (optionally) types a target job role.
2. Django extracts the raw text from the PDF (`pdfplumber`).
3. spaCy's `PhraseMatcher` scans the text against a curated skill bank
   (~125 skills across languages, frameworks, databases, cloud/devops, ML,
   soft skills) to find which ones are mentioned.
4. An ATS score (0–100) is computed from three weighted parts:
   - **Structure (40 pts)** — does it have Contact/Experience/Education/
     Skills/Summary sections?
   - **Formatting (20 pts)** — flags table-like layouts, exotic bullets,
     missing email/phone, too-short/too-long content.
   - **Skill density (40 pts)** — how many recognizable skills were found.
5. If a target role was given, found skills are compared against that
   role's expected skill set (10 common roles are pre-mapped; unrecognized
   roles get a graceful fallback message instead of breaking).
6. Suggestions are generated from whatever's missing/flagged above.
7. Interview questions are generated per detected skill — pulled from a
   curated question bank where available, or a sentence template as a
   fallback for any skill we don't have bank questions for — plus a few
   general behavioral questions.
8. The full result is saved to MongoDB and returned to the frontend.

### New: Job description matching
Instead of (or alongside) typing a role title, you can paste a full job
description. We run the same skill extractor on the JD text itself, then
compute a real overlap: % match, skills the JD asks for that your resume
is missing, and skills your resume has that the JD didn't mention. This
works for any role — it doesn't depend on the curated role map.

### New: History page
Every analysis is saved to MongoDB. The "My past reports" link on the
upload screen lists them with filename, date, and score, including a
small trend chart showing how your score has moved across attempts.
Click any report to reopen its full detail.

---

## Project structure

```
resume-analyzer/
├── backend/
│   ├── config/              # Django project settings, urls, wsgi
│   ├── resumeapp/
│   │   ├── views.py         # API endpoints
│   │   ├── nlp_engine.py    # skill extraction, ATS scoring, role matching
│   │   ├── interview_bank.py# interview question generation
│   │   ├── skills_data.py   # the skill bank + role->skill map
│   │   ├── pdf_parser.py    # PDF text extraction
│   │   └── db.py            # MongoDB connection helper
│   ├── manage.py
│   ├── requirements.txt
│   └── .env.example
└── frontend/
    ├── src/
    │   ├── App.jsx
    │   ├── api.js            # fetch calls to the Django API
    │   └── components/
    │       ├── UploadScreen.jsx
    │       ├── ResultsDashboard.jsx
    │       └── ScoreSeal.jsx
    ├── package.json
    └── .env.example
```

---

## Setup & run (local machine, with internet access)

### Prerequisites
- Python 3.10+
- Node.js 18+
- MongoDB running locally (or a connection string to a hosted instance,
  e.g. MongoDB Atlas free tier)

### 1. Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
python -m spacy download en_core_web_sm

cp .env.example .env            # edit MONGO_URI if not using local default

python manage.py runserver
```

Backend runs at `http://localhost:8000`. Check it's healthy:

```bash
curl http://localhost:8000/api/health/
# {"status": "ok", "mongodb_connected": true}
```

If `mongodb_connected` is `false`, make sure MongoDB is actually running
(`mongod` for a local install, or check your Atlas connection string).

### 2. Frontend

In a separate terminal:

```bash
cd frontend
npm install
cp .env.example .env            # only needed if backend isn't on localhost:8000

npm run dev
```

Frontend runs at `http://localhost:5173`. Open that in your browser.

### 3. Try it

Upload any PDF resume, optionally type a target role like
"Backend Developer" or "Data Scientist" (see `skills_data.py` →
`ROLE_SKILL_MAP` for the full list of roles with curated matching — any
other role still works, just without the gap-analysis percentage).

---

## API reference

| Method | Endpoint                  | Description                          |
|--------|----------------------------|---------------------------------------|
| GET    | `/api/health/`             | Server + MongoDB connectivity check  |
| POST   | `/api/analyze/`             | Upload resume (`multipart/form-data`: `resume` file + optional `target_role`) → full analysis |
| GET    | `/api/history/`             | Last 50 analyses, most recent first  |
| GET    | `/api/history/<id>/`        | One past analysis by its id          |

`POST /api/analyze/` example with `curl`:

```bash
curl -X POST http://localhost:8000/api/analyze/ \
  -F "resume=@/path/to/resume.pdf" \
  -F "target_role=Backend Developer"
```

---

## Notes & known limitations

- **PDF only** for now — scanned/image-only PDFs (no real text layer) will
  return a clear error instead of garbage output.
- **Role matching** only has curated skill expectations for 10 common
  roles (`skills_data.py`). Anything else still extracts skills correctly
  but skips the percentage-match scoring.
- **MongoDB is optional for the core feature** — if it's unreachable, the
  analysis still runs and returns a result; only history-saving fails
  (with a `_warning` field in the response).
- Interview questions are templated/bank-based, not LLM-generated — no
  external API key required, fully offline after setup.

## Possible next steps
- Add DOCX support (you mentioned PDF-only was fine for now, but it's a
  natural next addition via `python-docx`).
- Expand `ROLE_SKILL_MAP` with more roles, or let users paste a job
  description directly to match against instead of just a role title.
- Add authentication so `/api/history/` is scoped per user instead of global.
