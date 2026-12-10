# Containers and configuration

> ℹ️ **What you need first**
>
> `ledger` with a web API, its tests and a web page in `frontend/` (see [Lab: a web page for the ledger](../10-frontend/lab.md)): the API in `api.py` on a SQLite database through SQLAlchemy (`db.py`), and the page served on its own port, allowed by CORS. What a container is, compared with a virtual machine (see [Three places to run software](../01-dev-environments/notes.md#three-places-to-run-software-host-virtual-machine-container)), and Docker installed and working (see [Docker](../02-linux-shell/setup.md#docker)).

## Why containers

To run `ledger` today, a teammate has to install uv and Python 3.14, run `uv sync`, start the API with `uv run fastapi dev`, and start a second server for the page. It works because every teammate's laptop is set up the same way, and only for as long as it stays that way. A real deployment adds more pieces: a database server such as **PostgreSQL**, which needs its own installation, users and passwords, and a web server for the page. Each piece is installed differently on macOS, on Windows and on Linux, and each laptop ends up with slightly different versions. This is the "it works on my machine" problem again, now with three programs instead of one.

A **container** solves it by packaging each program with everything it needs to run: the operating system files, the Python interpreter, the libraries and the code. Containers share the kernel of the machine they run on, so they start in a second and take little space, and the same container runs identically on your laptop, on a teammate's and on a server in the cloud. The tool used to build and run them is **Docker**.

For `ledger`, the result is that one command, `docker compose up`, starts the three parts of the application, the API, PostgreSQL and a web server for the page, with the right versions and the right settings, on any computer with Docker.

## Images and containers

Two words are used all the time, and they mean different things.

> 📘 **Definition: image and container**
>
> - An **image** is a read-only package with the files a program needs (a minimal Linux, Python, the libraries, the code) and the command that starts it. It is built once and doesn't change.
> - A **container** is a running instance of an image: a group of isolated processes with their own view of the files, of the network and of the other processes. Many containers can run from the same image, and each one can be started, stopped and deleted.

The relation is the same as between a program file and a running program, or between a class and its objects. An image has a **name** and a **tag**, such as `postgres:18` or `nginx:1.29-alpine`: the name says what it is, the tag which version. Ready-made images are published in a **registry**, a server that stores images by name and tag. Docker Hub is the default one; `ghcr.io` is GitHub's. When you run an image that isn't on your computer, Docker downloads it first, which is called a **pull**.

```bash
docker run --rm -p 8080:80 nginx:1.29-alpine
```

This command pulls the image `nginx:1.29-alpine`, a web server on a small Linux called Alpine, starts a container from it, and connects port 8080 of your computer to port 80 of the container: `http://localhost:8080` shows nginx's welcome page. `--rm` deletes the container when it stops (with <kbd>Ctrl</kbd>+<kbd>C</kbd>). A few more commands are enough to work with containers:

| Command | What it does |
|---|---|
| `docker image ls` | lists the images on your computer |
| `docker ps` | lists the running containers (`-a`: the stopped ones too) |
| `docker logs <container>` | prints what a container wrote to its output |
| `docker exec -it <container> sh` | opens a shell inside a running container |
| `docker stop <container>` | stops a container |

Changes made inside a container, for example a file written by the program, live in the container: they disappear when it is deleted, and they never go back into the image. Every new container starts from the image as it was built.

## A Dockerfile for a uv project

You build your own image from a **Dockerfile**, a text file at the root of the repository with the steps to prepare it. This is the Dockerfile of the API of `ledger`:

```dockerfile
# The image of the API: Python 3.14 and uv, the locked dependencies, the code of ledger.
FROM ghcr.io/astral-sh/uv:0.12.9-python3.14-trixie-slim

WORKDIR /app

ENV UV_LINK_MODE=copy \
    UV_COMPILE_BYTECODE=1 \
    PYTHONUNBUFFERED=1

# The dependencies first: this layer is rebuilt only when pyproject.toml or uv.lock change.
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev --no-install-project

# Then the code, which changes more often.
COPY README.md ./
COPY src/ src/
RUN uv sync --frozen --no-dev

ENV PATH="/app/.venv/bin:$PATH"

# Run as a user without privileges, not as root.
RUN useradd --system --no-create-home ledger
USER ledger

EXPOSE 8000
CMD ["fastapi", "run", "src/ledger/api.py", "--port", "8000"]
```

Each line is an **instruction**, run in order:

- **`FROM`** is the base image the new one starts from. `ghcr.io/astral-sh/uv:0.12.9-python3.14-trixie-slim` is published by the authors of uv: a small Debian Linux (version "trixie", "slim" because it leaves out what a server doesn't need) with Python 3.14 and uv 0.12.9 installed. The tag fixes all three versions.
- **`WORKDIR`** creates the folder `/app` inside the image and makes it the current folder for the next instructions.
- **`ENV`** sets environment variables in the image. `UV_LINK_MODE=copy` makes uv copy the packages instead of linking them (the links would point to uv's cache, which isn't kept in the image), `UV_COMPILE_BYTECODE=1` compiles the Python files once, when the image is built, so that the API starts faster, and `PYTHONUNBUFFERED=1` makes Python print the logs at once instead of keeping them in a buffer.
- **`COPY`** copies files from your repository into the image.
- **`RUN`** runs a command while the image is built. `uv sync --frozen --no-dev` installs the exact versions of `uv.lock` (`--frozen` uses the lockfile as it is, without checking it against `pyproject.toml`), without the development dependencies, pytest and Ruff, which the API doesn't need to run.
- **`USER`** changes the user that runs the next instructions and the container.
- **`EXPOSE`** documents the port the program listens on. It doesn't publish it: that is done when the container is started.
- **`CMD`** is the command the container runs when it starts. `fastapi run` is the production server: unlike `fastapi dev`, it doesn't reload the code when a file changes, and it listens on every network interface of the container, not only on `127.0.0.1`.

`COPY README.md` is there because `pyproject.toml` names it as the project's readme: uv needs it to install the project, `ledger`, in the second `uv sync`. `ENV PATH=...` puts the programs of the virtual environment, `fastapi` and `ledger`, on the path, so the container runs them without `uv run`.

`docker build -t ledger-api .` builds the image from the Dockerfile in the current folder (`.`) and names it `ledger-api`.

### Layers and the build cache

Each instruction of a Dockerfile adds a **layer** to the image: the files it changed. Docker keeps the layers of every build, and in the next build it reuses a layer if its instruction and the files it copies haven't changed. As soon as one layer changes, every layer after it is built again.

That is why the Dockerfile copies the files in two steps. Installing the dependencies is the slow part, and they change rarely; the code changes every few minutes. With `pyproject.toml` and `uv.lock` copied first, and `uv sync --no-install-project` installing only the dependencies, a change in `src/` rebuilds only the last few layers, in a second:

| Layer | Rebuilt when |
|---|---|
| `FROM`, `WORKDIR`, `ENV` | the base image or these lines change |
| `COPY pyproject.toml uv.lock` + `uv sync --no-install-project` | a dependency changes |
| `COPY src/` + `uv sync` | any file of the code changes |
| `useradd`, `USER`, `CMD` | anything above changes |

A Dockerfile that starts with `COPY . .` and then installs everything works too, but it installs all the dependencies again after every change to the code. This is the pattern that uv's documentation recommends for Docker.

### Only what the image needs: `.dockerignore`

`docker build` sends the folder you give it, the **build context**, to Docker. A file `.dockerignore` at the root lists what is never sent, with the same syntax as `.gitignore`:

```text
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

Three of these lines matter most. **`.venv/`**: your virtual environment was built for your operating system and processor, and copied into a Linux image it breaks the one uv creates there. **`.env`**: it holds passwords, which must never end up inside an image (see [Secrets: `.env` and `.env.example`](#secrets-env-and-envexample)). **`*.db`**: your local data doesn't belong in the image. The others keep the context small: the image of the API doesn't need the tests, the history of Git or the page.

### Not as root

By default, the program in a container runs as `root`, the administrator of the container. If someone finds a way to make the API run commands, they would run them with every permission inside the container. `useradd` creates an ordinary user, `ledger`, and `USER ledger` makes the container run as that user. The files of the image belong to `root`, so the API can read them but not change them.

A consequence: the user `ledger` can't create files in `/app`. Without a database URL, the API tries to create `ledger.db` there and fails with `unable to open database file`. The image is meant to be run with its configuration, which is the subject of [Configuration from environment variables](#configuration-from-environment-variables).

## Ports and volumes

A container has its own network and its own files. Two options of `docker run` connect them to your computer.

**Ports.** Inside the container, the API listens on port 8000, but that port belongs to the container's network, not to your computer's. `-p 8000:8000` **publishes** it: requests to port 8000 of your computer (the number on the left) go to port 8000 of the container (the number on the right). The two numbers can differ: `-p 9000:8000` makes the same API answer at `http://localhost:9000`. If the port on the left is already in use, for example by a `fastapi dev` you forgot to stop, Docker refuses to start the container with `port is already allocated`.

**Volumes.** The files a container writes disappear when it is deleted. A database can't live like that, so its folder is kept in a **volume**, storage managed by Docker that exists outside every container. `-v pgdata:/var/lib/postgresql` mounts the volume `pgdata` at the folder where PostgreSQL keeps its data: the container can be deleted and created again, and the data is still there. A **bind mount** is the other kind: `-v ./frontend:/usr/share/nginx/html:ro` makes a folder of your computer appear inside the container, here read-only (`ro`). Use volumes for data that the container owns, and bind mounts to give the container files from your repository.

## Docker Compose

`ledger` needs three containers, each with its ports, volumes and settings, started in the right order. Typing three long `docker run` commands is slow and easy to get wrong. **Docker Compose** describes them all in one file, `compose.yaml`, at the root of the repository:

```yaml
services:
  api:
    build: .
    environment:
      DATABASE_URL: postgresql://ledger:${POSTGRES_PASSWORD}@db:5432/ledger
      CORS_ORIGINS: http://localhost:8080
    ports:
      - "8000:8000"
    depends_on:
      db:
        condition: service_healthy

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

> 📘 **Definition: service**
>
> In Docker Compose, a **service** is one part of the application, run as a container: its image (or how to build it), its ports, volumes, environment variables and dependencies. `compose.yaml` lists the services of the application, and `docker compose up` starts them all.

- **`api`** is built from the Dockerfile of the repository (`build: .`). Its settings arrive as environment variables, and it publishes port 8000.
- **`db`** runs the official image of PostgreSQL 18. On its first start, with an empty volume, it creates the user, the password and the database named in its three variables. Its data lives in the volume `pgdata`, declared at the end of the file.
- **`web`** runs nginx with the folder `frontend/` of the repository mounted where nginx looks for files. The page needs no image of its own: the files are sent as they are. It answers at `http://localhost:8080`, and its `config.js` still points to the API at `http://localhost:8000/api`, which is published by the service `api`.

### Services find each other by name

Compose creates a **network** for the application, and on it, each service is reachable by its **name**. That is why the database URL of the API says `@db:5432`: inside the network, `db` is the address of the database container. `localhost` would not work: inside the container of the API, `localhost` is the container itself, where no database is listening, and the API fails with `connection to server at "127.0.0.1", port 5432 failed: Connection refused`.

The browser is different: it runs on your computer, outside the network, so the page calls the API through the published port, `localhost:8000`. The same applies to the origin the API must allow with CORS: the page is loaded from `http://localhost:8080`, so that is the value of `CORS_ORIGINS`.

### Start-up order: `depends_on` and the health check

`depends_on` tells Compose to start one service after another. On its own, it only waits until the other container has **started**, and PostgreSQL needs a few seconds after starting before it accepts connections: an API that connects at once fails. A **health check** solves it. Compose runs the command of `healthcheck` inside the container every `interval` until it succeeds; `pg_isready` succeeds when PostgreSQL accepts connections. With `condition: service_healthy`, the API starts only once the database is **healthy**, and `docker compose ps` shows `(healthy)` next to it.

### The commands

| Command | What it does |
|---|---|
| `docker compose up --build` | builds the images that have a `build`, and starts every service, printing their logs; <kbd>Ctrl</kbd>+<kbd>C</kbd> stops them |
| `docker compose up -d` | starts them in the background (`-d`, detached) |
| `docker compose ps` | lists the services, their state and their ports |
| `docker compose logs -f api` | follows the logs of one service |
| `docker compose exec api ledger balance` | runs a command in the running container of a service |
| `docker compose down` | stops and deletes the containers and the network; the **volumes stay** |
| `docker compose down -v` | the same, and also deletes the volumes: the data is gone |

Because the data lives in the volume, `docker compose down` followed by `docker compose up` gives you the same transactions as before. Only `down -v` starts from an empty database.

## Configuration from environment variables

Until now, the database URL was written in `db.py`, `sqlite:///ledger.db`, and the allowed origins in `api.py`. Both are different on your laptop, in Compose and in the cloud, but the code is the same everywhere. Values that change between the places where the application runs are **configuration**, and they don't belong in the code: changing them would mean changing the code, and a password written in the code ends up on GitHub.

> 📘 **Definition: configuration**
>
> The **configuration** of an application is every value that changes between the places where it runs (a developer's laptop, the tests, production), while the code stays the same: database URLs, passwords and keys, the addresses of other services, allowed origins. The usual way to give it to the application is through **environment variables**, which every operating system, Docker and every cloud service can set.

An **environment variable** is a name and a text value that a process receives from whoever starts it. In the shell, `NAME=value command` sets one for a single command; in Compose, the key `environment` sets them for a service; in Python, `os.environ` is a dictionary with them. `ledger` reads all its settings in one module, `settings.py`:

```python
"""The settings of ledger, read from environment variables."""

import os

# Where the data is: a SQLite file by default, PostgreSQL in Docker Compose.
DATABASE_URL = os.environ.get("DATABASE_URL", "sqlite:///ledger.db")

# The origins of the web pages that may call the API from a browser, separated
# by commas in the environment variable.
CORS_ORIGINS = os.environ.get(
    "CORS_ORIGINS", "http://localhost:5500,http://127.0.0.1:5500"
).split(",")
```

`os.environ.get(name, default)` returns the value of the variable, or the default if it isn't set. The defaults are the values for development on your laptop, so `uv run ledger` and `uv run fastapi dev` keep working exactly as before, without setting anything. An environment variable is always a single text, so a list such as the origins is written with commas and split into a Python list. `db.py` then creates its engine with `settings.DATABASE_URL`, and `api.py` gives `settings.CORS_ORIGINS` to the CORS middleware. Nothing else in the code knows where the values come from.

Keeping every setting in one module has the same benefit as keeping the API's address in `config.js`: to see what can be configured, you read one file. Libraries such as **pydantic-settings** do the same with more features (types checked when the application starts, `.env` files read by Python), and are worth it when an application has many settings. For two, `os.environ` is enough.

### Secrets: `.env` and `.env.example`

The password of the database is a **secret**: anyone who has it can read and change all the data. It must not be in the code, in `compose.yaml`, in the image or in the history of Git. `compose.yaml` therefore doesn't contain it, only `${POSTGRES_PASSWORD}`, and Compose replaces it with the value from a file **`.env`** next to `compose.yaml`:

```text
POSTGRES_PASSWORD=a-long-password-of-your-own
```

`.env` is in `.gitignore` and in `.dockerignore`, so it is never committed and never copied into an image. A teammate who clones the repository needs to know which variables to set, so the repository includes a file **`.env.example`**, committed, with the same names and example values, no real ones:

```text
# Copy this file to .env and choose your own values. .env is never committed.
POSTGRES_PASSWORD=change-me
```

Starting the project is then `cp .env.example .env`, choosing the values, and `docker compose up`. If `.env` is missing, `${POSTGRES_PASSWORD:?set it in the file .env}` makes Compose stop at once with that message, instead of starting a database without a password.

The other settings of the API, `CORS_ORIGINS` and the rest of `DATABASE_URL`, are not secret and are the same for everyone who runs Compose, so they are written in `compose.yaml` directly. A useful rule: `.env` for secrets and for values that change from one person to another; `compose.yaml` for the rest.

Never put a secret in the Dockerfile with `ENV`, or copy `.env` into the image: anyone with the image can read it, for example with `docker history`. And if a secret is ever committed, deleting it in a new commit is not enough, because it stays in the history: change the password.

## Development and production

The same code now runs in three ways, and only the configuration changes:

| | Development | Docker Compose | Production, in the cloud |
|---|---|---|---|
| The API | `uv run fastapi dev`, reloads on every change | `fastapi run` in the image | the same image |
| The database | SQLite, `ledger.db` (the default) | PostgreSQL in the service `db` | a managed PostgreSQL |
| The page | `python -m http.server 5500` | nginx in the service `web` | a hosting service for static sites |
| The settings | the defaults of `settings.py` | `environment` in `compose.yaml`, `.env` | set in the cloud service, secrets in its secret store |

**Development** is optimised for changing code fast: the server reloads, the database is a file, nothing to start. **Production** is optimised for running reliably: a fixed image, a database server, no reloading, secrets kept by the platform. Docker Compose sits between them: it runs on your laptop, but with the same image and the same kind of database as production, so problems that only appear with PostgreSQL or inside a container appear on your laptop first.

The tests keep their own configuration: they create a SQLite database in memory, `sqlite://`, for each test (see [Testing code that uses a database](../09-testing/notes.md#testing-code-that-uses-a-database)), whatever `DATABASE_URL` says. They stay fast, and CI needs no database server.

## From SQLite to PostgreSQL

Moving `ledger` to PostgreSQL needs three small changes, because the application talks to the database through SQLAlchemy.

**A driver.** SQLAlchemy needs a Python package that speaks PostgreSQL's network protocol: **psycopg**. `uv add "psycopg[binary]"` installs it with its compiled parts included, so nothing else needs to be installed on the computer or in the image.

**The URL.** A PostgreSQL URL names the user, the password, the server, the port and the database: `postgresql://ledger:password@db:5432/ledger`. SQLAlchemy uses psycopg for it; `postgresql+psycopg://` says the same explicitly.

**What only SQLite does.** `db.py` turned on the foreign keys of SQLite with `PRAGMA foreign_keys = ON` for every connection. PostgreSQL always checks foreign keys, and doesn't know `PRAGMA`: the statement fails. The function now runs it only when the database is SQLite:

```python
@event.listens_for(engine, "connect")
def enable_foreign_keys(dbapi_connection, connection_record):
    """SQLite checks foreign keys only when asked to, once per connection.
    PostgreSQL always checks them, and doesn't know PRAGMA."""
    if engine.dialect.name == "sqlite":
        dbapi_connection.execute("PRAGMA foreign_keys = ON")
```

Everything else stays the same. The tables are created by `create_tables()` when the API starts, as before, now in PostgreSQL. The amounts are stored in the same way: the `Money` type converts each `Decimal` into a whole number of cents, and PostgreSQL stores integers exactly like SQLite. In the table, a lunch of −12.50 is `-1250` in both databases:

```text
$ docker compose exec db psql -U ledger -c "SELECT id, amount FROM transactions ORDER BY id DESC LIMIT 1"
 id | amount
----+--------
 57 |  -1250
```

`reports.py`, `storage.py` and `api.py` don't change at all. That was the point of putting the database behind SQLAlchemy and the conversion of money in one type: the change of database is a change of configuration.

The two databases are still not identical. PostgreSQL is stricter than SQLite: it refuses a text longer than the `String(50)` of a column, where SQLite stores it anyway, and it checks types. The tests run on SQLite, so a difference of this kind only appears when the application runs on PostgreSQL. Running the API in Compose before every merge, and keeping the limits of the columns and of the Pydantic models the same (`max_length=50` in both), keeps the two close.

## Images for another processor

An image contains programs compiled for one processor architecture. On a Mac with Apple Silicon, `docker build` produces an image for `linux/arm64`; most cloud servers, and many laptops, are `linux/amd64` (see [Processor architectures](../01-dev-environments/notes.md#processor-architectures)). An `arm64` image doesn't start on an `amd64` server: it fails with `exec format error`.

`docker build` can build for another **platform**, with `--platform`:

```bash
docker build --platform linux/amd64 -t ledger-api:amd64 .
```

Docker runs the instructions of the Dockerfile under emulation, so on an Apple Silicon Mac it takes several times longer than a normal build. The Dockerfile itself doesn't change: the base image is published for both architectures, and uv installs the right version of each package, such as the compiled parts of psycopg. On an `amd64` laptop, a normal `docker build` already produces this platform.

## Designing the containers of your project

For the application of your group project:

1. **One Dockerfile per program you write**, starting from a fixed tag of a base image, with the dependencies installed before the code is copied, a `.dockerignore`, a user that isn't `root`, and `fastapi run` as its command.
2. **One `compose.yaml` for the whole application**: your API, its database with a volume and a health check, and the frontend, so that any member of the team runs everything with `docker compose up --build`.
3. **One settings module**, with every value that changes between environments read from an environment variable, and a default that works for development.
4. **A `.env.example`** with every variable that `.env` must define, and no real secret anywhere in the repository.
5. **A short section in the README** that explains how to run the project with Docker.

## Common mistakes

- **`localhost` between containers.** Inside a container, `localhost` is the container itself. Services reach each other by their names: `db`, `api`.
- **Starting the API before the database is ready.** `depends_on` alone doesn't wait for PostgreSQL to accept connections: add a health check and `condition: service_healthy`.
- **Committing `.env`.** Check that it is in `.gitignore` before the first commit. If a secret was pushed, change it.
- **Changing the password in `.env` after the first start.** PostgreSQL creates its user only once, with an empty volume; afterwards, the old password is still the valid one, and the API fails with `password authentication failed`. In development, `docker compose down -v` deletes the volume and its data, and the next `up` creates the user again with the new password.
- **`docker compose down -v` when you meant `down`.** The `-v` deletes the database.
- **Forgetting `--build`.** `docker compose up` reuses the image it built before: changes to the code are not in it until it is built again.
- **`COPY . .` without a `.dockerignore`.** The local `.venv`, `.env` and `ledger.db` end up in the image.
- **A port already in use.** `fastapi dev` or `http.server` still running on 8000 or 5500 blocks the container that wants the same port: stop them first.

> ✅ **Key takeaways**
>
> - An **image** is a read-only package with a program and everything it needs; a **container** is a running instance of it. The same image runs the same way on every computer with Docker, and in the cloud.
> - A **Dockerfile** builds an image layer by layer. For a uv project: a fixed base image with Python and uv, the lockfile copied and `uv sync --frozen --no-dev` run **before** the code, so that changes to the code reuse the cached dependencies; a `.dockerignore`; a user that isn't `root`.
> - **Ports** connect a port of your computer to one of the container; **volumes** keep data when containers are deleted.
> - **Docker Compose** describes the services of the application in `compose.yaml` and starts them with `docker compose up`. Services reach each other by name on their network, and a **health check** with `condition: service_healthy` starts the API only when the database is ready.
> - **Configuration**, every value that changes between environments, comes from **environment variables**, read in one settings module with defaults for development. Secrets go in `.env`, never committed; `.env.example` documents the variables. With SQLAlchemy and the `Money` type, moving from SQLite to PostgreSQL is a change of URL.

## Exercises

**1.** A teammate writes this Dockerfile for `ledger`. It works, but every change to the code rebuilds everything, slowly, and the image contains a password. Find the problems and fix them.

```dockerfile
FROM ghcr.io/astral-sh/uv:0.12.9-python3.14-trixie-slim
WORKDIR /app
COPY . .
ENV DATABASE_URL=postgresql://ledger:s3cret@db:5432/ledger
RUN uv sync --frozen
CMD ["uv", "run", "fastapi", "dev", "src/ledger/api.py", "--host", "0.0.0.0"]
```

<details>
<summary>✅ <b>Solution</b></summary>

- **`COPY . .` before `uv sync`**: any change to any file invalidates the layer, so the dependencies are installed again on every build. Copy `pyproject.toml` and `uv.lock` first, run `uv sync --frozen --no-dev --no-install-project`, and only then copy `README.md` and `src/` and run `uv sync --frozen --no-dev`.
- **No `.dockerignore`**: `COPY . .` also copies `.venv`, `.git`, `.env` and `ledger.db`. Add a `.dockerignore`, and copy only what the image needs.
- **The password in `ENV`**: it is stored in the image, and `docker history` shows it. Remove the line: `DATABASE_URL` is set when the container runs, in `compose.yaml`, with the password from `.env`.
- **`uv sync` without `--no-dev`** installs pytest and Ruff, which the API doesn't need.
- **`fastapi dev`** is the development server, which watches the files to reload them. In an image, use `fastapi run`.
- **It runs as `root`**: add a user with `useradd` and `USER`.

</details>

**2.** After `docker compose up`, the logs of `api` end with `connection to server at "127.0.0.1", port 5432 failed: Connection refused`. The service `db` is healthy, and `DATABASE_URL` in `compose.yaml` is `postgresql://ledger:${POSTGRES_PASSWORD}@localhost:5432/ledger`. What is wrong? Why does the same URL work for `uv run ledger import` on your laptop?

<details>
<summary>✅ <b>Solution</b></summary>

Inside the container of `api`, `localhost` (`127.0.0.1`) is the container itself, and no database listens there. On the network of Compose, the database is reachable by the name of its service: the URL must say `@db:5432`. On your laptop, the command runs outside the containers, and `db` publishes its port 5432 on your computer with `ports: - "5432:5432"`, so `localhost:5432` reaches it there. Same database, two addresses, depending on where the program runs: one more reason to keep the URL in the configuration, not in the code.

</details>

**3.** You run `docker compose down`, then `docker compose up`. Are the transactions you recorded still there? And after `docker compose down -v`? And if you delete the line `volumes: - pgdata:/var/lib/postgresql` of the service `db`?

<details>
<summary>✅ <b>Solution</b></summary>

After `down` and `up`, yes: `down` deletes the containers, but the data is in the volume `pgdata`, which stays, and the new container of `db` mounts it again. After `down -v`, no: `-v` deletes the volume too, and PostgreSQL starts with an empty database (and creates the user and the database again). Without the line, the data stays tied to that one container of `db` (the image of PostgreSQL gives it an unnamed volume of its own): it survives a `docker compose stop` and `start`, but after `down`, the next `up` creates a new container with a new, empty database.

</details>

**4.** Decide where each of these values goes: in the code, in `compose.yaml`, in `.env`, or in `.env.example`. (a) The password of the database on your laptop. (b) The name of the variable that holds that password, so that a teammate knows they must set it. (c) The port the API listens on inside its container. (d) The rule that an amount can't have fractions of a cent. (e) The origin of the page served by the service `web`.

<details>
<summary>✅ <b>Solution</b></summary>

(a) In `.env`: it is a secret, and it can be different on each laptop. (b) In `.env.example`, with an example value, not the real one. (c) In the image and in `compose.yaml`: it is part of how the container is built and connected (the `CMD` of the Dockerfile and the port on the right of `"8000:8000"`), and it doesn't change between environments. (d) In the code: it is a business rule, the same everywhere, and it must be tested. (e) In `compose.yaml`, as the value of `CORS_ORIGINS` for the service `api`: it is configuration, but not secret, and it is the same for everyone who runs Compose; in the cloud, the platform sets a different value.

</details>

[← Back to the session](index.md) [Next: Lab →](lab.md)
