[![pipeline](https://github.com/Illuminatyq/jobfit/actions/workflows/pipeline.yml/badge.svg?branch=main)](https://github.com/Illuminatyq/jobfit/actions/workflows/pipeline.yml)
[![docker](https://github.com/Illuminatyq/jobfit/actions/workflows/docker.yml/badge.svg?branch=main)](https://github.com/Illuminatyq/jobfit/actions/workflows/docker.yml)
[![Allure](https://img.shields.io/badge/report-Allure-orange)](https://illuminatyq.github.io/jobfit/)
[![Eval](https://img.shields.io/badge/eval-gates-brightgreen)](https://illuminatyq.github.io/jobfit/eval/latest.md)
![Python](https://img.shields.io/badge/python-3.11-blue)

# JobFit

[RU](README.md) | **EN**

Explainable resume-to-vacancy fit analysis. Input: vacancy text and a candidate profile.
Output: coverage, confirmed skills, gaps and critical gaps, each with the vacancy quote
it came from.

This is a QA and DevOps showcase: how the product is tested matters as much as the product.

- Allure report: https://illuminatyq.github.io/jobfit/
- Eval report: https://illuminatyq.github.io/jobfit/eval/latest.md
- Case study: https://illuminatyq.github.io/en/projects/jobfit/
- Docker image: `ghcr.io/illuminatyq/jobfit:latest`

## Why

Applications get rejected without explanation, and one resume goes to every vacancy.
JobFit shows which required skills are missing from a profile before you apply.

The core is deterministic, with no LLM: the same input always gives the same result,
so quality is measured with metrics on a golden dataset instead of by eye.

## Example

```bash
curl -s -X POST http://localhost:8000/api/analyze \
  -H 'Content-Type: application/json' \
  -d '{"vacancy": "Обязательно: Postman, MySQL, Docker. Будет плюсом: Playwright, Kubernetes.",
       "profile": "API-тестирование через Postman, проверка данных в MySQL.",
       "save": false}'
```

The taxonomy currently targets Russian-language vacancies. Response (trimmed):

```json
{
  "coverage": 55,
  "confirmed": ["mysql", "postman"],
  "critical_gaps": [{"skill_id": "docker", "priority": "must"}],
  "gaps": [
    {"skill_id": "docker", "priority": "must"},
    {"skill_id": "kubernetes", "priority": "nice"},
    {"skill_id": "playwright", "priority": "nice"}
  ]
}
```

With `"save": true` the analysis is stored in PostgreSQL and the response includes an `id`.

## Quick start

```bash
cp .env.example .env
docker compose up --build
```

API at http://localhost:8000, OpenAPI docs at http://localhost:8000/docs.
Alembic migrations run on container start.

Local Python 3.11:

```bash
pip install -e ".[dev]"
python -m jobfit.entrypoints.cli --vacancy vacancy.txt --profile profile.txt --json
uvicorn jobfit.entrypoints.api:app --reload
```

## Architecture

Ports and adapters: domain logic knows nothing about the database or HTTP.

| Layer | Contents |
|---|---|
| `domain` | text normalization, skill extraction, taxonomy, scoring, hints |
| `app` | `analyze` use case |
| `ports` | `AnalysisRepository` (Protocol) |
| `adapters` | SQLAlchemy repository, JSON taxonomy loader |
| `entrypoints` | CLI, FastAPI (`/healthz`, `/api/analyze`, static), `eval_cli` |

## Testing strategy

| Level | What it checks | Where |
|---|---|---|
| unit | domain, CLI, API via TestClient, repo and secret hygiene | in-memory SQLite |
| property | scoring and normalization invariants with hypothesis | — |
| integration | Alembic migrations, repository, schema | real PostgreSQL 17 |
| eval | quality on the golden dataset `eval/golden.json` | CI gate |
| UI | Playwright UI-01…UI-14 against the portfolio website | Chromium, Firefox, WebKit |
| container smoke | built image: healthz, static files, DB write | docker.yml |

Eval: 10 cases, G01–G08 gate the build, K01–K02 are known limitations shown in the report.
Current extraction F1, confirmation F1 and priority accuracy are 1.00, coverage MAE is 0.0.

## CI/CD

- `pipeline.yml`: quality, then unit / integration / UI matrix, then report to GitHub Pages.
  Runs on PRs, pushes to main, every 3 days and on demand.
- The report job refuses to publish unless unit, integration and UI results are all present.
- `docker.yml`: multi-stage non-root image, `sha` and `latest` tags in GHCR,
  smoke test against Postgres.

## Key decisions

| Decision | Why |
|---|---|
| Deterministic core without an LLM | reproducibility and measurable quality |
| Ports and adapters | the domain is tested without a DB or HTTP |
| SQLite in unit, PostgreSQL in integration | fast unit tests, honest schema checks |
| Eval gates as a separate test type | product quality is measured, not claimed |
| Website UI tests in this pipeline | one pipeline, one report; expand and contract for site changes |

Out of MVP on purpose: LLM layer, job board parsing, auth, billing.

---

Author: Danil Stepaniuk, QA Engineer — [portfolio](https://illuminatyq.github.io/en/) · [Telegram](https://t.me/illumianty)
