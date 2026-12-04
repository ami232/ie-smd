# Lab: the ledger in containers

> ℹ️ **What you need first**
>
> Your repository `smd-app` with the web page of `ledger` (see [Lab: a web page for the ledger](../10-frontend/lab.md)) merged into `main`: the API with CORS for the page, the tests and the CI workflow, and the folder `frontend/` with `config.js`. Docker working on your computer: `docker run --rm hello-world` prints `Hello from Docker!` (see [Docker](../02-linux-shell/setup.md#docker)). The concepts of [Containers and configuration](notes.md): images and containers, the Dockerfile and its layers, ports and volumes, Docker Compose, environment variables and `.env`.

In this lab `ledger` runs in **containers**: the API in an image of its own, PostgreSQL instead of the SQLite file, and nginx serving the page, all started with one command, `docker compose up`. First the code reads its settings, the database URL and the allowed origins, from **environment variables**, so that the same code runs on your laptop and in the containers. The files are on this page, except for three places marked `TODO`: the allowed origins in the settings, the layer of the dependencies in the Dockerfile, and the settings of the API in `compose.yaml`.

At the end, you mark the commit you want graded with the tag `cp4`, and submit the link to that commit on Blackboard, in the assignment **Checkpoint 4**, which covers this lab and the web page.

You need **two terminals** in this lab: one runs Docker Compose, which occupies it until you stop it, and the other is for `curl`, Git and the tests.

## 1. Start a branch

In your repository, `~/smd/smd-app`, bring `main` up to date with GitHub, check that the working tree is clean, and create a branch called `feature/docker` for this lab.

<details>
<summary>ℹ️ <b>My ledger has no web page yet</b></summary>

Copy the files of the tag **`ledger-frontend`** of [github.com/ami232/ie-smd-ledger](https://github.com/ami232/ie-smd-ledger) into your repository (switch to the tag, **Code → Download ZIP**): `pyproject.toml`, `uv.lock`, and the folders `src/`, `tests/`, `.github/` and `frontend/`. Commit them on `main` with a message that says where they come from, push, and then start this step. Checkpoint 4 also checks your own web page, so finish it too if you can.

</details>

Stop any `fastapi dev` or `http.server` still running from another lab: the containers need the ports 8000 and 8080 free. Then check that Docker works.

<details>
<summary>💡 <b>Hint</b></summary>

`docker run` with the options `--rm` and the image `hello-world`. If it says `Cannot connect to the Docker daemon`, start Docker Desktop (macOS) or the service `docker` (Linux).

</details>

## 2. Settings from environment variables

The code has two values that change between your laptop and the containers: the database URL, in `db.py`, and the allowed origins, in `api.py`. They move to a new module that reads them from environment variables. Create `src/ledger/settings.py`:

```python
"""The settings of ledger, read from environment variables.

Each setting has a default for development on your laptop, so that `uv run ledger`
and `uv run fastapi dev` work without setting anything. Docker Compose and the
cloud give the environment variables other values. Secrets, such as the
password of the database, are never written here: they only come from the
environment.
"""

import os

# Where the data is: a SQLite file by default, PostgreSQL in Docker Compose.
DATABASE_URL = os.environ.get("DATABASE_URL", "sqlite:///ledger.db")

# TODO 1: the origins of the web pages that may call the API from a browser, as a
#         list, read from the environment variable CORS_ORIGINS, where they are
#         separated by commas. By default, the two origins of the page in
#         development, http://localhost:5500 and http://127.0.0.1:5500.
CORS_ORIGINS = []
```

In `src/ledger/db.py`, delete the line `DATABASE_URL = "sqlite:///ledger.db"`, and import the settings instead, after the imports from `sqlalchemy`:

```python
from ledger import settings
```

Then create the engine with the setting, and run the `PRAGMA` only on SQLite: PostgreSQL always checks foreign keys, and doesn't know `PRAGMA`. Replace the line `engine = ...` and the function `enable_foreign_keys` with:

```python
engine = create_engine(settings.DATABASE_URL)


@event.listens_for(engine, "connect")
def enable_foreign_keys(dbapi_connection, connection_record):
    """SQLite checks foreign keys only when asked to, once per connection.
    PostgreSQL always checks them, and doesn't know PRAGMA."""
    if engine.dialect.name == "sqlite":
        dbapi_connection.execute("PRAGMA foreign_keys = ON")
```

In `src/ledger/api.py`, add `settings` to the line `from ledger import ...`, delete the list `CORS_ORIGINS = [...]` and its comment, and give the middleware the setting:

```python
# The origins of the web pages that may call this API from a browser, from settings.py.
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.CORS_ORIGINS,
    allow_methods=["GET", "POST", "DELETE"],
    allow_headers=["Content-Type"],
)
```

Run the tests.

<details>
<summary>✅ <b>What you should see</b></summary>

`2 failed, 18 passed`: `test_cors_allows_the_frontend` and `test_cors_preflight_of_a_post`. The list of origins is empty, so the API allows no page at all: the tests of CORS found it.

</details>

**TODO 1, in `src/ledger/settings.py`:** read `CORS_ORIGINS` from the environment, as the comment describes.

<details>
<summary>💡 <b>Hints</b></summary>

- Follow `DATABASE_URL`: `os.environ.get` with the name of the variable and a default.
- An environment variable is a single text. Write the default in the same form, the two origins separated by a comma, and turn the text into a list with a method of `str`.
- `"a,b".split(",")` is `["a", "b"]`.

</details>

Run the tests again, and then once more with the variable set to another origin, only for that command.

<details>
<summary>💡 <b>Hint</b></summary>

`NAME=value command` sets an environment variable for one command: `CORS_ORIGINS=https://example.com uv run pytest`.

</details>

<details>
<summary>✅ <b>What you should see</b></summary>

Without the variable, all the tests pass. With it, the three CORS tests fail: the API now allows only `https://example.com`, so it refuses the page on port 5500 and allows the origin that `test_cors_ignores_other_origins` expects to be refused. The value really comes from the environment. Nothing else in the code changed, and `uv run fastapi dev` still uses `ledger.db`, as before.

</details>

## 3. The PostgreSQL driver

Add the package `psycopg[binary]` to the dependencies of your project: SQLAlchemy needs it to talk to PostgreSQL.

<details>
<summary>💡 <b>Hint</b></summary>

`uv add` with the package name between quotes, as for `fastapi[standard]`.

</details>

<details>
<summary>✅ <b>What you should see</b></summary>

`psycopg[binary]` in the `dependencies` of `pyproject.toml`, and `psycopg` and `psycopg-binary` among the installed packages.

</details>

## 4. The image of the API

At the root of the repository, create a file called `Dockerfile` (no extension), with this content:

```dockerfile
# The image of the API: Python 3.14 and uv, the locked dependencies, the code of ledger.
FROM ghcr.io/astral-sh/uv:0.12.9-python3.14-trixie-slim

WORKDIR /app

# Copy the packages from uv's cache instead of linking them, compile the code once,
# and print the logs as soon as they are written.
ENV UV_LINK_MODE=copy \
    UV_COMPILE_BYTECODE=1 \
    PYTHONUNBUFFERED=1

# TODO 2: the dependencies first, in a layer of their own, which is rebuilt only
#         when they change: copy pyproject.toml and uv.lock, and install the
#         locked dependencies, without the development ones and without the project.

# Then the code, which changes more often.
COPY README.md ./
COPY src/ src/
RUN uv sync --frozen --no-dev

# The programs of the virtual environment (fastapi, ledger) without `uv run`.
ENV PATH="/app/.venv/bin:$PATH"

# Run as a user without privileges, not as root.
RUN useradd --system --no-create-home ledger
USER ledger

EXPOSE 8000
CMD ["fastapi", "run", "src/ledger/api.py", "--port", "8000"]
```

And next to it, a file `.dockerignore`, with what must never be sent to Docker:

```text
# Not sent to Docker when it builds the image.
.git/
.github/
.venv/
__pycache__/
.pytest_cache/
.ruff_cache/
*.db
.env
tests/
frontend/
```

If your `README.md` is not at the root of the repository, or `pyproject.toml` has no line `readme`, delete the line `COPY README.md ./`.

**TODO 2, in `Dockerfile`:** write the two instructions of the layer of the dependencies, as the comment describes.

<details>
<summary>💡 <b>Hints</b></summary>

- One `COPY` with the two files, to the current folder of the image, `./`.
- One `RUN` with `uv sync` and three options: the lockfile as it is, no development dependencies, and not the project itself (`uv sync --help` lists them).
- The second `uv sync`, after the code is copied, is the model: it has two of the three options.
- See [Layers and the build cache](notes.md#layers-and-the-build-cache).

</details>

Build the image, and call it `ledger-api`:

```bash
docker build -t ledger-api .
```

<details>
<summary>✅ <b>What you should see</b></summary>

The first time, Docker pulls the base image and installs the dependencies, which takes a while. It ends with `naming to docker.io/library/ledger-api:latest` and no error. `docker image ls ledger-api` lists the image.

If a step `uv sync` fails with ``No `pyproject.toml` found``, the `COPY` of TODO 2 is missing, or comes after its `RUN`. If the second `uv sync` fails with an error about `README.md`, see the paragraph above TODO 2.

</details>

Change one line of the code, for example a word in the docstring of `reports.py`, and build the image again. Then undo the change.

<details>
<summary>✅ <b>What you should see</b></summary>

A few seconds this time. The steps up to the `uv sync` of the dependencies say `CACHED`: Docker reused those layers, and only built again from `COPY src/ src/` on. That is what the order of TODO 2 is for.

</details>

Run a container from the image, with port 8000 published:

```bash
docker run --rm -p 8000:8000 ledger-api
```

<details>
<summary>✅ <b>What you should see</b></summary>

The API starts, and stops at once with `sqlite3.OperationalError: unable to open database file`. Without `DATABASE_URL`, it uses the default, `ledger.db` in `/app`, and the user `ledger` can't create files there. The image needs its configuration.

</details>

Run it again, with a database URL in a folder where the user can write, given with the option `-e`:

```bash
docker run --rm -p 8000:8000 -e DATABASE_URL=sqlite:////tmp/ledger.db ledger-api
```

In your second terminal, ask the API for the accounts.

<details>
<summary>✅ <b>What you should see</b></summary>

`[]`: the API in the container answers, on a new and empty database inside the container. Stop the container with <kbd>Ctrl</kbd>+<kbd>C</kbd>: the container is deleted (`--rm`), and that database with it.

</details>

## 5. The whole application with Docker Compose

At the root of the repository, create `compose.yaml`:

```yaml
# The whole application on your laptop: docker compose up --build
services:
  api:
    build: .
    # TODO 3: the settings of the API, as environment variables: DATABASE_URL,
    #         for the database of the service db, with the password of the file
    #         .env, and CORS_ORIGINS, the origin of the page served by web.
    #         Then start the API only when the service db is healthy.
    ports:
      - "8000:8000"

  db:
    image: postgres:18
    environment:
      POSTGRES_USER: ledger
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?set it in the file .env}
      POSTGRES_DB: ledger
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ledger -d ledger"]
      interval: 2s
      timeout: 5s
      retries: 15

  web:
    image: nginx:1.29-alpine
    volumes:
      - ./frontend:/usr/share/nginx/html:ro
    ports:
      - "8080:80"
    depends_on:
      - api

volumes:
  pgdata:
```

Then the file of the variables, `.env.example`, which is committed:

```text
# Copy this file to .env and choose your own values. .env is never committed.
POSTGRES_PASSWORD=change-me
```

Copy `.env.example` to `.env`, and in `.env`, choose a password of your own. Check that `.env` is in `.gitignore` (add it if it isn't), and that Git doesn't list it as a new file.

<details>
<summary>💡 <b>Hint</b></summary>

`cp`, then edit `.env` in VS Code. `git status` lists the new files: `.env.example` must be there, `.env` must not.

</details>

**TODO 3, in `compose.yaml`:** complete the service `api`, as the comment describes.

<details>
<summary>💡 <b>Hints</b></summary>

- The key `environment`, as in the service `db`, with two variables.
- A PostgreSQL URL has the form `postgresql://user:password@host:port/database`. The user and the database are those of the service `db`; the host is the name of the service, not `localhost` (see [Services find each other by name](notes.md#services-find-each-other-by-name)).
- `${POSTGRES_PASSWORD}` inside a value is replaced with the value of `.env`.
- The page is served by `web` at `http://localhost:8080`: that is the origin.
- `depends_on`, with the name of the service and `condition: service_healthy` (see [Start-up order](notes.md#start-up-order-depends_on-and-the-health-check)).

</details>

Start everything, in your first terminal:

```bash
docker compose up --build
```

<details>
<summary>✅ <b>What you should see</b></summary>

Compose builds the image of `api` (with the layers in the cache, in seconds), pulls `postgres` and `nginx` the first time, and starts `db` first. After `db` is `Healthy`, it starts `api` and `web`, and prints their logs, each line with the name of its service: `db-1  | ... database system is ready to accept connections`, `api-1  | ... Application startup complete.` Leave it running.

If `api` stops with `unable to open database file`, its `DATABASE_URL` is not set; with `Connection refused`, the URL says `localhost` instead of `db`; with `password authentication failed`, see [Common mistakes](notes.md#common-mistakes).

</details>

In the second terminal, list the services with their state.

<details>
<summary>💡 <b>Hint</b></summary>

`docker compose ps`.

</details>

<details>
<summary>✅ <b>What you should see</b></summary>

The three services, `api`, `db` and `web`, `Up`, `db` with `(healthy)`, and the ports `8000`, `5432` and `8080`.

</details>

## 6. Data in PostgreSQL

Ask the API for the accounts.

<details>
<summary>✅ <b>What you should see</b></summary>

`[]`: the API is connected to PostgreSQL, where `create_tables()` created the tables when it started, empty.

</details>

Load the CSV file into this database with the command line of your laptop. `db` publishes its port 5432 on your computer, so the same `ledger import` works with another database URL, given as an environment variable for one command (write your own password from `.env` instead of `<password>`):

```bash
DATABASE_URL=postgresql://ledger:<password>@localhost:5432/ledger uv run ledger import
```

Here the host is `localhost`: the command runs on your laptop, outside the containers.

<details>
<summary>✅ <b>What you should see</b></summary>

`Imported 56 transactions from data/transactions.csv`. No `ledger.db` was created: the data went to PostgreSQL. Ask the API for the accounts again: the balances `3349.10` and `906.00`.

</details>

Open `http://localhost:8080` in your browser.

<details>
<summary>✅ <b>What you should see</b></summary>

The page of `ledger`, served by nginx, with the balances and the 56 transactions. Record a lunch of `-12.50` in `checking` with the form: the balance of `checking` becomes `3336.60`. If the browser's console shows a CORS error, the value of `CORS_ORIGINS` in `compose.yaml` is not exactly `http://localhost:8080`.

</details>

Look at the amounts as PostgreSQL stores them, with `psql`, the client of PostgreSQL inside the container of `db`:

```bash
docker compose exec db psql -U ledger -c "SELECT id, amount FROM transactions ORDER BY id DESC LIMIT 2"
```

<details>
<summary>✅ <b>What you should see</b></summary>

The lunch, `57`, with `-1250`, and the transaction `56` with `240`: whole numbers of cents, as in SQLite. The `Money` type did the same conversion on the new database.

</details>

## 7. The data survives a restart

Stop the application and delete its containers with `docker compose down`, then start it again, this time in the background.

<details>
<summary>💡 <b>Hint</b></summary>

`docker compose up` with the option `-d`. In your first terminal, if Compose is still running, <kbd>Ctrl</kbd>+<kbd>C</kbd> stops it first.

</details>

<details>
<summary>✅ <b>What you should see</b></summary>

`down` removes the three containers and the network, but not the volume `pgdata`. After `up -d`, the page and the API show the same balances as before, `3336.60` in `checking`, lunch included: the database is in the volume, not in the container.

</details>

Ask the command line inside the container of the API for the balances.

<details>
<summary>💡 <b>Hint</b></summary>

`docker compose exec`, the name of the service, and the command `ledger balance`. In the image, `ledger` is on the path: no `uv run`.

</details>

<details>
<summary>✅ <b>What you should see</b></summary>

The same balances: the command line in the container uses the same `DATABASE_URL` as the API. Leave the application running for the next step, or stop it with `docker compose down` (without `-v`).

</details>

## 8. An image for `linux/amd64`

Cloud servers usually run on `amd64` processors. Build the image of the API for that platform:

```bash
docker buildx build --platform linux/amd64 -t ledger-api:amd64 .
```

<details>
<summary>✅ <b>What you should see</b></summary>

On an Apple Silicon Mac, Docker builds the image under emulation, several times slower than a normal build, with no change to the Dockerfile. On an `amd64` laptop or virtual machine, it takes as long as a normal build. It ends without errors, and `docker image ls ledger-api` lists the two tags, `latest` and `amd64`.

</details>

## 9. Commit, merge and tag

Check that the tests and Ruff still pass, that no `TODO` is left in `src`, `Dockerfile` and `compose.yaml`, and that `.env` and `ledger.db` are not going to be committed.

<details>
<summary>💡 <b>Hint</b></summary>

`uv run pytest`, `uv run ruff check` and `uv run ruff format --check`; `grep -rn "TODO"` with the files and folders; `git status`.

</details>

In the `README.md` of your repository, add a short section on how to run the application with Docker: copy `.env.example` to `.env` and choose a password, `docker compose up --build`, the addresses of the page and of the API, and how to load the CSV file.

Commit your work on `feature/docker` and push the branch. The commit has `settings.py`, the changes to `db.py` and `api.py`, `pyproject.toml`, `uv.lock`, `Dockerfile`, `.dockerignore`, `compose.yaml`, `.env.example` and `README.md`.

On GitHub, open a pull request from `feature/docker` to `main`. In the description, say which services `compose.yaml` starts, which settings come from environment variables, and where the data is kept. Wait for the CI check to turn green: CI runs the tests, which still use SQLite in memory, so it needs no Docker. Merge it with **Create a merge commit**, then bring your local `main` up to date and delete the branch.

Mark the last commit of `main`, the merge of this pull request, with the tag `cp4`, and push the tag. Then submit the link to that commit on Blackboard, in the assignment **Checkpoint 4**.

<details>
<summary>💡 <b>Hint</b></summary>

The same steps as for the tag `cp3`: create the tag on the commit, then push it to GitHub by its name. The link to the commit is on the page `https://github.com/<your-username>/smd-app/tags`. If you change something afterwards, move the tag to the new commit and submit the new link.

</details>

When you have finished, stop the application with `docker compose down`. The volume keeps your data for the next time; `docker compose down -v` would delete it.

## Checkpoint 4

Checkpoint 4 covers the web page and the containers. What is checked is the commit tagged `cp4`:

- [ ] **Web page**: everything listed in [What checkpoint 4 checks from this lab](../10-frontend/lab.md#what-checkpoint-4-checks-from-this-lab), in the frontend lab: `frontend/` with the API's address only in `config.js`, the balances, the form and the API's errors (its three TODOs), `textContent`, and the CORS tests;
- [ ] **Settings**: `src/ledger/settings.py` with `DATABASE_URL` and `CORS_ORIGINS` read from environment variables, with the defaults for development (TODO 1); `db.py` and `api.py` using them, with no URL and no list of origins left in the code; the `PRAGMA` only on SQLite;
- [ ] **Image**: a `Dockerfile` with a fixed base image, the layer of the dependencies before the code (TODO 2), `--no-dev`, a user that isn't `root` and `fastapi run`; a `.dockerignore` with at least `.venv`, `.env` and `*.db`; the image builds for `linux/amd64` too;
- [ ] **Compose**: `compose.yaml` with the services `api`, `db` (PostgreSQL with a health check and a named volume) and `web` (nginx serving `frontend/`); `api` with its settings from the environment and starting when `db` is healthy (TODO 3); `docker compose up --build` from a clean clone, after copying `.env.example` to `.env`, starts everything, and the data survives `docker compose down` and `up`;
- [ ] **Secrets**: `.env.example` committed, `.env` not committed and in `.gitignore`, and no password in any committed file;
- [ ] `psycopg[binary]` in the dependencies, `uv run pytest` and `uv run ruff check` passing, and no `TODO` left;
- [ ] a section in the `README.md` on how to run the application with Docker;
- [ ] the merged pull requests from `feature/frontend` and `feature/docker`, each with a description and a green check, merged with a merge commit;
- [ ] the tag `cp4` pushed to GitHub, and the link to its commit submitted on Blackboard.

[← Previous: Containers and configuration](notes.md) [Back to the session ↑](index.md)
