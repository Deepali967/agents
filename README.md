# Agents — Personal Projects

Overview
--------

This repository contains personal experiments and notebooks for agent-style RAG (Retrieval-Augmented Generation) workflows and related prototypes.

What's here
-----------

- agents.ipynb — interactive notebook for agent experiments
- requirements.txt — Python dependencies
- RAG/ — RAG prototype and support files
  - RAG/indexing_api.ipynb — indexing API notebook
  - RAG/RAG_system.ipynb — RAG system notebook
  - RAG/docker-compose.yaml — local Docker Compose for Postgres/pgvector
  - RAG/sample.txt — sample QA-style text used for testing and indexing
  - RAG/postgres/ — Postgres container/init files (DB data and init scripts)

Quick start
-----------

1. Create and activate a Python virtual environment (recommended):

```bash
python -m venv .venv
source .venv/bin/activate
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Open the notebooks with Jupyter Lab / Notebook and run the cells:

```bash
pip install jupyterlab
jupyter lab
```

RAG / Postgres (docker)
------------------------

The `RAG/docker-compose.yaml` file starts a Postgres instance with pgvector (mapped to host port 5433).

To launch the DB locally:

```bash
cd RAG
docker-compose up -d
```

Defaults in `RAG/docker-compose.yaml`:

- POSTGRES_USER: `postgres`
- POSTGRES_PASSWORD: `postgres`
- POSTGRES_DB: `mydatabase`
- Host port `5433` -> container `5432`

Usage notes
-----------

- The notebooks are the primary entry points — run `agents.ipynb` and the RAG notebooks to see examples and experiments.
- `RAG/sample.txt` contains example QA pairs suitable for simple ingestion / indexing tests.
- Check `requirements.txt` and install any missing packages before running notebooks.

Repository structure (short)
---------------------------

- [agents.ipynb](agents.ipynb)
- [requirements.txt](requirements.txt)
- [RAG/indexing_api.ipynb](RAG/indexing_api.ipynb)
- [RAG/RAG_system.ipynb](RAG/RAG_system.ipynb)
- [RAG/docker-compose.yaml](RAG/docker-compose.yaml)
- [RAG/sample.txt](RAG/sample.txt)

Contributing
------------

This is a personal project. Feel free to file issues or open PRs if you'd like to collaborate.

License
-------

No license specified. Add one if you want to make this project public and specify terms.
