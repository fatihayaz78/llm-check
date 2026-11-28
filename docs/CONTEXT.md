# Working notes

My running notes for Kalkan: what it is, how I work on it, where it stands and what comes next. I update this file at the end of each working session. Design choices go to `DECISIONS.md`.

## What Kalkan is

A Turkish-first prompt-injection detection service. Applications send untrusted text (user messages, retrieved documents, tool output) to Kalkan before calling their LLM; Kalkan returns `allow`, `flag` or `block` with the reason. I designed it to be reused by any chatbot or LLM product over HTTP.

I am building it as my graduation project for the MSc in Data Science & AI at Bahçeşehir University (non-thesis track). It is a product build rather than a research study: success means a working, documented service.

- **Author:** Fatih Ayaz ([github.com/fatihayaz78](https://github.com/fatihayaz78))
- **Repository:** github.com/fatihayaz78/llm-check

## How I work

- **Branches and PRs:** one branch per change (`feature/…`, `fix/…`, `refactor/…`, `docs/…`), merged into `main` through a pull request.
- **Commits:** conventional style (`feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `chore:`), imperative mood.
- **Quality bar:** layered architecture and SOLID (see `ARCHITECTURE.md`); every change keeps `pytest -q` green and comes with tests for new behaviour; notable choices go to `DECISIONS.md`.
- **Language:** code and documentation in English; test data and examples in Turkish.

## Environment

- Kalkan runs as its own Docker Compose project `kalkan` on host port **8088**, with named volumes `kalkan-models` and `kalkan-db`. It shares my Docker host with other Compose stacks, so it must not reuse their ports or names.
- v1 needs no GPU. I will train the transformer stage later on a GPU machine or Colab.
- Secrets live in `.env` (git-ignored); `.env.example` documents every variable.

## Current status (v0.3.0)

Done:
- Detection: Turkish normaliser, 5 rules + Base64 decoding, char n-gram TF-IDF + LR screening model; pluggable transformer stage.
- Service: `/v1/check`, `/check/batch`, `/check/messages`, `/feedback`; admin review, retrain and model versions with live activation; API keys, per-client policies, SQLite audit log, Prometheus metrics.
- UI: demo page (`/`) with presets, disguise buttons and "report wrong result"; admin page (`/admin`).
- Python client SDK with fail-closed/open behaviour; examples for FastAPI, RAG, LangChain and Node.
- Layered architecture (ports and adapters), 36 tests.

Known limitations:
- The training data is template-generated (~1k rows) and the benign test set has only 8 samples, so the metrics are not meaningful yet.
- The offline red-team mode (mutation) finds nothing on its own training transforms; real evasions need the LLM mode.
- No CI yet.

## Next steps

1. **Real data (week 1):** a script that downloads and machine-translates a public injection set (e.g. deepset/prompt-injections); 1,000+ Turkish benign requests and 300+ hard negatives; spot-check the translations; first meaningful metrics.
2. **CI:** GitHub Actions running `pytest` on every PR.
3. **Weeks 2–4:** threshold tuning against the acceptance targets, demo polish, docs.
4. **Later:** BERTurk scoring stage, LLM red-team rounds, LangChain/LlamaIndex packages, Postgres adapter.

## v1 plan and acceptance targets

| Week | Work |
| --- | --- |
| 1 | Dataset, normaliser, rules |
| 2 | Screening model + evaluation |
| 3 | API, demo UI, Docker |
| 4 | Docs, tests, demo |

v1 is done when it catches ≥90% of injections in the test set, blocks ≤2% of benign requests and answers in <50 ms on CPU.

## Open questions

- Which public datasets' licences allow redistributing translated samples?
- Should the repository be private until the graduation demo?

## Work log

Newest first.

- **2026-11-28** - First version published: detection pipeline, service and API, demo and admin UI, Python client, Docker setup, tests and documentation.
