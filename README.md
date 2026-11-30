# Questionnaire-AI

Questionnaire-AI is an interview-practice app for data science and related roles. Learners choose a subject and difficulty, complete a five-question assessment, and review their score, answer explanations, and AI-generated feedback.

## Problem Statement

Preparing for data science interviews requires consistent practice across different difficulty levels. Questionnaire-AI makes this practice accessible by generating interview questions with a large language model and serving them through a web app. The project also explores how to structure, test, and deploy an AI-powered application backed by a relational database.

## Features

- **Four difficulty levels.** Choose Easy, Medium, Hard, or Production grade.
- **Eight subjects.** Practice SQL, Python, Statistics, Data Science, Machine Learning, Deep Learning, MLOps, or AI Engineering.
- **AI-generated assessments.** The API retrieves five matching questions from the question bank when available. It generates a new set through OpenAI or Groq when the bank has fewer than five matches.
- **React interface and REST API.** React handles the user experience. FastAPI handles request validation, generation, scoring, and storage.
- **Saved progress.** Google sign-in and PostgreSQL-backed storage let learners resume drafts and review completed assessments.
- **Scores and feedback.** The API returns scores after submission and generates personalized feedback in the background.
- **Separate hosting.** The repository includes configuration for a Netlify frontend and a Modal backend.

## System Architecture

```mermaid
flowchart LR
    User[Browser] --> UI[React frontend]
    UI --> API[FastAPI REST API]
    API --> Service[Assessment and scoring service]
    API --> Google[Google OAuth]
    API --> DB[(PostgreSQL)]
    Service --> LLM[OpenAI or Groq]
    Seeder[Question seeder] --> DB
    Seeder --> Mistral[Mistral]
```

| Component | Responsibility |
| --- | --- |
| React frontend | Handles sign-in, assessment setup, draft answers, submission, and history. |
| FastAPI backend | Validates requests, checks sessions and attempt ownership, and coordinates persistence. |
| Assessment service | Builds prompts, validates generated questions, scores answers, and requests feedback. |
| PostgreSQL | Stores identities, sessions, attempts, questions, answers, results, feedback, and the reusable question bank. |
| Question seeder | Uses Mistral to generate reusable questions by subject and difficulty. |

## Technology Stack

| Area | Technology |
| --- | --- |
| Frontend | React, Vite, Tailwind CSS, Axios |
| Backend | Python, FastAPI, Uvicorn, Pydantic |
| AI providers | OpenAI Responses API, Groq, Mistral for question-bank seeding |
| Database | PostgreSQL, SQLAlchemy async ORM, asyncpg, Alembic |
| Identity | Google OAuth and revocable application sessions |
| Deployment and automation | Netlify, Modal, Docker Compose, GitHub Actions |

## Repository Structure

```text
.
├── backend/
│   ├── app/                FastAPI routes, services, models, and configuration
│   ├── migrations/         Alembic environment and schema revisions
│   ├── scripts/            Question-bank seeding
│   └── tests/              Backend tests and validation scripts
├── frontend/
│   ├── src/                React UI and API client
│   ├── public/             Static assets and Netlify SPA routing
│   └── tests/              Browser smoke test
├── .github/workflows/      Scheduled and manual question seeding
├── .env.example            Environment variable template
├── alembic.ini             Migration configuration
├── docker-compose.yml      Frontend and backend container setup
├── modal_app.py            Modal backend configuration
└── requirements.txt        Python dependencies
```

## API Documentation

Start the backend to explore the API in [Swagger UI](http://127.0.0.1:8000/docs) or [ReDoc](http://127.0.0.1:8000/redoc). Assessment routes and the profile route require an application session token in the `Authorization: Bearer <token>` header.

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/health` | Check that the API responds. |
| GET | `/api/v1/auth/login` | Get the Google consent URL and sign-in state. |
| GET | `/api/v1/auth/authenticate` | Exchange `code` and `state` for a user profile and session token. |
| GET | `/api/v1/auth/me` | Get the signed-in user's profile. |
| POST | `/api/v1/auth/logout` | Revoke the application session. |
| GET | `/api/v1/examinations/options` | List subjects, difficulty levels, and the question count. |
| GET | `/api/v1/examinations/history` | Get recent attempts and performance summaries. |
| POST | `/api/v1/examinations` | Create a five-question assessment. |
| GET | `/api/v1/examinations/{attempt_id}` | Retrieve an assessment and its draft answers. |
| PUT | `/api/v1/examinations/{attempt_id}/answers` | Save draft answers. |
| POST | `/api/v1/examinations/{attempt_id}/submit` | Submit answers and get the score and review. |
| GET | `/api/v1/examinations/{attempt_id}/result` | Retrieve the result and feedback status. |
| POST | `/api/v1/examinations/{attempt_id}/feedback` | Retry feedback generation. |
| POST | `/api/v1/examinations/{attempt_id}/discard` | Discard an unfinished attempt. |
| POST | `/api/v1/examinations/seed-tick` | Request a background seeding run. |

For `POST /api/v1/examinations`, send a body like this.

```json
{
  "request_id": "a88e637e-4515-4dea-8f02-616857fe5eab",
  "subject": "Data Science",
  "level": "Medium"
}
```

Use a new UUID for each intended attempt. Subject and level values are case-sensitive. Draft and submission requests use an `answers` array containing `question_id` and `selected_options` for each question. Option indexes start at zero. Submission requires an answer for all five questions. The result includes the score, correct choices, explanations, and feedback status.

## Local Setup

Use Python 3.11, Node.js 22.12 or later, npm, and a reachable PostgreSQL database. Run the backend and frontend in separate terminals.

### Backend

Run these commands from the repository root in PowerShell.

```powershell
python -m venv .venv-local
.\.venv-local\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Set the PostgreSQL connection string and Google OAuth credentials in `.env`. Register `http://localhost:8501` as an authorized redirect URI on a Google OAuth web application client. Configure an OpenAI or Groq API key for on-demand generation and leave unused provider keys empty.

Apply the database migrations and initialize the question-bank table separately. Starting with an empty bank enables on-demand generation without running the paid seeding pipeline.

```powershell
$env:PYTHONPATH = (Resolve-Path .\backend).Path
.\.venv-local\Scripts\python.exe -m alembic upgrade head

@'
import asyncio

from app.db.session import async_engine
from app.models.question_bank import QuestionBank

async def main():
    async with async_engine.begin() as connection:
        await connection.run_sync(QuestionBank.__table__.create, checkfirst=True)
    await async_engine.dispose()

asyncio.run(main())
'@ | .\.venv-local\Scripts\python.exe -

.\.venv-local\Scripts\python.exe -m uvicorn app.main:app --app-dir backend --host 127.0.0.1 --port 8000 --reload
```

### Frontend

Open a separate terminal at the repository root and start Vite.

```powershell
cd frontend
npm ci
npm run dev
```

Open the [local app](http://localhost:8501). Vite forwards `/api` requests to the backend on port `8000`. Use the exact frontend URL registered with Google when testing sign-in.

## Environment Variables and Security

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL`, `LAYER_BASE_CONNECTION_STRING` | PostgreSQL connection string. The backend gives `DATABASE_URL` precedence. |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google OAuth web client credentials. |
| `GOOGLE_REDIRECT_URI` | Browser callback URL. Defaults to `http://localhost:8501`. |
| `OPENAI_API_KEY`, `OPENAI_MODEL` | On-demand generation and feedback. The default model is `gpt-4.1`. `LAYER_BASE` is a legacy fallback for the key. |
| `GROQ_API_KEY`, `GROQ_MODEL` | Alternative provider for generation and feedback. The default model is `openai/gpt-oss-120b`. |
| `MISTRAL_API_KEY`, `QUESTION_GENERATION_BATCH_SIZE` | Question-bank seeding key and target number of questions per run. The default target is 100. |
| `TELEGRAM_BOT_TOKEN` | Token for the optional Telegram quiz bot. |
| `CORS_ORIGINS` | Comma-separated list of additional allowed frontend origins. |
| `VITE_API_BASE_URL` | Public backend base URL, including `/api/v1`. Set it in `frontend/.env.local` or in the frontend hosting environment. |

Keep credentials in the backend environment or the hosting provider's secret store. Commit only placeholders in the [environment template](.env.example). Vite exposes `VITE_` variables to the browser, so reserve that prefix for public configuration. The backend stores hashed session tokens and checks attempt ownership. Hosted deployments should use HTTPS and explicit frontend origins.

## Database Design

| Table or group | Data stored |
| --- | --- |
| `users` | Google identity, email, display name, and creation timestamp. |
| `oauth_states`, `login_sessions`, `login_events` | Expiring sign-in state, revocable hashed sessions, and successful sign-ins. |
| `assessment_attempts` | Owner, subject, difficulty, generation metadata, status, and timestamps. |
| `questions`, `answers` | Attempt-specific questions, answer keys, explanations, and learner selections. |
| `results`, `feedback` | One score and up to one feedback record per submitted attempt. |
| `question_bank` | Reusable questions organized by subject and difficulty. |

Each attempt stores its own questions and answer keys. Multiple-answer scoring requires an exact match. The backend commits the result before requesting AI feedback, so a provider error leaves the score available. Alembic manages the assessment and identity schema. The question-bank table is initialized separately.

## Testing and Validation

Run the backend suite from the repository root with `backend` on the Python module path.

```powershell
$env:PYTHONPATH = (Resolve-Path .\backend).Path
.\.venv-local\Scripts\python.exe -m unittest discover -s backend/tests -v
```

The backend suite uses SQLite and mocks external providers. Run the frontend checks from the `frontend` directory.

```powershell
npm run lint
npm run build
```

The [browser smoke test](frontend/tests/ui-smoke.cjs) uses Playwright, Chrome, and fixture responses. The [PostgreSQL smoke script](backend/tests/postgres_smoke.py) exercises writes and concurrency in a disposable schema with mocked LLM responses. It requires `CREATE SCHEMA` permission. The [live matrix](backend/tests/live_matrix.py) exercises provider generation and database writes across all 32 subject and difficulty combinations and uses paid provider calls.

Run these opt-in checks from the repository root with the same `PYTHONPATH` as the backend setup.

```powershell
.\.venv-local\Scripts\python.exe -m backend.tests.postgres_smoke
.\.venv-local\Scripts\python.exe -u -m backend.tests.live_matrix --concurrency 3
```

For hosted validation, check `/health`, complete an assessment, reload the attempt history, and confirm the corresponding attempt, question, answer, result, and feedback records in PostgreSQL.

## Deployment

- **Frontend on Netlify.** Use `frontend` as the base directory, `npm run build` as the build command, and `dist` as the publish directory. Set `VITE_API_BASE_URL` to the hosted backend URL ending in `/api/v1`. The frontend includes a redirect rule for single-page application routes.
- **Backend on Modal.** The [Modal configuration](modal_app.py) exposes FastAPI as an ASGI application and reads credentials from the `questionnaire-secrets` secret. Apply the database migrations and initialize the question bank before starting the service. Configure the frontend origin and register the matching Google OAuth callback URL.
- **Container option.** [Docker Compose](docker-compose.yml) runs the frontend and backend as separate services against a configured PostgreSQL database.

## Version Control Workflow

Create a feature branch from `main`, keep commits focused, and run the relevant checks before opening a pull request. Describe behavior changes and identify any database migrations or deployment settings the change requires. The current [GitHub Actions workflow](.github/workflows/generate_questions.yml) runs scheduled and manual question seeding. Pull-request test automation is a future improvement.

The React assessment app comes from the [upstream Questionnaire-AI project](https://github.com/dipk6545/Questionnaire-AI).

## Current Status and Limitations

- The React application includes Google sign-in, four difficulty levels, saved assessments, scoring, and AI-generated feedback.
- PostgreSQL persistence is implemented. Production database writes and the hosted sign-in-to-results flow still require end-to-end verification.
- On-demand generation validates a mix of four single-answer questions and one multiple-answer question. Question-bank selection can return a different mix.
- The Google OAuth callback checks token claims with signature verification disabled. Enable signature verification before relying on this flow in production.
- The scheduled seeding workflow still needs to pass `MISTRAL_API_KEY` to the seeding script.

## Key Engineering Learnings

- Separate frontend and backend responsibilities so the UI, API, and storage can be tested and deployed independently.
- Design and test REST API contracts for validation, authentication, and repeat submissions.
- Integrate a language model through an API and validate structured output before building an assessment.
- Manage credentials through environment variables and hosting secrets.
- Connect Python services to PostgreSQL and apply schema changes through migrations.
- Debug differences between local and hosted environments, including API URLs, connection settings, and OAuth redirects.
- Use Git branches and pull requests to make changes easier to review.
- Deploy the frontend and backend separately and validate the hosted application end to end.
- Verify successful question generation and successful database persistence independently.

## Future Improvements

- Resolve any production database logging issues and verify persistence end to end.
- Expand integration tests for PostgreSQL writes and concurrent submissions.
- Improve error handling and operational logging.
- Add automated testing to the GitHub pull-request workflow.
- Add observability for API latency, provider failures, and background feedback.
- Enable Google ID-token signature verification. Extend the existing authentication and question history if future product requirements call for it.