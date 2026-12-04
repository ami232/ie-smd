# Containers and configuration

`ledger` now has three parts: the API, its database and a web page. To run it, a teammate needs uv, Python 3.14, two servers started by hand, and, for a real deployment, a PostgreSQL server installed and configured on their own laptop. In this session you learn to package each part in a **container** with **Docker**, so that the same thing runs identically on every computer and in the cloud. You write a **Dockerfile** for the API, following uv's recommended pattern, and describe the whole application, the API, PostgreSQL and a web server for the page, in one **Docker Compose** file that starts it with one command. You also move the values that change between your laptop and the containers, the database URL and the allowed origins, out of the code and into **environment variables**, with the secrets in a `.env` file that is never committed.

## The thread of the session

1. **[Containers and configuration](notes.md).** Images and containers, a Dockerfile for a uv project, layers and the build cache, `.dockerignore`, a user that isn't `root`, ports and volumes, Docker Compose with services, a network and a health check, configuration from environment variables, `.env` and `.env.example`, development and production, moving from SQLite to PostgreSQL, and images for `linux/amd64`.
2. **[Lab: the ledger in containers](lab.md).** You read the settings from environment variables, add the PostgreSQL driver, write the Dockerfile and `compose.yaml`, run the API, PostgreSQL and the page with `docker compose up`, load the data into PostgreSQL, check that it survives a restart, build the image for `linux/amd64`, and tag your repository for checkpoint 4.

## Objectives

By the end of the session you should be able to:

- [ ] Explain what an image and a container are, and what containers give a team that installing everything on each laptop doesn't.
- [ ] Write a Dockerfile for a uv project that installs the locked dependencies before copying the code, and explain how layers and the build cache make it fast to rebuild.
- [ ] Keep files out of an image with `.dockerignore`, and run the container as a user that isn't `root`.
- [ ] Publish ports, and keep data in a volume so that it survives the containers.
- [ ] Describe an application with several services in `compose.yaml`, connect them by service name, and start the API only when the database is healthy.
- [ ] Read the configuration of an application from environment variables, with defaults for development, and keep secrets in `.env`, documented in `.env.example`.
- [ ] Explain the differences between development and production, and move an application from SQLite to PostgreSQL by changing its database URL.
- [ ] Build an image for another processor architecture with `docker buildx build --platform`.

## How to study this session

| Page | What you do |
|---|---|
| [Containers and configuration](notes.md) | read, with the exercises |
| [Lab: the ledger in containers](lab.md) | hands-on |

## Before you start

You need your repository `smd-app` with the web page of `ledger` merged into `main` (see [Lab: a web page for the ledger](../10-frontend/lab.md)), and Docker working on your computer (see [Docker](../02-linux-shell/setup.md#docker)). If the page isn't finished, the lab explains how to start from the reference version.

## Class slides

📄 [Slides (PDF)](slides.pdf)
