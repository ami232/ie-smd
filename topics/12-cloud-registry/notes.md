# The cloud and container registries

> ℹ️ **What you need first**
>
> `ledger` in containers (see [Lab: the ledger in containers](../11-docker/lab.md)): a `Dockerfile` for the API, a `compose.yaml` with the API, PostgreSQL and nginx, and the settings read from environment variables. What an image, a tag and a registry are (see [Images and containers](../11-docker/notes.md#images-and-containers)), and why cloud servers need images for `linux/amd64` (see [Images for another processor](../11-docker/notes.md#images-for-another-processor)).

## Why the cloud

`ledger` now runs with one command, `docker compose up`, but only on your laptop. Nobody else can open the page: your laptop is behind the network of your home or of the university, it has no public address, and it is switched off half of the day. To give the application to its users, it has to run on a computer that is always on, reachable from the internet, and looked after by someone: kept up to date, backed up, replaced when its disk breaks.

A company can buy servers and put them in a room of its own, which is called running **on premises**. It pays for the machines before it uses them, sizes them for the busiest day of the year, and needs people to run them. The alternative is to rent what you need from a company that runs huge data centres, by the hour or by the request, and to give it back when you no longer need it. That is the **cloud**. The three big providers are Amazon Web Services, Microsoft Azure and Google Cloud; in this course we use **Azure**.

The containers of the previous session are what makes the move easy. The image of the API that runs on your laptop is the same file that runs in the cloud: you don't install Python, uv or the dependencies on a server, you send it the image. This session prepares that move. You learn how Azure is organized, create your first resources from the command line, and set up a **container registry**, a private place in the cloud where your images are kept. At the end, the images of `ledger` are in your registry, ready to run in the cloud.

## What you rent: from machines to services

Cloud providers sell hundreds of services, but they fall into a few kinds, depending on how much of the work they do for you.

> 📘 **Definition: IaaS, PaaS, SaaS and serverless**
>
> - **IaaS** (*infrastructure as a service*): you rent virtual machines, disks and networks. You install and maintain everything on top: the operating system updates, the database server, your application. Example: an Azure virtual machine with Ubuntu.
> - **PaaS** (*platform as a service*): you give the platform your application, as code or as an image, and it runs it. The provider looks after the machines, the operating system and the runtime. Example: Azure Container Apps, which runs your images.
> - **SaaS** (*software as a service*): you use a finished application through the browser, and configure it. Example: Microsoft 365, GitHub.
> - **Serverless**: a kind of PaaS where you don't choose or size any server at all. The platform starts copies of your program when requests arrive, stops them when there are none, and charges you only for the time they run.

The further down the list, the less you control and the less you have to look after. A **managed service** is a service of this kind for a common need: a managed database such as **Azure SQL Database** is a database server that the provider installs, updates, backs up and restarts for you; you only create databases and connect to them. Its serverless tier also pauses when nobody uses it.

For `ledger`, the plan is the same three parts as in Docker Compose, each on a service that suits it:

| Part of `ledger` | On your laptop (Compose) | In Azure |
|---|---|---|
| The images | built by `docker compose up --build` | built by GitHub Actions, kept in **Azure Container Registry** |
| The API | the service `api` | a **Container App**, serverless |
| The web page | the service `web`, nginx | a second **Container App**, from the image of nginx with the page |
| The database | the service `db`, PostgreSQL in a container with a volume | **Azure SQL Database**, managed and serverless |

This page covers the first row: the images, in a registry.

## Paying for the cloud

In the cloud, every resource has a price, usually per hour, per gigabyte or per request, and the bill is the sum of what you used. Two habits follow from it. First, **idle resources still cost money** unless the service can scale to zero: a virtual machine that nobody uses is billed every hour, a serverless Container App without requests is not. Second, **resources you forget keep costing**: delete what you no longer need, and put everything that belongs together in one place, so that you can delete it in one go.

This course uses **Azure for Students**, a subscription for students with USD 100 of credit for twelve months and no credit card. When the credit runs out, the resources stop: you can't be charged. Some services also have a free amount each month, for example 750 hours of the smallest PostgreSQL server for twelve months, which is enough to run one server all month. `ledger` uses about USD 5 a month of the credit, almost all of it for the registry.

> ⚠️ **Watch the credit**
>
> The **Cost Management** page of the Azure portal shows what you have spent and on what. Check it after each session. A resource you don't recognize, or a cost that grows every day, is the first sign that something was left running.

## How Azure is organized

Everything you create in Azure, a registry, a database, a Container App, is a **resource**, and resources live in a hierarchy of containers that decide who can do what and who pays.

> 📘 **Definition: tenant, subscription, resource group, resource**
>
> - A **tenant** is the directory of an organization: its users and groups. Your IE account belongs to IE's tenant.
> - A **subscription** is a billing account inside a tenant: everything created in it is paid by it. Your *Azure for Students* subscription is yours, inside IE's tenant.
> - A **resource group** is a folder of resources inside a subscription, for resources that belong to the same application and that you create, manage and delete together.
> - A **resource** is one service you create and pay for: a registry, a database server, a Container App.

```text
tenant: IE University                       who you are
 └── subscription: Azure for Students         who pays
      └── resource group: rg-ledger            one application
           ├── container registry: ledgerjsmith
           ├── managed identity: ledger-github
           └── the database and the Container Apps, when ledger runs in Azure
```

Each resource is created in a **region**, a group of data centres in one area, such as `francecentral` (Paris) or `spaincentral` (Madrid). Choose the region close to your users, and keep all the resources of an application in the same one: traffic between regions is slower, and may be billed. Azure for Students only allows a few regions, and the list is **not the same for every student**: the lab shows how to read yours.

**Permissions** are given with **roles**, on a **scope**. A role is a set of allowed actions: **Reader** can look, **Contributor** can create, change and delete resources, **Owner** can do that and also give roles to others. A scope is where the role applies: a whole subscription, one resource group or one resource. On your own subscription, you are Owner. When you give a program access, give it the smallest role on the smallest scope that does the job: this is the **principle of least privilege**, and it limits what a leaked credential or a bug can break.

## Talking to Azure: the portal and the CLI

There are two ways to work with Azure. The **portal**, `https://portal.azure.com`, is a website with a page for every resource: good for looking around, reading costs and checking that something exists. The **Azure CLI** (*command-line interface*), the command `az`, does the same from the terminal: good for everything you want to be able to repeat.

Commands are better than clicks for the same reasons as in the rest of the course: you can read them again, copy them into the README, run them again for another region or another student, and see in Git when they changed. A resource created by clicking through ten screens can only be recreated by remembering ten screens. The commands of `az` follow the same pattern, `az <service> <action> --option value`:

```bash
az login                                       # opens the browser to sign in
az account list --output table                 # the subscriptions you can use
az account set --subscription "Azure for Students"
az group create --name rg-ledger --location francecentral
az acr create --resource-group rg-ledger --name ledgerjsmith --sku Basic
az group delete --name rg-ledger               # deletes the group and everything in it
```

Two options are useful with every command. `--output` (or `-o`) chooses the format: `json`, the default, for everything; `table` for reading; `tsv` for plain values that a script can use. `--query` picks part of the answer, with a small query language called JMESPath:

```bash
az group show --name rg-ledger --query id --output tsv
```

prints only the identifier of the group, which you can keep in a shell variable, `RG_ID=$(az group show ...)`, and pass to the next command. Long commands are split over several lines with `\` at the end of each line, and values that change from student to student, your region or the name of your registry, are kept in variables at the top, so that the commands themselves are the same for everyone.

Before a subscription can create a kind of resource for the first time, the **resource provider** of that service has to be registered in it, once: `Microsoft.ContainerRegistry` for registries, `Microsoft.App` for Container Apps, `Microsoft.Sql` for the database. `az provider register` does it, and it takes a few minutes. If you forget, the first command for that service fails with a message that says which provider is missing.

## Container registries

In the previous session, Docker pulled `postgres:18` and `nginx:1.29-alpine` from Docker Hub, a public registry. The images of `ledger` need a registry too, so that the cloud can pull them, but a private one: they are your code.

> 📘 **Definition: registry, repository, tag and digest**
>
> - A **registry** is a server that stores images. Its address, the **login server**, is the first part of the full name of an image: `ledgerjsmith.azurecr.io`.
> - A **repository** is the set of versions of one image in the registry: `ledger-api`, `ledger-web`.
> - A **tag** names one version in a repository: `ledger-api:3f2c1ab…`. A tag can be moved to another image later.
> - A **digest** is the fingerprint of the content of one image, `sha256:d9ad…`. It never changes: the same digest is always exactly the same image.

The full name of an image puts the three together: `ledgerjsmith.azurecr.io/ledger-api:3f2c1ab`. Docker reads the registry from the first part of the name; without one, as in `postgres:18`, it uses Docker Hub. **Azure Container Registry** (ACR) is Azure's registry service. Its name must be unique in all of Azure, between 5 and 50 lowercase letters and digits, because it becomes the login server. The **Basic** tier, about USD 5 a month, is enough for a course or a small team.

Working with a registry takes three commands. `az acr login` signs Docker in to your registry with your Azure account; then `docker push` sends an image whose name starts with the login server, and `docker pull` (or the cloud, when it runs the image) gets it back:

```bash
az acr login --name ledgerjsmith
docker build --platform linux/amd64 -t ledgerjsmith.azurecr.io/ledger-api:manual .
docker push ledgerjsmith.azurecr.io/ledger-api:manual
az acr repository show-tags --name ledgerjsmith --repository ledger-api --output table
```

A push sends only the layers the registry doesn't have yet. The base image and the layer of the dependencies are uploaded once; after a change to the code, only the last layers travel.

## Images for the cloud: build once, configure per environment

The cloud runs `linux/amd64` images. On an Apple Silicon Mac, `docker build --platform linux/amd64` builds them under emulation, slowly. The runners of GitHub Actions are `amd64` machines, so teams usually build their images in a CI workflow: natively, as fast as a normal build, and from the code in Git rather than from whatever is on your disk.

The rule behind this is to **build one image and configure it per environment**. The image of the API that runs with Compose is the image that runs in Azure: the database URL and the allowed origins come from environment variables (see [Configuration from environment variables](../11-docker/notes.md#configuration-from-environment-variables)), which are different in each place. An image built for each environment, with its settings inside, would be a different program in each place, and what was tested would not be what runs.

The web page needs the same treatment. In Compose, the service `web` was the image `nginx` with the folder `frontend/` mounted as a volume, which only works where the folder is, on your laptop. For the cloud, the page becomes an image of its own, with the files copied in. But the page has one setting, the address of the API in `config.js`, and in the browser there are no environment variables: `config.js` is a file the browser downloads. The solution is a small script that runs when the container starts and writes `config.js` from an environment variable of the container, `API_BASE`. The image of `nginx` runs every script in its folder `/docker-entrypoint.d/` before nginx starts, so the Dockerfile only has to put the script there:

```dockerfile
# The image of the web page: nginx serving the files of frontend/.
FROM nginx:1.29-alpine

# The page. config.js is the default for development; the container rewrites it when it starts.
COPY index.html app.js style.css config.js /usr/share/nginx/html/

# nginx runs every script in /docker-entrypoint.d/ before it starts.
COPY --chmod=755 write-config.sh /docker-entrypoint.d/40-write-config.sh
```

```sh
#!/bin/sh
# Runs when the container starts, before nginx: writes config.js with the address
# of the API from the environment variable API_BASE.
set -eu
if [ -n "${API_BASE:-}" ]; then
    echo "const API_BASE = \"$API_BASE\";" > /usr/share/nginx/html/config.js
fi
```

The Dockerfile copies the four files of the page one by one, not the whole folder, so that the Dockerfile and the script are not served as part of the site. In `compose.yaml`, the service `web` now builds this image, and sets `API_BASE` to `http://localhost:8000/api`; in Azure, the Container App of the page sets it to the public address of the API. Same image, two environments.

## The cloud in your project

For the application of your group project, the same pieces apply, in your team's resource group:

1. **One registry** for the team, with one repository per image: the API and the web page.
2. **The web page as an image** of nginx that writes its configuration when it starts, so that the same image runs with Compose and in Azure.
3. **The commands in the README**: every `az` command that created a resource, with the values in variables, so that the setup can be repeated and reviewed.

## Common mistakes

- **Working in the wrong subscription.** `az` uses the default subscription, which may be another one your account can see. Check with `az account show`, and choose with `az account set` before creating anything.
- **A region your subscription doesn't allow.** Azure refuses with `RequestDisallowedByAzure`, or in the portal "This policy maintains a set of best available regions". Read your own list of regions, and use one region for everything.
- **A registry name with capitals or hyphens**, or one that already exists somewhere in Azure. `az acr check-name` says whether a name is free.
- **`docker push` without the login server in the name.** `docker push ledger-api` tries Docker Hub. The image must be tagged with the full name, `ledgerjsmith.azurecr.io/ledger-api:...`.
- **`unauthorized: authentication required`** on a push: `az acr login` was not run, or its session expired (it lasts three hours).
- **Pushing an `arm64` image from an Apple Silicon Mac.** It is stored without complaint, and fails only when the cloud tries to run it. Build with `--platform linux/amd64`, or let the workflow build it.

> ✅ **Key takeaways**
>
> - The **cloud** rents computing, storage and services by use. **IaaS** rents machines, **PaaS** runs your code or images for you, **serverless** also scales to zero and charges only for use, and **managed services** such as a managed PostgreSQL look after a common need for you.
> - In Azure, a **tenant** holds the users, a **subscription** pays, a **resource group** holds the resources of one application, and each **resource** lives in a **region**. Roles such as Contributor are given on a scope: give programs the smallest role on the smallest scope.
> - The **Azure CLI**, `az`, creates resources with commands that can be read, repeated and kept in the README; `--query` and `--output tsv` turn its answers into values for the next command.
> - A **container registry** stores images by repository and tag; **Azure Container Registry** is Azure's.
> - **Build one image, configure it per environment**: the same images run with Compose and in Azure, with their settings from environment variables; the web page writes its `config.js` from `API_BASE` when its container starts.

## Exercises

**1.** For each part of this system, say whether it is IaaS, PaaS (serverless or not), SaaS or a managed service, and what you would still have to look after yourself: (a) a virtual machine with Ubuntu where you install Docker and run `docker compose up`; (b) the API of `ledger` in a Container App; (c) Azure Database for PostgreSQL; (d) GitHub, where the code is.

<details>
<summary>✅ <b>Solution</b></summary>

(a) IaaS: you look after the operating system and its updates, Docker, the PostgreSQL in its container and its backups, the disk space and the restarts. Everything the containers need, on a machine billed every hour, used or not. (b) PaaS, serverless: you give it the image and its settings; Azure runs it, scales it, restarts it if it crashes, and stops it when there are no requests. You still look after the image and its configuration. (c) A managed service: Azure installs, updates and backs up PostgreSQL. You create the databases and users, and choose the size. (d) SaaS: you use the finished application and configure your repositories; GitHub runs everything.

</details>

**2.** Why does the Dockerfile of the web page copy `index.html app.js style.css config.js` one by one instead of `COPY . /usr/share/nginx/html/`? And why does `write-config.sh` do nothing when `API_BASE` is not set?

<details>
<summary>✅ <b>Solution</b></summary>

Everything in `/usr/share/nginx/html/` is served to anyone who asks for it. `COPY .` would also publish the `Dockerfile` and `write-config.sh`, and any file added to the folder later: listing the files of the page keeps the site to what it should be. When `API_BASE` is not set, the script leaves the `config.js` copied into the image, the one for development, with `http://localhost:8000/api`: the image still works on a laptop without configuration, as the settings of the API do with their defaults.

</details>

[← Back to the session](index.md) [Next: Lab →](lab.md)
