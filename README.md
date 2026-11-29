# Scientific Collaboration Network Analyzer

A full-stack project for working with researcher and institution records and exploring academic relationships. Built by Krishna Marathe with FastAPI, React, SQLAlchemy, PostgreSQL, and Alembic.

## What is implemented

- Registration and login screens with token-based API authentication
- Researcher, institution, and department management routes
- SQLAlchemy data models and Alembic migrations for academic records
- A React network graph component

The repository also contains routes and services for publications, collaborations, citations, conferences, and analytics. Those modules are still being integrated into the main FastAPI application. This is a development project, not a deployed service.

## Run locally

1. Start PostgreSQL. The included `docker-compose.yml` provides a local development database.
2. Create a `.env` file at the repository root with `DATABASE_URL`, `SECRET_KEY`, `ALGORITHM`, and `ACCESS_TOKEN_EXPIRE_MINUTES`. Use a unique secret. Do not commit the file.
3. Install the Python dependencies from `requirements.txt`.
4. Apply the Alembic migrations, then start the API with `uvicorn app.main:app --reload`.
5. In `frontend/`, install the Node dependencies and run `npm start`.

The API documentation is available at `http://localhost:8000/docs` when the backend is running.

## Verification status

The Python files compile, but the repository does not yet have a meaningful automated backend test suite or a measured performance benchmark. No accuracy, throughput, or latency claims are made here.

## Security note

The credentials in `docker-compose.yml` are for an isolated local development database only. Change them before exposing the database to a network.
