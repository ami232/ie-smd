# The cloud and container registries

`ledger` runs with one command, `docker compose up`, but only on your laptop: nobody else can open its page. In this session you start moving it to the **cloud**, to computers that are always on and reachable from the internet, rented from **Microsoft Azure**. You learn what the cloud rents, from virtual machines to serverless services, how Azure organizes resources in subscriptions and resource groups, and how to create them with the **Azure CLI** (*command-line interface*: the command `az`). Then you create a **container registry**, a private store for your images in Azure, push the image of the API to it, and turn the web page into an image that takes its configuration from the environment when it starts.

## The thread of the session

1. **[The cloud and container registries](notes.md).** On-premises and cloud, IaaS, PaaS and SaaS (*infrastructure*, *platform* and *software as a service*), serverless, managed services, paying for the cloud, tenants, subscriptions, resource groups, regions and roles, the Azure CLI, resource providers, registries, repositories, tags and digests, and building one image and configuring it per environment.
2. **[Lab: the images of the ledger in Azure](lab.md).** You activate Azure for Students, create a resource group and a registry with `az`, push the image of the API by hand, turn the web page into an image that writes its configuration when it starts, and write the commands in the README.

## Objectives

By the end of the session you should be able to:

- [ ] Explain what the cloud rents, and the differences between IaaS, PaaS, SaaS and serverless, with an example of each.
- [ ] Explain how Azure is organized in tenants, subscriptions, resource groups and resources, what a region is, and what a role on a scope allows.
- [ ] Create and inspect Azure resources with the Azure CLI, and use `--query` and `--output tsv` to pass values from one command to the next.
- [ ] Push an image to Azure Container Registry, and explain the difference between a registry, a repository, a tag and a digest.
- [ ] Explain why the same image runs in every environment with a different configuration.
- [ ] Build an image of the web page that writes its configuration from an environment variable when the container starts.

## How to study this session

| Page | What you do |
|---|---|
| [The cloud and container registries](notes.md) | read, with the exercises |
| [Lab: the images of the ledger in Azure](lab.md) | hands-on |

## Before you start

You need your repository `smd-app` with `ledger` in containers merged into `main` (see [Lab: the ledger in containers](../11-docker/lab.md)), Docker working on your computer, and the GitHub CLI signed in. You also need an **Azure for Students** subscription: the lab explains how to activate it with your IE account. If your containers are not finished, the first steps of the lab only need Azure.

## Class slides

📄 [Slides (PDF)](slides.pdf)
