# NYC Taxi Loader

A small project for loading NYC yellow taxi trip data into PostgreSQL.

## Project layout

```text
.
|-- .env.example
|-- .gitignore
|-- docker-compose.yml
|-- ingest_data.py
|-- pyproject.toml
|-- README.md
`-- uv.lock
```

## What this project does

- Starts PostgreSQL and pgAdmin with Docker Compose
- Downloads NYC yellow taxi trip data from the DataTalksClub dataset mirror
- Loads the CSV into PostgreSQL in chunks with `pandas.to_sql`
- Keeps the ingestion logic in a single, simple script: `ingest_data.py`

## How this project is structured

- [ingest_data.py](ingest_data.py) contains the original hardcoded ingestion script
- [docker-compose.yml](docker-compose.yml) provides PostgreSQL and pgAdmin
- [.env.example](.env.example) stores the default credentials for the Compose services
- [pyproject.toml](pyproject.toml) defines the Python dependencies

The current script is intentionally simple and uses hardcoded values inside `run()`.

## Recommended workflow

### 1. Create your environment file

```powershell
Copy-Item .env.example .env
```

### 2. Start PostgreSQL and pgAdmin

```powershell
docker compose up -d postgres pgadmin
```

### 3. Open pgAdmin

- URL: `http://localhost:8080`
- Email: value of `PGADMIN_DEFAULT_EMAIL` in `.env`
- Password: value of `PGADMIN_DEFAULT_PASSWORD` in `.env`

### 4. Add the PostgreSQL server inside pgAdmin

- Host: `localhost`
- Port: `5432`
- Maintenance database: value of `POSTGRES_DB`
- Username: value of `POSTGRES_USER`
- Password: value of `POSTGRES_PASSWORD`

### 5. Run the ingestion script locally

Install dependencies:

```powershell
uv sync
```

Run the loader:

```powershell
uv run python ingest_data.py
```

## Important behavior in `ingest_data.py`

- The database connection is hardcoded to `postgresql://root:root@localhost:5432/ny_taxi`
- The dataset is hardcoded to January 2021 yellow taxi data
- The target table is hardcoded as `yellow_taxi_data`
- If you want to change database details, month, year, or table name, edit [ingest_data.py](ingest_data.py)

## Useful commands

Show resolved Compose services:

```powershell
docker compose config --services
```

Stop the stack:

```powershell
docker compose down
```

Remove the stack and persisted data:

```powershell
docker compose down -v
```

Check the loaded table from PostgreSQL:

```sql
SELECT COUNT(*) FROM yellow_taxi_data;
SELECT * FROM yellow_taxi_data LIMIT 10;
```

## Notes

- The script replaces the table on the first chunk and appends the remaining chunks.
- The script writes the pandas index to the database because it does not use `index=False`.
- The project is now organized around running PostgreSQL with Compose and running the ingestion script locally.
