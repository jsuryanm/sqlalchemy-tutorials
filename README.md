# PostgreSQL, SQLAlchemy, Alembic & Async Python — Tutorials

Three hands-on Jupyter notebooks, from the basics you must know up to advanced topics. Each one explains a concept in plain language, shows a small runnable example, and ends with exercises.

| # | Notebook | What you learn |
|---|---|---|
| 01 | [01_postgres_basics_to_advanced.ipynb](01_postgres_basics_to_advanced.ipynb) | SQL and PostgreSQL: data types, constraints, CRUD, joins, CTEs, window functions, UPSERT, transactions, MVCC, isolation levels, locking, `SKIP LOCKED` queues, indexes and `EXPLAIN ANALYZE`, JSONB, views, triggers, full-text search, partitioning, roles, row-level security, operations |
| 02 | [02_sqlalchemy_and_alembic.ipynb](02_sqlalchemy_and_alembic.ipynb) | SQLAlchemy 2.x Core and ORM, sessions, relationships, the N+1 problem and loading strategies, advanced queries, Postgres-specific types, production patterns, async SQLAlchemy, and Alembic migrations (autogenerate, data migrations, upgrade/downgrade, best practices) |
| 03 | [03_async_and_parallel_python.ipynb](03_async_and_parallel_python.ipynb) | Concurrency vs parallelism, the GIL, threads, processes, asyncio (tasks, `TaskGroup`, timeouts, semaphores, queues, locks), mixing blocking and async code, async Postgres with asyncpg and SQLAlchemy, advanced patterns and pitfalls |

Work through them in order: 02 assumes the SQL from 01, and 03 uses the async database tools from 02.

---

## 1. Requirements

| Requirement | Version | Why |
|---|---|---|
| **Python** | **3.11 or newer** (tested on 3.13) | Notebook 03 uses `asyncio.TaskGroup`, `asyncio.timeout` and `except*`, which need 3.11+ |
| **PostgreSQL** | **13 or newer** (tested on 16; 17 recommended) | The notebooks use `DROP DATABASE ... WITH (FORCE)`, which needs 13+ |
| **A Postgres superuser login** | default `postgres` / `postgres` | The notebooks create and drop their own databases and a demo role |
| **Jupyter** | JupyterLab, classic Notebook, or VS Code with the Jupyter extension | To run the notebooks |

Python packages (in [requirements.txt](requirements.txt)):

| Package | Used for |
|---|---|
| `sqlalchemy[asyncio]` ≥ 2.0 | ORM and Core (the `asyncio` extra installs `greenlet`, which async SQLAlchemy needs) |
| `alembic` | Schema migrations |
| `psycopg[binary]` ≥ 3.1 | Sync PostgreSQL driver (psycopg 3) |
| `asyncpg` | Async PostgreSQL driver |
| `jupyter`, `ipykernel` | Running the notebooks |

---

## 2. Setup

### Step 1: Create a virtual environment and install packages

With the standard library `venv`:

```bash
cd sqlalchemy-tutorials
python3 -m venv .venv
source .venv/bin/activate          # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Or with [uv](https://docs.astral.sh/uv/):

```bash
uv venv .venv
uv pip install --python .venv/bin/python -r requirements.txt
source .venv/bin/activate
```

### Step 2: Start PostgreSQL

Pick **one** of these options.

**Option A: Docker (easiest)**

```bash
docker run -d --name pg \
  -p 5432:5432 \
  -e POSTGRES_PASSWORD=postgres \
  postgres:17
```

Later you can stop and start it with `docker stop pg` and `docker start pg`.

> **WSL 2 users:** if `docker` says *"could not be found in this WSL 2 distro"*, open Docker Desktop → **Settings → Resources → WSL Integration**, turn on integration for your distro, and click **Apply & Restart**. Then open a new terminal.

**Option B: Native install on Ubuntu / Debian / WSL**

```bash
sudo apt update && sudo apt install -y postgresql
sudo service postgresql start
sudo -u postgres psql -c "ALTER USER postgres PASSWORD 'postgres';"
```

**Option C: macOS (Homebrew)**

```bash
brew install postgresql@17
brew services start postgresql@17
createuser -s postgres
psql -d postgres -c "ALTER USER postgres PASSWORD 'postgres';"
```

**Check that the server is reachable:**

```bash
python -c "import psycopg; print(psycopg.connect('postgresql://postgres:postgres@localhost:5432/postgres').execute('select version()').fetchone()[0])"
```

### Step 3: Configure the connection (only if your login is different)

All three notebooks read one environment variable, `PG_ADMIN_URL`. If it is not set, they use:

```
postgresql://postgres:postgres@localhost:5432/postgres
```

If your user, password, host or port is different, set the variable **before** you start Jupyter:

```bash
export PG_ADMIN_URL="postgresql://myuser:mypassword@localhost:5432/postgres"   # Linux / macOS / WSL
```

```powershell
$env:PG_ADMIN_URL = "postgresql://myuser:mypassword@localhost:5432/postgres"   # Windows PowerShell
```

Rules for this URL:
- Use the plain `postgresql://` scheme. The notebooks add `+psycopg` or `+asyncpg` themselves where SQLAlchemy needs it.
- Point it at the `postgres` maintenance database. The notebooks create their own databases from there.
- The user must be allowed to create databases and roles. A superuser is simplest for a local tutorial setup.

> **Security note:** `postgres` / `postgres` is fine for a local, throwaway database only. Never use these credentials, or a superuser account, for an application or any server reachable from a network.

### Step 4: Open the notebooks

**JupyterLab:**

```bash
source .venv/bin/activate
jupyter lab
```

**VS Code:** open the folder, open a notebook, click **Select Kernel** (top right), and choose the `.venv` Python interpreter.

Then run the cells top to bottom (**Run → Run All Cells**, or press `Shift+Enter` cell by cell).

---

## 3. What the notebooks create

Each notebook drops and recreates its own resources when it starts, so you can re-run it any time with **Restart Kernel and Run All**.

| Notebook | Creates in PostgreSQL | Creates on disk (next to the notebooks) |
|---|---|---|
| 01 | database `pg_tutorial`, role `tenant_reader` (no login; used for the row-level security demo) | — |
| 02 | databases `sa_tutorial` and `alembic_tutorial` | folder `alembic_demo/` (a complete Alembic project: `alembic.ini`, `models.py`, `migrations/`) |
| 03 | nothing (it only runs read queries against the `postgres` database) | `workers.py` (worker functions for the process pool) |

To remove everything afterwards:

```bash
psql postgresql://postgres:postgres@localhost:5432/postgres <<'SQL'
DROP DATABASE IF EXISTS pg_tutorial WITH (FORCE);
DROP DATABASE IF EXISTS sa_tutorial WITH (FORCE);
DROP DATABASE IF EXISTS alembic_tutorial WITH (FORCE);
DROP ROLE IF EXISTS tenant_reader;
SQL
rm -rf alembic_demo workers.py __pycache__
```

If you don't have `psql` installed, paste the four SQL lines into any SQL client (pgAdmin, DBeaver, the VS Code PostgreSQL extension) instead.

---

## 4. Tips for working through the notebooks

- **Run cells in order.** Later cells depend on tables, models and variables created earlier. If something looks wrong, use **Restart Kernel and Run All**.
- **Top-level `await` is used in notebooks 02 and 03.** Jupyter already runs an event loop, so cells can `await` directly. In a normal `.py` script, wrap the code in `async def main()` and call `asyncio.run(main())` instead.
- **Process pools in notebook 03** import their worker functions from `workers.py`. Functions defined inside a notebook cell cannot always be sent to other processes; the notebook explains why.
- **Timings differ between machines.** The speed-up comparisons (threads vs processes, sequential vs concurrent queries) depend on your CPU core count and disk.
- **Exercises** are at the end of each notebook, with a starter cell for the first one.

---

## 5. Troubleshooting

| Problem | Fix |
|---|---|
| `connection refused` / `could not connect to server` | Postgres isn't running, or it's on a different port. Start it (Step 2) and check `PG_ADMIN_URL`. |
| `password authentication failed for user "postgres"` | Set the password (Step 2, Option B or C) or set `PG_ADMIN_URL` to your real credentials. |
| `permission denied to create database` | Your user isn't a superuser and lacks `CREATEDB`. Use the `postgres` superuser, or run `ALTER ROLE youruser CREATEDB CREATEROLE;` as a superuser. |
| `syntax error at or near "WITH"` on `DROP DATABASE` | Your PostgreSQL is older than 13. Upgrade, or use the Docker image `postgres:17`. |
| `ModuleNotFoundError: No module named 'sqlalchemy'` (or `psycopg`, `asyncpg`) | The notebook kernel isn't your `.venv`. Select the `.venv` kernel (Step 4), or run `pip install -r requirements.txt` inside it. |
| `ValueError: the greenlet library is required` | Install the async extra: `pip install "sqlalchemy[asyncio]"`. |
| `SyntaxError` near `except*` or `AttributeError: module 'asyncio' has no attribute 'TaskGroup'` | Your Python is older than 3.11. Create the virtual environment with Python 3.11 or newer. |
| `RuntimeError: asyncio.run() cannot be called from a running event loop` | Inside Jupyter, use `await main()` instead of `asyncio.run(main())`. |
| Alembic cells fail with `KeyError: 'DATABASE_URL'` | Run the Alembic cells from the top of Part 10 in order. The `alembic()` helper sets `DATABASE_URL` for each command. |
| `database "..." is being accessed by other users` | Another notebook or client is connected to that database. Close it, or restart the kernel. (`WITH (FORCE)` normally handles this on PostgreSQL 13+.) |

---

## 6. Project layout

```
sqlalchemy-tutorials/
├── README.md
├── requirements.txt
├── 01_postgres_basics_to_advanced.ipynb
├── 02_sqlalchemy_and_alembic.ipynb
├── 03_async_and_parallel_python.ipynb
├── alembic_demo/      # created by notebook 02
└── workers.py         # created by notebook 03
```
# sqlalchemy-tutorials
