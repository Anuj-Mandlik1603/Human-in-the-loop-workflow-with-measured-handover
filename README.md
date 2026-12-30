# Human-in-the-loop-workflow-with-measured-handover

# Human-in-the-Loop Complaint Desk

AI classifies financial complaints and drafts replies. A human approves, edits or rejects them. We measure the performance of the **whole system**, not only the model.

> **Status:** Planning and setup. The features, commands and structure below describe the planned system. No results have been measured yet.

Third Year B.Tech (AI & DS) Mini Project, Sanjivani University, Academic Year 2026–27.
Handbook problem **MP-20.3: Human-in-the-Loop Workflow with a Measured Handover** (L2–L3).

## Contents

- [Problem](#problem)
- [Objectives](#objectives)
- [Research questions](#research-questions)
- [How it works](#how-it-works)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Human study](#human-study)
- [Evaluation](#evaluation)
- [Results](#results)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [API design](#api-design)
- [Database design](#database-design)
- [Roadmap](#roadmap)
- [Limitations](#limitations)
- [Ethics and privacy](#ethics-and-privacy)
- [Team](#team)
- [License](#license)

## Problem

Reading, sorting and answering complaints by hand is slow. Full automation is risky, because a wrong reply can mislead a customer. A common middle path is to let AI draft and a human review.

That only helps if it actually saves time and reviewers still catch mistakes. People may approve a wrong output because the system looks confident. This is called **automation bias**, and this project measures it.

## Objectives

1. Classify each complaint and assign a priority.
2. Draft a reply grounded in written policy documents.
3. Route items to auto-approval or human review using calibrated confidence and rule checks.
4. Give reviewers a web interface with a full audit trail.
5. Measure time saved, final accuracy, automation rate and over-trust.

## Research questions

- **RQ1:** Is human + AI faster and more accurate than either alone?
- **RQ2:** What share of complaints can be automated while keeping at least 95% classification accuracy?
- **RQ3:** Does showing a confidence score make reviewers approve more wrong drafts?

## How it works

```mermaid
flowchart LR
    A[Complaint] --> B[Classify and prioritise]
    B --> C[Draft reply]
    C --> D{Confidence high and<br/>rule checks pass?}
    D -- Yes --> E[Auto-approve]
    D -- No --> F[Human review]
    F --> G[Approve / Edit / Reject]
    E --> H[(Audit log)]
    G --> H
    H --> I[Dashboard]
```

## Features

| Feature | Description |
|---|---|
| Complaint intake | Load complaints from the dataset or enter one manually |
| Classification | Predicts the product category with a calibrated probability |
| Priority | Rule-based priority from category and urgency keywords |
| Reply drafting | LLM draft using project-written policy documents |
| Rule checks | Blocks drafts with unsupported refunds, deadlines or promises |
| Review queue | Approve, edit or reject, with a reason |
| Audit trail | Records predictions, drafts, edits, decisions and timings |
| Dashboard | Accuracy, review time, automation rate and reviewer errors |

## Tech stack

| Layer | Tools |
|---|---|
| Language | Python 3.11, JavaScript |
| Data | pandas |
| Models | scikit-learn, Hugging Face Transformers (DistilBERT) |
| Drafting | Open-weights LLM served locally with Ollama |
| Backend | FastAPI |
| Database | PostgreSQL |
| Frontend | React |
| Testing and CI | pytest, GitHub Actions |

## Dataset

**[CFPB Consumer Complaint Database](https://www.consumerfinance.gov/data-research/consumer-complaints/)**, published by the US Consumer Financial Protection Bureau.

- Only records that include a complaint narrative are used.
- **Input:** complaint narrative. **Label:** product category.
- We start with 5 categories, chosen after exploring class counts and merging renamed labels.
- Exact and near-duplicate narratives are removed before splitting.
- Train, validation and test sets are split by date, so the model is tested on newer complaints.
- Fields only known after a complaint is handled are not used as inputs.

Raw data is not committed to this repository. Source, access date, usage terms, split sizes and known biases are recorded in `data/DATA_CARD.md`.

## Methodology

### 1. Classification

| Model | Role |
|---|---|
| Majority class | Sanity check |
| TF-IDF + Logistic Regression | Main baseline |
| Fine-tuned DistilBERT | Comparison model |

### 2. Confidence calibration

Probabilities are calibrated on the validation set using temperature scaling or Platt scaling, and checked with Expected Calibration Error and reliability diagrams.

### 3. Reply drafting

The LLM receives the complaint and the relevant policy text. It is instructed to use only that policy and to hand over to a human when the policy does not cover the case. The policy documents are written by the team for this project and do not represent any real company.

### 4. Routing

A complaint is auto-approved only when both conditions hold:

- calibrated classifier confidence is above the threshold, and
- the draft passes every rule check.

The threshold is chosen on the validation set and reported on the test set. Classifier confidence says nothing about draft quality, so draft errors are measured separately.

## Human study

Classmates act as reviewers under timed conditions.

| Condition | What the reviewer sees |
|---|---|
| Manual | Complaint only; writes the category and reply |
| AI-assisted, confidence hidden | Complaint, prediction and draft |
| AI-assisted, confidence shown | Complaint, prediction, draft and confidence score |

- A small number of **deliberately wrong drafts with high displayed confidence** are mixed in.
- Task order and items are rotated to reduce learning effects.
- Participants give consent, take part voluntarily and are debriefed about the planted errors.
- Study results are kept separate from live system data.

## Evaluation

| Area | Metrics |
|---|---|
| Classification | Macro-F1, per-class precision and recall |
| Calibration | Expected Calibration Error |
| Drafts | Rubric score for correctness, completeness and tone |
| Workflow | Time per item, items per hour, final accuracy |
| Automation | Automation rate at 95% classification accuracy |
| Over-trust | Share of planted wrong drafts approved |
| Cost and latency | Response time and compute cost per complaint |

Results are reported with their variation (across seeds or reviewers) and examples of failures.

## Results

To be filled in after experiments.

| Metric | Baseline | Final system |
|---|---|---|
| Macro-F1 | TBD | TBD |
| Calibration error | TBD | TBD |
| Time per complaint | TBD (manual) | TBD (AI-assisted) |
| Final accuracy | TBD (manual) | TBD (AI-assisted) |
| Automation rate at 95% accuracy | TBD | TBD |
| Wrong drafts approved (confidence hidden) | — | TBD |
| Wrong drafts approved (confidence shown) | — | TBD |

## Project structure

```text
.
├── README.md
├── LICENSE
├── THIRD_PARTY.md
├── requirements.txt
├── Makefile
├── .github/workflows/ci.yml
├── configs/              # YAML settings
├── data/                 # raw/ interim/ processed/ (git-ignored)
│   └── DATA_CARD.md
├── src/
│   ├── data/
│   ├── features/
│   ├── models/
│   ├── evaluate/
│   └── serve/            # FastAPI app
├── frontend/             # React review app
├── notebooks/            # exploration only
├── tests/
├── experiments/          # config, metrics.json, notes.md per run
├── reports/              # figures, final report, poster
└── docs/                 # synopsis, weekly log, model card, ethics
```

## Getting started

> These are the planned commands. They will work once the corresponding code is added.

**Requirements:** Python 3.11, Node.js, PostgreSQL, Ollama, Git.

```bash
git clone <repository-url>
cd <repository-folder>

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

make setup     # install dependencies
make data      # download and prepare data
make train     # train models
make eval      # evaluate
```

Run the app:

```bash
uvicorn src.serve.main:app --reload
cd frontend && npm install && npm run dev
```

Secrets such as the database URL go in a `.env` file, which is never committed.

## API design

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/complaints` | Submit a complaint; returns category, confidence, draft and route |
| GET | `/queue` | List items waiting for review |
| GET | `/complaints/{id}` | View one item and its history |
| POST | `/complaints/{id}/review` | Approve, edit or reject |
| GET | `/metrics` | Dashboard figures |

## Database design

| Table | Key fields |
|---|---|
| `complaints` | id, text, source, created_at |
| `predictions` | id, complaint_id, category, confidence, model_version |
| `drafts` | id, complaint_id, text, checks_passed, route |
| `reviews` | id, draft_id, reviewer_code, action, final_text, seconds_taken |

## Limitations

- The data comes from US consumers, so results may not apply to Indian banks.
- Published complaints are not a representative sample of all customer problems.
- Student reviewers are not trained complaint handlers.
- A small study cannot support broad conclusions about human behaviour.
- This is a research prototype and must not be used to answer real customers.

## Ethics and privacy

- No attempt is made to identify anyone in the data.
- Reviewers are stored as anonymous codes.
- Every automated decision is logged and can be traced.
- Humans remain responsible for reviewed replies.

## License

MIT. See [LICENSE](LICENSE). The dataset and third-party models keep their own terms, listed in `THIRD_PARTY.md`.
