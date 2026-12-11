# Cloud deployment and secrets

The images of `ledger` are in your registry in Azure, pushed by hand. In this session they become a running application that anyone can open. GitHub Actions builds the images on every push to `main`, tags them with the commit and pushes them to the registry, signed in to Azure as a **managed identity**, without any password. Azure runs them as two **Container Apps**, the API and the web page, with the data in a serverless **Azure SQL** database and its password as a **secret** of the platform. At the end, every merged pull request deploys itself.

## The thread of the session

1. **[Cloud deployment and secrets](notes.md).** Tagging images with the commit, workflow jobs with `needs`, `if` and `permissions`, variables and secrets of a repository, OIDC (*OpenID Connect*) and federated credentials, Azure Container Apps (environments, ingress, revisions, scaling to zero), serverless Azure SQL Database and its firewall, secrets of a Container App, the two addresses of the page and the API, a deploy job, and the cost of each resource.
2. **[Lab: the ledger in Azure](lab.md).** You start the database, give GitHub Actions an identity and extend the workflow to push the images, create the environment and the two Container Apps with the database URL as a secret, and add a job that deploys every merge.

## Objectives

By the end of the session you should be able to:

- [ ] Explain why images are tagged with the commit they were built from.
- [ ] Extend a GitHub Actions workflow with jobs that depend on each other and run only for pushes to `main`, signed in to Azure with OIDC as a managed identity with a federated credential.
- [ ] Run images as Azure Container Apps with a public address, a target port and zero replicas when idle, pulling from a private registry with a managed identity.
- [ ] Create a serverless Azure SQL database, allow the connections it needs, and pass its URL to the API as a secret, never in the image or in Git.
- [ ] Connect the page and the API in the cloud with `API_BASE` and `CORS_ORIGINS`.
- [ ] Deploy every merge to `main` from the workflow, and explain the cost of each resource.

## How to study this session

| Page | What you do |
|---|---|
| [Cloud deployment and secrets](notes.md) | read, with the exercises |
| [Lab: the ledger in Azure](lab.md) | hands-on |

## Before you start

You need the images of `ledger` in your registry and the web page as an image, merged into `main` (see [Lab: the images of the ledger in Azure](../12-cloud-registry/lab.md)), your settings in `~/smd/azure.sh`, Docker, and the GitHub CLI signed in.

## Class slides

📄 [Slides (PDF)](slides.pdf)
