# Halden Credit: Complaint Desk Triage Case Study

## Situation
Halden Credit receives free-text customer complaints that must be routed to one of eight specialist desks (`Credit reporting`, `Debt collection`, `Cards`, `Bank and transfers`, `Mortgage`, `Student loan`, `Vehicle loan`, and `Other lending`). Every misrouted complaint sits in the wrong queue until manually re-routed, burning response-SLA time. Using 20,000 real CFPB complaints (`halden_sample.csv`) and a balanced 40-complaint evaluation set (`eval_40.csv`, 5 per desk, Learner ID `4032`), I evaluated whether a classical model or a prompted LLM is the better router for Halden.

## What I built
1. **Data audit & stratified split (`seed=42`):** Audited class balance, narrative lengths, `XXXX` PII masking (`84.95%`), and repeated 60-character template openings (`5,174` rows, `25.87%`), then created a stratified `16,000 / 4,000` train/test split.
2. **Classical router:** Trained a `TfidfVectorizer` (1–2 n-grams, 20k features) + `LogisticRegression` pipeline on the training split and logged parameters, metrics, and the confusion matrix to MLflow (`C2_classical_tfidf_logreg`).
3. **LLM router:** Built a structured prompt for Groq (`openai/gpt-oss-120b`) with a deterministic output-mapping rule (exact match, unique substring fallback, or `UNPARSEABLE`) and logged all 40 predictions to MLflow (`C3_llm_router_groq`).
4. **Prompt-gate iteration:** Diagnosed a `Vehicle loan` complaint misrouted to `Credit reporting` (`complaint_id = 7667381`) and fixed it by adding desk scope definitions and a primary-product tie-breaking rule (`gate_evidence.md`).

## Results
On `halden_sample.csv`, `Credit reporting` makes up `60.43%` of complaints (`Other lending` is `1.48%`). A trivial router that always predicts `Credit reporting` already achieves **`0.6043` accuracy**, so accuracy on natural traffic hides failures on smaller desks; **macro-F1** is essential to measure per-desk quality fairly.

On the natural `4,000`-row held-out split, the classical router scored **`0.8648` accuracy** and **`0.7231` macro-F1** (with `Other lending` recall at `0.169`). Evaluated on balanced `eval_40.csv` (5 complaints per desk):

| Router | Accuracy | Macro-F1 | Misroutes per 1,000 |
| :--- | :--- | :--- | :--- |
| Classical (TF-IDF + LogReg) | `0.5750` | `0.5108` | `425.0` |
| LLM (`groq: openai/gpt-oss-120b`) | `0.7000` | `0.7008` | `300.0` |

**Business observation:** On balanced `eval-40` traffic, the LLM router cuts misroutes by **125.0 per 1,000 complaints** (`300.0` vs. `425.0`), directly shrinking Halden's manual re-route queue and protecting SLA clocks—especially for smaller lending desks where the unweighted classical model underperforms.

## What I would deploy
For Halden's current baseline, I would deploy the **LLM router** (using the improved desk-definition prompt from the task gate) if daily complaint volume stays within API rate/budget limits, because it delivers `+0.19` higher macro-F1 on rare desks. I would switch to a **class-balanced classical router** (or a hybrid confidence-gated cascade) if classical macro-F1 on `eval-40` reaches `>= 0.70` or if daily volume exceeds free/budgeted LLM capacity.

## Risks
* **Class imbalance & minority-desk harm:** Unweighted classical models under-predict rare desks (`Other lending`, `Vehicle loan`), delaying urgent loan-servicing or SCRA/payoff complaints.
* **Multi-topic ambiguity:** Without explicit primary-product precedence rules, both routers confuse lender-specific disputes that mention credit reports with `Credit reporting`.
* **External API & security exposure:** LLM routing introduces rate-limit bottlenecks, PII/data-governance rules, and prompt-injection risk on untrusted customer text.

## What I would monitor
Weekly in production: (1) manual **re-route rate by desk** (especially small desks), (2) **unparseable / fallback rate** for LLM outputs, (3) **input length and desk-mix shift** against the training baseline, and (4) **API latency, 429 rate-limit errors, and daily call volume**.
