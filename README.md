# Contract.AI — AI-Powered Contract Obligation Extraction & Risk-Aware Review

![Status](https://img.shields.io/badge/STATUS-RESEARCH%20PROTOTYPE-blue)
![Python](https://img.shields.io/badge/PYTHON-3.x-blue)
![Frontend](https://img.shields.io/badge/FRONTEND-REACT-61DAFB)
![Backend](https://img.shields.io/badge/BACKEND-FLASK-black)
![Workflow](https://img.shields.io/badge/WORKFLOW-LANGGRAPH-orange)
![Database](https://img.shields.io/badge/DATABASE-POSTGRESQL-336791)

# Contract.AI

> Extracts obligations from PDF and DOCX contracts and flags the risky ones, so reviewers can check each against its source text.

<!-- Record a 10-20 second demo, save it as docs/demo.gif, then remove these comment markers.
![Demo](docs/demo.gif)
-->


## Features

- Upload a PDF or DOCX contract
- Extract obligations, responsible party, deadline and clause reference using an NVIDIA-hosted LLM
- Check each obligation against the contract text and show the supporting evidence
- Flag risk as `HIGH`, `MEDIUM`, `LOW`, `REVIEW` or `NO_DEADLINE` using fixed rules
- Review results in a React web interface

## Tech Stack

- **Frontend:** React, Vite
- **Backend:** Python, Flask
- **Workflow:** LangGraph
- **AI:** NVIDIA Nemotron, Sentence-BERT (`all-MiniLM-L6-v2`)
- **Database:** PostgreSQL with pgvector (Docker)

## How It Works

```mermaid
flowchart LR
    A[PDF / DOCX] --> B[Ingestion] --> C[Extraction] --> D[Validation] --> E[Verification] --> F[Risk analysis]
    F --> G[(PostgreSQL + pgvector)] --> H[Flask API] --> I[React UI]
```

The grounding score is `0.70 × semantic similarity + 0.30 × lexical overlap`.

## Getting Started

### Prerequisites

- Python 3.10 or newer
- Node.js 20.19+ or 22.12+, and npm
- Docker Desktop
- An NVIDIA API key

### Installation (Windows PowerShell)

```powershell
git clone https://github.com/Gitbrewhub/contract-obligation-agent.git
cd contract-obligation-agent

python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt

Copy-Item .env.example .env   # then add your NVIDIA API key

docker compose up -d postgres
# wait a few seconds for the database to start, then create the tables
Get-Content database\schema.sql | docker compose exec -T postgres psql -U contract_user -d contracts_db
```

On macOS or Linux, activate with `source .venv/bin/activate`, use `cp` to copy the file, and load the schema with `docker compose exec -T postgres psql -U contract_user -d contracts_db < database/schema.sql`.

## Environment Variables

Put these in `.env`. Never commit that file.

```env
NVIDIA_API_KEY=your_nvidia_api_key
```

`NVIDIA_MODEL` and `NVIDIA_BASE_URL` are optional overrides. The database connection defaults to the Docker settings in `docker-compose.yml`.

## Usage

1. Start the backend from the project root: `python -m backend.app`
2. In a second terminal, start the frontend: `cd frontend`, `npm install`, `npm run dev`
3. Open http://localhost:5173, upload a contract and review the obligations

## API

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Check that the backend is running |
| POST | `/contracts/upload` | Upload and analyse a contract (form field `file`) |
| GET | `/contracts/<contract_id>/obligations` | Get the extracted obligations |

## Folder Structure

```
contract-obligation-agent/
├── agents/      # extraction, validation, verification, risk
├── backend/     # Flask API
├── database/    # schema and queries
├── frontend/    # React app
├── graph/       # LangGraph workflow
├── ingestion/   # PDF/DOCX parsing and embeddings
├── pipeline/    # contract processing
├── tests/       # pytest tests
└── utils/       # deadline parsing
```

## Design Decisions

- **The LLM output is not trusted as final.** It goes through separate validation and verification steps before it is stored.
- **Every obligation is checked against the source.** Semantic similarity and word overlap are combined, and the supporting text is shown to the reviewer.
- **Risk uses fixed rules, not the LLM.** It looks at verification status, deadline proximity and clause indicators such as indemnification, penalties, termination and liability.
- **A person makes the decision.** Risk levels are prompts for review, not legal conclusions.

## Testing and Results

Components were tested during development, and end-to-end runs were observed:

| Run | Contract ID | Obligations generated | HTTP status |
|---|---:|---:|---:|
| 1 | 65 | 19 | 201 |
| 2 | 68 | 20 | 201 |

These runs show that the pipeline works, not how accurate it is. Run the tests with `pytest`.

## Limitations

- LLM output can be wrong or incomplete and needs human review.
- A high similarity score does not prove that the contract actually requires the obligation.
- The risk rules cover a limited set of clauses and deadline conditions.
- Deadline-based risk depends on the deadline being extracted correctly.
- Precision, recall, F1, verification accuracy, latency and token usage have not been measured.

## Future Work

- Build an annotated dataset to measure accuracy
- Try entailment-based verification
- Expand the risk rules

## Contributing

Pull requests are welcome. For big changes, open an issue first.

## License

No license has been added yet.

## Author

[Gitbrewhub](https://github.com/Gitbrewhub)
