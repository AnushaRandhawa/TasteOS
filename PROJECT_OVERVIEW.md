# TasteOS: Project Overview

Recipe recommendations for a user's taste, diet and pantry, plus recipe rewriting (vegan, gluten-free, allergen swaps, "cook with what I have").
A five-member team project built to **MLOps Level 2 (CI/CD pipeline automation)**: every change is tested and deployed automatically, the system is monitored, and new user feedback can trigger retraining with a logged decision.

> **Status:** the demo server (AWS EC2) has been shut down to stop cost, so there is no live link. Code, workflows, dashboards and run evidence (in form of screenshots) are in this repo readme.


## The MLOps loop

| Stage | What happens | Where |
|---|---|---|
| Data | ingest, clean, validate (Pandera), version with DVC and S3 (tags `data-v1`, `data-v2`) | `data/`, `data/dvc.yaml` |
| Models | popularity, content-based, collaborative and hybrid models compared on a time-based split, tracked in MLflow | `models/` |
| Registry | model `tasteos-recommender`; the `champion` alias marks what serves | MLflow |
| Serving | the API loads the registry model at startup (`RECOMMENDER_BACKEND=mlflow`) | `app/backend/` |
| Feedback | app events are exported to a CSV, validated and ingested | `data/feedback/`, `data/tasteos_data/feedback.py` |
| Drift gate | PSI per feature; warn 0.10, fail 0.25 | `data/tasteos_data/check_drift.py` |
| Retrain | `dvc repro`, drift gate, train, evaluate, log decision | `infra/retrain/retrain.py` |
| Decision | `evaluate.py` exits 0 (candidate beats champion), 1 (does not) or 2 (error); outcome is `would_promote`, `rejected`, `skipped` or `error` | `models/evaluate.py` |
| Promotion | **human-approved by design**; the loop never changes Production | registry |
| Rollback | one command moves `champion` back, then restart the API | `infra/retrain/rollback.py` |

Run the loop on a server: `python3 infra/retrain/retrain.py` (options `--force`, `--skip-dvc`). Decisions are appended to `infra/retrain/decisions.jsonl` and published to Prometheus. Training takes about 25 seconds and evaluation 30+ minutes, so it runs in the background.

## DevOps

| Area | Implementation |
|---|---|
| CI (`ci.yml`) | `lint-test` (ruff, black, pytest) and `docker` (Compose check and image build) are required on every PR; `data-ci.yml` runs the data tests; `autofix-lint.yml` fixes style on branches |
| CD (`deploy.yml`) | merge to `main`, SSH to EC2, stash generated pipeline files, `git pull --ff-only`, `docker compose up -d --build`, then a `/health` smoke test with retries |
| Infrastructure | one AWS EC2 node (Sydney), Elastic IP, IAM instance profile, S3 as the DVC remote; created with AWS CLI commands (Terraform is future work) |
| Monitoring | Prometheus scrapes `/metrics`; Pushgateway carries the batch drift result; Grafana dashboard provisioned from the repo (9 panels); 4 alert rules; CloudWatch heartbeat and status-check alarms email through SNS |
| Demo operations (`demo-actions.yml`) | one-click actions: `inject_drift`, `publish_drift`, `start_loop`, `loop_status`, `simulate_promote_v2`, `rollback_to_v1`, `restart_api`, `reset` (need a running server and its GitHub secrets) |

Deployment type: in-place recreate (about 25 s of API downtime). Moving the registry alias switches models like a blue/green switch.

## Results from the demo run

- **Drift detection:** PSI was 0.0714 on normal data. After injecting a simulated vegan-heavy cohort (1,500 events from 150 users) it rose to about 5.2 to 9.6 against a fail threshold of 0.25, and the dashboard and the `DataDriftDetected` alert fired.
- **Retraining decision:** the candidate trained on the new events scored NDCG@10 0.009257 against the champion's 0.009301 on the same split, so the loop logged `rejected` and the champion stayed in Production.
- **Rollback:** promoting v2 by hand and rolling back to v1 were verified in both directions, each followed by an API restart that reloaded the registry model.
- **GenAI rewrite:** about 1,900 tokens, USD 0.0004 and 2 seconds per Gemini rewrite, with a diet/allergen guardrail and a rules-only fallback.

## Tech stack

Python, pandas, scikit-learn | DVC, Pandera, Evidently | MLflow | FastAPI, Postgres, React (Vite) + nginx | Gemini API with a rules-only fallback | Docker Compose | GitHub Actions | Prometheus, Pushgateway, Grafana | AWS EC2, S3, IAM, CloudWatch, SNS

## Run locally

Requires Docker Desktop and Git.

```bash
cp .env.example .env        # set your own passwords; never commit .env
docker compose up -d --build
```

| Service | Address |
|---|---|
| Web app | `http://localhost:8080` |
| API docs | `http://localhost:8000/docs` |
| MLflow | `http://localhost:5000` |
| Prometheus | `http://localhost:9090` |
| Grafana (user admin) | `http://localhost:3000` |

Main `.env` switches: `RECOMMENDER_BACKEND` (`mock` or `mlflow`), `MLFLOW_MODEL_URI`, `MODIFIER_BACKEND`, `GEMINI_API_KEY` (optional; without it rewrites use the rules-only path), `SECRET_KEY`.

The full dataset and trained models are not stored in git. They were versioned with DVC in an S3 bucket that has been deleted, so the quick start uses the mock recommender; the retraining loop needs the dataset rebuilt from the public Food.com data with `dvc repro` (see `data/README.md`).

Tests: `pip install -r requirements-dev.txt`, then `pytest -q`.

## Team rules

1. Pull requests only; CI must be green.
2. If it does not run in CI or in `docker compose`, the repo is broken, not the person. Fix repo or docs first, then discuss.
3. Stubs first: every contract ships a working fake so nobody waits.
4. No secrets in git. Use `.env` locally and GitHub Secrets in CI.
