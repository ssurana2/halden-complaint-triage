# Halden Credit: Complaint Desk Triage

Automated triage of free-text customer complaints (from the US CFPB Consumer Complaint Database) across eight operational desks, comparing a classical **TF-IDF + Logistic Regression** router against an **LLM router** with MLflow experiment tracking.

**Learner ID:** `4032`

## Project Structure

```text
halden-complaint-triage/
├── halden_triage.ipynb          # Main notebook (Config, C1 Audit, C2 Classical, C3 LLM, C4 Comparison)
├── eval_40.csv                  # Personal 40-complaint eval set (5 per desk, seed 28000702)
├── gate_evidence.md             # C5 LLM task gate: original/corrected prompt, critique, response
├── memo.md                      # C6 one-page interview case study memo
├── artifacts/                   # Confusion matrix, C3 prompt, and per-complaint LLM outputs
├── mlflow.db                    # MLflow SQLite tracking store
├── mlruns/                      # MLflow logged run artifacts
├── .env.example                 # Template for API keys (copy to .env; never commit .env)
└── .gitignore
```

## Setup

1. Create and activate the virtual environment, then install dependencies:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install pandas scikit-learn mlflow jupyter nbformat ipykernel matplotlib seaborn requests python-dotenv
   ```

2. Configure API keys (secrets live only in `.env`, never in code or commits):
   ```bash
   cp .env.example .env
   # Add your GROQ_API_KEY (and/or GEMINI_API_KEY, OPENROUTER_API_KEY) to .env
   ```

3. Generate your personal `eval_40.csv` (already generated for Learner ID `4032`):
   ```bash
   python3 -I ../halden_data_pack/make_eval40.py ../halden_data_pack/eval_pool.csv 4032 eval_40.csv
   ```

## Running the Project

* **Run the notebook:**
  ```bash
  source .venv/bin/activate
  jupyter notebook halden_triage.ipynb
  ```
  Select the `Python (halden-triage)` kernel and run all cells. Provider and model settings are centralized in the top config cell (`PROVIDER = "groq"`, `MODEL_NAME = "openai/gpt-oss-120b"`).

* **Inspect MLflow runs:**
  ```bash
  source .venv/bin/activate
  mlflow ui --backend-store-uri sqlite:///mlflow.db
  ```
  Open `http://127.0.0.1:5000` to view the `halden-complaint-triage` experiment (`C2_classical_tfidf_logreg` and `C3_llm_router_groq`).

