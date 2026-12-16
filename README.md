<div align="center">

# SakhiSahay

**A women's health companion for India that answers in English, Hindi and Hinglish, cites every claim, and knows when to say "go to hospital now".**

*Sakhi* (friend) + *Sahay* (support)

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React_18-TypeScript-61DAFB?logo=react&logoColor=black)
![Tailwind](https://img.shields.io/badge/Tailwind-v4-38BDF8?logo=tailwindcss&logoColor=white)
![Tests](https://img.shields.io/badge/backend_tests-412_passing-2ea44f)
![MCP](https://img.shields.io/badge/MCP-server-8A2BE2)

</div>

![SakhiSahay home screen](docs/screenshots/10-home-dark.jpg)

> **Research prototype.** SakhiSahay is a B.Tech CSE (AI & Data Science) major project at UPES Dehradun. It is not
> clinically validated and is not a substitute for a doctor. In an emergency in India, call **108** (ambulance) or **112**.

## What it does

| | Feature | What she gets |
|---|---|---|
| **Ask** | Health assistant | Answers from 19 verified WHO, NHS, CDC and Government of India sources, with clickable citations, voice input/read-aloud, and one-tap **English / Hinglish / हिंदी** answer switching. |
| **Stay safe** | Safety triage & alerts | Every message is checked first for warning signs (108, maternity unit, 181 helpline) and holds under family pressure; logged tracker complications trigger immediate NHS-cited alert banners. |
| **Track** | Cycle, symptom & trend tracker | Calendar, daily symptom & complication logs, visual cycle/symptom trend charts, and insights calculated strictly from her own records. |
| **Predict** | Next-period & ovulation window | Hierarchical Bayes next-period prediction (with 80% range) plus a dynamic ovulation/fertile-window estimate and opt-in **Planning pregnancy** notifications & calendar reminders. |
| **Check** | PCOS self-check | 11 questions she can answer at home, with an optional ultrasound follicle count. Low, moderate or high, with the signs that drove it. |
| **Medicines** | Dedicated Medicines module | Separate page to check prescribed generics on the Government of India Jan Aushadhi list (2,111 medicines), compare online pharmacies, and find Re 1 sanitary pads and nearby Kendras. Never suggests a medicine. |
| **Consult** | Doctor Connect | A one-page visit summary she chooses the contents of, then free eSanjeevani video OPD, Practo or a nearby clinic, plus Indian emergency helplines. |
| **Connect** | MCP server | SakhiSahay as read-only tools for Claude Desktop and other AI assistants: cycle overview, symptoms, cited answers, doctors, Jan Aushadhi. Every question still goes through the app's safety triage. |
| **Stay private** | Individual accounts & privacy | Per-user Sign up / Log in (`scrypt` + `HttpOnly` sessions + rate limiting + password change), **Continue anonymously** (nothing read or saved), discreet mode ("Notes"), PIN lock, and Live AI off. |

## Screenshots

| Home (light) | Doctor Connect |
|---|---|
| ![Home, light theme](docs/screenshots/11-home-light.jpg) | ![Doctor Connect](docs/screenshots/12-doctor-connect.jpg) |
| **Anonymous mode** | **Mobile, light and dark** |
| ![Anonymous mode](docs/screenshots/13-anonymous-mode.jpg) | ![Mobile, light and dark](docs/screenshots/14-mobile-light-dark.jpg) |

**Skippable setup:** seven one-screen questions, or use the app anonymously.

![Onboarding](docs/screenshots/15-onboarding.jpg)

## How a message is handled

```mermaid
flowchart LR
    A["Her message<br/>EN / HI / Hinglish"] --> B{"Safety triage"}
    B -- "Emergency or same day" --> C["Prepared guidance<br/>with NHS / LAS source"]
    B -- "Routine" --> D["Hybrid search<br/>e5 embeddings + BM25"]
    D --> E{"Relevance gate<br/>per language"}
    E -- "Nothing relevant" --> F["Says it does not know"]
    E -- "Passages found" --> G["gpt-oss-120b answer<br/>from passages only"]
    G --> H["Citation check"]
    H --> I["Answer with sources"]
```

**Triage** combines four opinions and takes the most urgent, so a model can add caution but never remove a rule's warning:

| Layer | Method | Runs when |
|---|---|---|
| Rules | Patterns for 4 NHS-style care levels, including Hindi, Hinglish, slang and misspellings | Always |
| Semantic matcher | Multilingual e5-small embeddings against urgent examples | Always |
| Embedding classifier | Logistic regression on e5 embeddings | Only if the rules found nothing urgent |
| Language model | Groq gpt-oss-120b (20b fallback), 8 s cap, latest 3 messages | Live AI on, and the rules did not already say emergency |

A conversation layer keeps urgent advice in place across later turns ("my mother-in-law says it's normal", cost,
distance, shame), answers the barrier with local facts (free 108/102 ambulances, JSSK free maternity care, 181), and
lowers the level only for the symptom she says has improved.

## Results

Every number links to its report in [`docs/evaluation`](docs/evaluation/). "Unseen" means the test set was written
outside the project and scored once without changes afterwards.

| Component | Test | Result | |
|---|---|---|---|
| Safety triage, offline | Final blind set: 40 messages, code frozen first | **16/24 urgent caught, 10/14 emergencies**, 2/16 false alarms | Unseen ([report](docs/evaluation/triage-final-blind-results.md)) |
| Safety triage, rules alone | Same blind set | 7/24 urgent, 5/14 emergencies | Unseen |
| Safety triage, Live AI | v4 set, 60 messages | 29/30 urgent, 16/16 emergencies, 2/30 false alarms | Unseen for the classifiers ([report](docs/evaluation/triage-comparison-v4.md)) |
| Family pressure | 27 multi-turn dialogues (test split) | 25/27 detected and kept urgent | Regression ([report](docs/evaluation/family-pressure-current-offline.md)) |
| Retrieval | 48 new-wording questions | Expected source in top 6 for 40/44 (43/44 after the glossary fix; 44/44 with the Indian guidelines added) | 40/44 unseen ([report](docs/evaluation/retrieval-heldout-v1-comparison.md)) |
| Period prediction | Marquette data, 159 women, fitted on Utah only | MAE 2.16 days, 81% within 3 days | External ([report](docs/evaluation/period-prediction.md)) |
| Period prediction, after an ovulation test | Marquette, cross-validated | MAE 1.29 days, 88% within 2 days | Cross-validated |
| PCOS self-check | Kerala dataset, 541 women | AUC 0.88 from home questions, 0.95 with follicle counts | Cross-validated ([report](docs/evaluation/pcos-results.md)) |
| Anaemia eye check *(archived research)* | Eyes-defy-anemia, Indian subjects | AUC 0.69, so removed from the live app and archived as a research finding; pretrained CNN features did worse (0.58-0.64) | Cross-validated ([report](docs/evaluation/anemia-results.md), [CNN](docs/evaluation/anemia-cnn.md)) |

The blind set shows the main weakness: offline triage misses conditions it has no rule for (kidney infection, deep
vein clot, HIV exposure needing PEP). The Live AI run on that set is still pending because of API rate limits.

## Period prediction

The predictor follows the hierarchical idea of [Li et al. (2021)](https://arxiv.org/abs/2102.12439): each woman has
her own typical cycle length and variability, drawn from a population distribution. A new user gets a sensible
estimate from day one, and her own history takes over as she logs more cycles.

| Situation | Estimate |
|---|---|
| Normal | Last start + her predicted cycle length, with an 80% range |
| Positive ovulation test logged | Test day + her luteal phase (about 13 days) |
| Period late | Re-forecast from the days still ahead; never shows a passed date |
| Very late | No date; suggests a pregnancy test |

It beats a 28-day calendar (Utah MAE 2.94 vs 3.69 days) and gains most with only 1 or 2 logged cycles. Symptoms are
shown as hints but never move the date, and it must not be used as contraception.

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS v4, installable web app with an offline shell |
| Backend | FastAPI, Pydantic, SQLAlchemy, SQLite |
| Retrieval | `intfloat/multilingual-e5-small`, embedded Qdrant, BM25, Reciprocal Rank Fusion |
| Language model | Groq `openai/gpt-oss-120b` with `gpt-oss-20b` fallback (Gemini also supported) |
| Models | Hierarchical Bayes (period), logistic regression (triage classifier, PCOS, anaemia) |
| Integrations | Model Context Protocol server (`mcp` Python SDK), Jan Aushadhi generic-medicine list (PIB, Dec 2025) |
| Testing | pytest (412 tests), frozen evaluation sets with locks and code fingerprints |

## Quick start

You need Python 3.12, Node 22 with `pnpm`, and about 2 GB of disk for PyTorch and the embedding model.

**1. Backend**

```bash
cd backend
python3 -m venv .venv && source .venv/bin/activate
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements.txt

cp ../.env.example .env                     # add your Groq key as GROQ_API_KEY
python -m app.knowledge.ingest --offline    # builds the search index from committed snapshots
uvicorn app.main:app --reload --port 8000   # API docs at http://127.0.0.1:8000/docs
```

Without a key the assistant still works in retrieval-only mode and says so.

**2. Frontend**

```bash
cd frontend
pnpm install
pnpm dev        # http://127.0.0.1:5173
```

**3. Tests**

```bash
cd backend && .venv/bin/python -m pytest -q
cd ../frontend && pnpm typecheck && pnpm build
```

<details>
<summary><b>Windows (PowerShell) setup</b></summary>

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements.txt

Copy-Item ..\.env.example .env
python -m app.knowledge.ingest --offline
uvicorn app.main:app --reload --port 8000

# Tests
.\.venv\Scripts\python.exe -m pytest -q
cd ..\frontend; pnpm typecheck; pnpm build
```

</details>

<details>
<summary><b>Evaluation commands</b></summary>

```bash
cd backend
.venv/bin/python -m evaluation.run_final_blind evaluation/final_blind_cases.json   # blind triage set (runs once)
.venv/bin/python -m evaluation.run_triage_eval --calibrate     # triage: rules vs rules + semantic
.venv/bin/python -m evaluation.run_pressure_eval --split test  # multi-turn family pressure
.venv/bin/python -m evaluation.run_context_eval                # cycle-aware triage
.venv/bin/python -m evaluation.run_retrieval_eval              # dense vs hybrid retrieval
.venv/bin/python -m evaluation.run_period_eval                 # period prediction (needs pandas, openpyxl)
.venv/bin/python -m evaluation.run_pcos_eval                   # PCOS (needs scikit-learn)
```

The period, PCOS and anaemia datasets are not committed; see [Datasets](#datasets-and-attribution) for where to get them.
</details>

<details>
<summary><b>Configuration</b></summary>

All settings come from environment variables; see [`.env.example`](.env.example). Never commit `.env`.

| Variable | Purpose | Default |
|---|---|---|
| `LLM_PROVIDER` | `groq`, `gemini` or `none` | `groq` in the example file |
| `GROQ_API_KEY` | GroqCloud key | empty: retrieval-only mode |
| `GROQ_MODEL` / `GROQ_FALLBACK_MODEL` | Main and fallback model | `openai/gpt-oss-120b` / `openai/gpt-oss-20b` |
| `EMBEDDING_MODEL` | Sentence-transformers model | `intfloat/multilingual-e5-small` |
| `RETRIEVAL_MODE` | `hybrid` or `dense` | `hybrid` |
| `RETRIEVAL_TOP_K` | Passages retrieved | 6 |
| `DATABASE_URL` | SQLAlchemy URL | SQLite in `data/runtime/` |
| `AUTH_MODE` | `local` demo or `session` for hosted accounts | `local` |

</details>

<details>
<summary><b>Deployment</b></summary>

The backend deploys to Cloud Run from `backend/Dockerfile` (or from a laptop via `scripts/laptop-backend.command` + Cloudflare Tunnel) and the frontend to Vercel, with `/api` proxied on the same origin so each user's `HttpOnly` session cookie stays first-party. Users sign up and log in individually on the site (with rate limiting and in-app password change; email-based password reset is a hosted-SMTP future step). To claim preserved pre-migration local records, run `python -m app.accounts --claim-legacy --email ... --password ...`.
Step-by-step guide: [docs/deploy.md](docs/deploy.md).
</details>

## Project structure

```
backend/
  app/
    triage/       rules, semantic matcher, classifiers, conversation safety, prepared guidance
    rag/          language detection, retrieval, prompts, LLM providers, citation checks
    cycles/       period prediction model and prior
    pcos/         PCOS self-check model
    anemia/       eyelid-colour demo model
    knowledge/    source ingestion: fetch, extract, chunk, index; Indian guidelines used with permission (local-only text)
    medicines/    Jan Aushadhi list and lookup
    mcp_server.py SakhiSahay as MCP tools
    api/          FastAPI routes
  data/knowledge/ source manifest and committed text snapshots
  evaluation/     frozen test sets and evaluation scripts
  tests/          pytest suite
frontend/src/
  features/       welcome, onboarding, dashboard, assistant, tracker, checks, pcos, doctors, privacy, sources
  components/     design-system components and layout
docs/
  evaluation/     every result in this README, with method and limits
```

## Privacy and safety

- Health records stay in the app's own database and never enter the search index or a model prompt unless she ticks "Use my tracker summary".
- Logs hold counts and timings only, never questions, answers or symptoms.
- With Live AI off, no message text is sent to any model (tested).
- PCOS answers are discarded after scoring; the result is saved only if she chooses.
- The visit summary is made when she asks and never stored or sent anywhere by the app.
- She can download or delete all her data from the Privacy page.
- The MCP server is read-only and only talks to the app on the same computer; the Jan Aushadhi lookup reads no records and sends nothing anywhere.

## Limitations

- **No clinician review.** All triage labels were written by the team or by AI tools.
- **Offline triage generalises poorly** to conditions without a rule (67% of urgent messages caught on the blind set).
- **Training data is not Indian** for period prediction (North American cycle data), and PCOS comes from one Kerala dataset.
- **Not production-hardened** and not compliant with any health-data regulation.

More detail: [full project details](docs/project-details.md), [architecture](docs/architecture.md), [MCP setup](docs/mcp.md),
[related work](docs/related-work.md), [roadmap](docs/roadmap.md), [demo script](docs/demo-script.md), [evaluation reports](docs/evaluation/).

## Datasets and attribution

- **Knowledge sources:** World Health Organization (CC BY-NC-SA 3.0 IGO), NHS website, US CDC (public domain), and the National Health Mission, Ministry of Health and Family Welfare, Government of India. Reproduced for non-commercial academic use; per-source notes are in `backend/data/knowledge/sources.yaml`.
- **Period prediction:** Najmabadi S, Stanford J, *Menstrual Cycles Length of Women in the USA and Canada, 1990-2013*, The Hive, University of Utah, doi:10.7278/S50d-4gxs-s4hj (CC BY-NC 3.0); and Fehring RJ, [*Menstrual Cycle Data* (2012)](https://epublications.marquette.edu/data_nfp/7), Marquette University. Place both CSVs in `backend/data/cycles/raw/`.
- **PCOS:** [Kerala PCOS dataset](https://www.kaggle.com/datasets/prasoonkottarathil/polycystic-ovary-syndrome-pcos) (P. Kottarathil, Kaggle). Place the files in `backend/data/pcos/raw/`.
- **Jan Aushadhi:** *The list of 2110 generic medicines under PMBJP till 31.12.2025*, Annexure, Press Information Bureau, Government of India (parsed into `backend/data/medicines/jan_aushadhi_medicines.csv`; the PDF has 2,111 numbered rows).
- **Indian guidelines, used with permission:** ICMR-NIN *Dietary Guidelines for Indians* (2024) and FOGSI Focus *PCOS and Lifestyle Modification*. Both allowed their use in this project (non-commercial). The assistant answers from and cites them; their text is indexed on the demo server only and never committed ([details](docs/knowledge-sources.md)).
- **Anaemia:** Eyes-defy-anemia, G. Dimauro, R. Maglietta, T. Bai, S. Kasiviswanathan, IEEE DataPort, doi:10.21227/t5s2-4j73 (CC BY 4.0). Only derived colour features are committed, no photos.
- **Method:** Li K, Urteaga I, Shea A, Vitzthum VJ, Wiggins CH, Elhadad N, [*A generative, predictive model for menstrual cycle lengths that accounts for potential self-tracking artifacts in mobile health data*](https://arxiv.org/abs/2102.12439) (2021).

SakhiSahay is not affiliated with or endorsed by any of these organisations.

## Contributing

Contributions are welcome! To contribute:

1. Fork this repository and clone your fork.
2. Create a feature branch from `main` (e.g. `git checkout -b docs/improve-readme`).
3. Make your changes and verify tests pass (`pytest` for `backend/`, `pnpm typecheck && pnpm build` for `frontend/`).
4. Commit with your GitHub-linked email and open a Pull Request against `main`.

---

<div align="center">

Built by **Siddarth Valasubramanian** · B.Tech CSE, UPES Dehradun · [GitHub](https://github.com/SiddarthValas) · [LinkedIn](https://www.linkedin.com/in/siddarth-valasubramanian)

</div>
