# Weather App API

A FastAPI service backed by PostgreSQL. The current implementation provides a home page and a database-aware health check; weather-specific API routes are not implemented yet.

## Requirements

- Python 3
- PostgreSQL

## Configure and run locally

From this directory, create and activate a virtual environment and install dependencies:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Create a local `.env` file with connection settings for a PostgreSQL database and schema the configured user can access:

```dotenv
DB_HOST=localhost
DB_PORT=5432
DB_NAME=dev
DB_USER=your_database_user
DB_PASSWORD=your_local_database_password
DB_SCHEMA=weatherapp
```

The pool also accepts `DB_MIN_POOL_SIZE`, `DB_MAX_POOL_SIZE`, and `DB_COMMAND_TIMEOUT`. Keep real credentials in your local environment, not in this README or source control.

Start the service:

```sh
uvicorn app.main:app --reload --host 127.0.0.1 --port 8080
```

## Endpoints

- `/` — HTML home page
- `/health` — application and PostgreSQL connectivity status
- `/docs` — Swagger UI
- `/redoc` — ReDoc

The app opens its PostgreSQL connection pool during startup, so the database must be available before the server starts.
