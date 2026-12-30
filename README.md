# Human-in-the-Loop Complaint Desk

A college mini project implementing a **Human-in-the-Loop (HITL) complaint desk** for bank customer complaints using the CFPB dataset. An AI pipeline classifies incoming complaints and drafts responses, while a human reviewer approves, edits, or rejects each draft before final delivery.

## Tech Stack

- **Language:** Python 3.11+
- **Backend API:** FastAPI
- **Database:** PostgreSQL
- **Frontend:** React

## Project Structure

```text
.
├── .github/workflows/ci.yml   # Lint and test CI pipeline
├── configs/                   # Configuration files
├── data/
│   ├── raw/                   # Raw CFPB dataset (git-ignored)
│   ├── interim/               # Intermediate datasets (git-ignored)
│   ├── processed/             # Processed train/val/test splits (git-ignored)
│   └── DATA_CARD.md           # Dataset documentation
├── docs/                      # Project synopsis, logs, model card, ethics
├── experiments/               # Experiment outputs and tracking
├── notebooks/                 # Exploratory notebooks
├── reports/figures/           # Generated plots and figures
├── src/                       # Importable Python package
│   ├── data/                  # Data ingestion and preprocessing
│   ├── features/              # Feature engineering
│   ├── models/                # Classification & response drafting models
│   ├── evaluate/              # Evaluation metrics and validation
│   └── serve/                 # FastAPI serving layer
├── tests/                     # Automated test suite
├── Makefile                   # Common dev tasks
├── pyproject.toml             # Package & tool configuration
├── requirements.txt           # Pinned Python dependencies
├── LICENSE                    # MIT License
└── THIRD_PARTY.md             # Third-party attributions
```

## Getting Started

1. **Create and activate a virtual environment:**
   ```bash
   python -m venv .venv
   # Windows PowerShell:
   .venv\Scripts\Activate.ps1
   # Linux/macOS:
   source .venv/bin/activate
   ```

2. **Install dependencies:**
   ```bash
   make install
   ```

3. **Run linting and tests:**
   ```bash
   make lint
   make test
   ```
