[![pipeline](https://github.com/Illuminatyq/jobfit/actions/workflows/pipeline.yml/badge.svg?branch=main)](https://github.com/Illuminatyq/jobfit/actions/workflows/pipeline.yml)
[![docker](https://github.com/Illuminatyq/jobfit/actions/workflows/docker.yml/badge.svg?branch=main)](https://github.com/Illuminatyq/jobfit/actions/workflows/docker.yml)
[![Allure](https://img.shields.io/badge/report-Allure-orange)](https://illuminatyq.github.io/jobfit/)
[![Eval](https://img.shields.io/badge/eval-gates-brightgreen)](https://illuminatyq.github.io/jobfit/eval/latest.md)
![Python](https://img.shields.io/badge/python-3.11-blue)

# JobFit

**RU** | [EN](README.en.md)

Объяснимый анализ соответствия резюме вакансии. На входе текст вакансии и профиль кандидата,
на выходе процент покрытия, подтверждённые навыки, пробелы и критичные пробелы — каждый
с цитатой из вакансии, откуда он взялся.

Проект — QA и DevOps-витрина: здесь важен не только продукт, но и то, как он проверяется.

- Allure-отчёт: https://illuminatyq.github.io/jobfit/
- Eval-отчёт: https://illuminatyq.github.io/jobfit/eval/latest.md
- Разбор проекта: https://illuminatyq.github.io/projects/jobfit/
- Docker-образ: `ghcr.io/illuminatyq/jobfit:latest`

## Зачем

Отклики отклоняют без объяснения причин, а одно резюме уходит на все вакансии подряд.
JobFit показывает до отклика, каких обязательных требований нет в профиле.

Ядро детерминированное, без LLM: одинаковый вход всегда даёт одинаковый результат.
Поэтому качество измеряется метриками на эталонном датасете, а не на глаз.

## Пример

```bash
curl -s -X POST http://localhost:8000/api/analyze \
  -H 'Content-Type: application/json' \
  -d '{"vacancy": "Обязательно: Postman, MySQL, Docker. Будет плюсом: Playwright, Kubernetes.",
       "profile": "API-тестирование через Postman, проверка данных в MySQL.",
       "save": false}'
```

Ответ (сокращён):

```json
{
  "coverage": 55,
  "taxonomy_version": "1.0.0",
  "confirmed": ["mysql", "postman"],
  "critical_gaps": [
    {"skill_id": "docker", "priority": "must", "snippet": "Обязательно: Postman, MySQL, Docker."}
  ],
  "gaps": [
    {"skill_id": "docker", "priority": "must"},
    {"skill_id": "kubernetes", "priority": "nice"},
    {"skill_id": "playwright", "priority": "nice"}
  ],
  "hints": ["Docker: обязательное требование вакансии. В профиле подтверждения нет..."]
}
```

С `"save": true` анализ сохраняется в PostgreSQL, в ответ добавляется `id`.

## Быстрый старт

### Docker Compose

```bash
cp .env.example .env
docker compose up --build
```

API: http://localhost:8000, документация OpenAPI: http://localhost:8000/docs.
Миграции Alembic накатываются при старте контейнера.

### Локально (Python 3.11)

```bash
python -m venv .venv
# Windows: .venv\Scripts\Activate.ps1   Linux/macOS: source .venv/bin/activate
pip install -e ".[dev]"

python -m jobfit.entrypoints.cli --vacancy vacancy.txt --profile profile.txt --json
uvicorn jobfit.entrypoints.api:app --reload
```

Для сохранения анализов нужен PostgreSQL: `docker compose up db`, затем `alembic upgrade head`.

## Архитектура

Порты и адаптеры: доменная логика не знает про базу данных и HTTP.

```mermaid
flowchart LR
    CLI[cli] --> APP
    API[FastAPI] --> APP
    EVAL[eval_cli] --> APP
    APP[app: analyze] --> DOMAIN
    subgraph DOMAIN[domain]
        N[normalize] --> E[extract] --> S[scoring]
        T[taxonomy] --> E
    end
    API --> PORT[[port: AnalysisRepository]]
    PORT -.-> SQL[adapter: SQLAlchemy]
    SQL --> PG[(PostgreSQL 17)]
    TAX[adapter: taxonomy.json] --> T
```

| Слой | Что внутри |
|---|---|
| `domain` | нормализация текста, извлечение навыков, таксономия, скоринг, подсказки |
| `app` | use-case `analyze` |
| `ports` | `AnalysisRepository` (Protocol) |
| `adapters` | SQLAlchemy-репозиторий, загрузка таксономии из JSON |
| `entrypoints` | CLI, FastAPI (`/healthz`, `/api/analyze`, статика), `eval_cli` |

## Стратегия тестирования

| Уровень | Что проверяет | Где |
|---|---|---|
| unit | домен, CLI, API через TestClient, гигиена репозитория и секретов | SQLite в памяти |
| property | инварианты скоринга и нормализации через hypothesis | — |
| integration | миграции Alembic, репозиторий, схема | реальный PostgreSQL 17 |
| eval | качество на эталонном датасете `eval/golden.json` | гейт в CI |
| UI | Playwright UI-01…UI-14 против сайта-портфолио | Chromium, Firefox, WebKit |
| container smoke | собранный образ: healthz, статика, запись в БД | docker.yml |

Маркеры pytest: `unit`, `property`, `contract`, `integration`, `api`, `e2e`, `eval`,
`security`, `slow`, `quarantine`, `req(id)`, `ui_landing`, `smoke`.

### Eval-гейты

10 кейсов: G01–G08 блокируют сборку, K01–K02 — известные ограничения, которые видны
в отчёте, но не блокируют.

| Метрика | Порог | Сейчас |
|---|---|---|
| extraction F1 | гейт | 1.00 |
| confirmation F1 | гейт | 1.00 |
| priority accuracy | гейт | 1.00 |
| coverage MAE | гейт | 0.0 |
| детерминизм | каждый кейс дважды | ok |

Известные ограничения:
- K01: MySQL в профиле пока не засчитывается как SQL.
- K02: «REST API» и «API REST» матчатся как разные навыки.

## CI/CD

```mermaid
flowchart LR
    Q[quality<br/>ruff, mypy strict] --> U[unit]
    Q --> I[integration<br/>Postgres 17]
    Q --> UI[ui<br/>chromium, firefox, webkit]
    U --> R[report<br/>Allure + eval]
    I --> R
    UI --> R
    R --> P[(gh-pages)]
    B[docker.yml: build] --> S[container smoke] --> G[(GHCR)]
```

- `pipeline.yml`: на PR, push в main, раз в 3 дня по расписанию и вручную.
- `report` публикует отчёт только если есть результаты unit, integration и UI —
  частичный отчёт не уходит на Pages.
- `docker.yml`: multi-stage non-root образ, теги `sha` и `latest`, smoke против Postgres.

## Локальные проверки

```bash
ruff check . && ruff format --check . && mypy
pytest -m "not integration and not e2e"
pytest -m integration                      # нужен PostgreSQL
python -m jobfit.entrypoints.eval_cli      # reports/eval/latest.md

pip install -e ".[dev,ui]" && playwright install chromium
pytest tests/ui_landing -m ui_landing --browser chromium
```

UI-тесты не входят в обычный `pytest`: им нужен extra `ui` и браузеры.

## Ключевые решения

| Решение | Почему |
|---|---|
| Детерминированное ядро без LLM | воспроизводимость и измеримое качество; LLM-слой — поверх, не вместо |
| Порты и адаптеры | домен тестируется без БД и HTTP |
| SQLite в unit, PostgreSQL в integration | быстрые unit-тесты и честная проверка схемы |
| Eval-гейты как отдельный вид тестов | качество продукта измеряется, а не декларируется |
| Отчёты на GitHub Pages | публичное доказательство тестирования |
| UI-тесты сайта в этом пайплайне | один пайплайн и один отчёт; изменения сайта по схеме expand and contract |

## Вне MVP

LLM-слой, парсинг hh.ru, авторизация, тарифы. Отложено осознанно.

## Безопасность

Секреты только в `.env` (в `.gitignore`) и GitHub Secrets. Гигиену репозитория держат
guard-тесты. Разборы инцидентов — в [`docs/bugs`](docs/bugs).

---

Автор: Данил Степанюк, QA Engineer — [портфолио](https://illuminatyq.github.io/) · [Telegram](https://t.me/illumianty)
