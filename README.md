# rolewithai

Upload a resume, get a structured career dashboard: skills, experience, education, projects and a resume quality score. Parsing and the LLM run **locally**, so your resume never leaves your machine.

> **Status: work in progress.** The resume pipeline and dashboard run locally. Role recommendations, learning paths and market data are not built yet.

## What works today

- **Resume parsing.** PDF text extraction, then entity extraction with Flair and spaCy, then normalization ([`backend/app/services`](backend/app/services)).
- **Scoring.** A resume quality score with confidence values ([`resume_scorer.py`](backend/app/services/resume_scorer.py)).
- **Local LLM.** [Ollama](https://ollama.com) (default model `llama3.2:3b`) for project ideas and parsing help.
- **Accounts.** JWT auth with a SQLite database.
- **Dashboard.** A Next.js UI with skills cloud, experience timeline, education and project sections.

## Stack

| Part | Tech |
|---|---|
| Backend | FastAPI, SQLAlchemy, SQLite, PyMuPDF, Flair, spaCy, sentence-transformers |
| LLM | Ollama (local) |
| Frontend | Next.js 15, React, Tailwind CSS, shadcn/ui |
| Tests | pytest |

## Run it locally

You need Python 3.11+, Node 18+, about 8 GB of RAM and [Ollama](https://ollama.com) installed.

```bash
git clone https://github.com/itskunal23/rolewithai.git
cd rolewithai

# backend
cd backend
pip install -r requirements.txt
python -m spacy download en_core_web_sm
python app.py            # API docs at http://localhost:8000/docs

# frontend, in a second terminal
cd frontend
npm install
npm run dev
```

More detail is in [`backend/QUICKSTART.md`](backend/QUICKSTART.md). On Windows, `check-ollama.bat`, `start-backend.bat` and `start-frontend.bat` wrap these steps.

```bash
cd backend && pytest     # backend tests
```

## Roadmap

- [ ] Role matching and skill-gap analysis
- [ ] Learning paths
- [ ] Market data
- [ ] Hosted demo

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT, see [LICENSE](LICENSE).
