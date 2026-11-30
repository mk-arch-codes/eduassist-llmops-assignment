# EduAssist AI — LLMOps Assignment 2

Measures latency, token usage and cost of an LLM API, and versions, evaluates and promotes three prompts with the MLflow Prompt Registry.

## What is in this folder

| File | What it is |
|---|---|
| `eduassist_llmops.ipynb` | The notebook. Runs all three tasks end to end. |
| `eduassist_llmops.html` | The executed notebook, exported to HTML. |
| `latency_tokens_cost.csv` | Task 1 + 2: one row per request (latency, status, tokens, cost). |
| `prompt_evaluation_results.csv` | Task 3: the prompt comparison table (v1, v2, v3). |
| `prompt_responses_detail.csv` | Task 3: every raw response with its tokens, cost and JSON check. |
| `screenshots/` | MLflow UI screenshots: runs with metrics, run comparison, Prompt Registry, versions with `production` alias, prompt diff. |
| `report.pdf` / `report.md` | Final report (PDF, and its Markdown source). |
| `requirements.txt` | Pinned Python packages. |
| `.env.example` | Template for the environment variables. |

## Model, API and pricing

- Provider: Google Gemini Developer API, API version `v1beta`, SDK `google-genai`
- Model: `gemini-3.5-flash-lite`
- Price (paid tier, standard, text), checked **2026-11-30**, in **USD**: $0.30 per 1M input tokens, $2.50 per 1M output tokens (thinking tokens are billed as output).
  Source: https://ai.google.dev/gemini-api/docs/pricing

## Setup

Python **3.12** (tested with 3.12; 3.11+ should work).

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Required libraries (pinned in `requirements.txt`): `mlflow`, `google-genai`, `pandas`, `python-dotenv`, `jupyter`, `nbconvert`, `jinja2`.

## Environment variables

| Variable | Required | Purpose |
|---|---|---|
| `GEMINI_API_KEY` or `GOOGLE_API_KEY` | yes | Gemini API key (either name works). Get one at https://aistudio.google.com/apikey |
| `GEMINI_MODEL` | no | Model to call. Default `gemini-3.5-flash-lite`. If you change it, update the two price constants in the notebook. |
| `PAUSE_SECONDS` | no | Wait between calls, default `4`, to stay under free-tier rate limits. |
| `MLFLOW_TRACKING_URI` | no | Default `sqlite:///mlflow.db`. The Prompt Registry needs a database-backed store. |

```bash
cp .env.example .env    # then put your key in .env
```

The key is never written in the code. `.env` is in `.gitignore` and must not be submitted.

## Reproduce the experiment

```bash
source .venv/bin/activate

# Run the whole notebook top to bottom and export HTML
jupyter nbconvert --to notebook --execute --inplace eduassist_llmops.ipynb
jupyter nbconvert --to html eduassist_llmops.ipynb

# Or open it interactively
jupyter lab eduassist_llmops.ipynb
```

This makes 20 API calls (5 for Tasks 1–2, 15 for Task 3), writes the CSV files, creates the MLflow experiment `eduassist_llmops_assignment`, registers prompt `eduassist_qa_prompt` versions 1–3, and points the `production` alias at the winning version.

Re-running is safe: it reuses prompt versions 1–3 instead of registering duplicates, and adds new runs to the same experiment. Numbers will differ slightly between runs because LLM latency and output length vary.

## MLflow UI

```bash
mlflow ui --backend-store-uri sqlite:///mlflow.db --port 5000
```

Open http://localhost:5000:

- **Experiments → eduassist_llmops_assignment**: runs `prompt_v1`, `prompt_v2`, `prompt_v3` and their metrics (`avg_latency_seconds`, `avg_input_tokens`, `avg_output_tokens`, `avg_cost_per_request`, `valid_json`). Select all three and click **Compare**.
- **Prompts → eduassist_qa_prompt**: versions 1–3 with commit messages, the compare/diff view, and the `production` alias.

## Build the submission ZIP

```bash
zip -r eduassist_llmops_submission.zip eduassist_llmops.ipynb eduassist_llmops.html requirements.txt README.md \
  .env.example latency_tokens_cost.csv prompt_evaluation_results.csv prompt_responses_detail.csv \
  screenshots report.pdf
```

Never add `.env` (it holds your API key) to the ZIP.
