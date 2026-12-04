# ENSIA News API (Flask)

A small Flask backend that serves sample news data and category metadata for an ENSIA student mobile application.

## Features

- `GET /` — returns a simple welcome message.
- `GET /news.all.get` — reads and returns articles from `news_data.json`.
- `GET /news.categories.get` — returns a static list of news categories with a generated timestamp.

## Requirements

- Python 3
- Flask

## Setup

```bash
python -m venv .venv
```

Activate the environment:

- Windows PowerShell: `.venv\\Scripts\\Activate.ps1`
- macOS/Linux: `source .venv/bin/activate`

Install dependencies:

```bash
pip install -r requirements.txt
```

## Run

From the repository root:

```bash
python backend.py
```

The development server listens on port `8080`. Open `http://127.0.0.1:8080/`.

## Project structure

```text
.
├── backend.py
├── news_data.json
├── requirements.txt
└── README.md
```

## Notes

- This is a minimal development backend, not a production deployment.
- The article endpoint expects `news_data.json` to be present in the working directory.
- Configure production hosting, validation, error handling, and CORS deliberately before exposing the API publicly.
