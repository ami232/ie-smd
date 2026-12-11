# Cloud deployment and secrets

> ℹ️ **What you need first**
>
> The images of `ledger` in your own Azure Container Registry, and the web page as an image that writes its `config.js` from `API_BASE` when it starts (see [Lab: the images of the ledger in Azure](../12-cloud-registry/lab.md)). How Azure is organized in subscriptions, resource groups and roles, and how the Azure CLI (*command-line interface*, the command `az`) creates resources (see [The cloud and container registries](../12-cloud-registry/notes.md)). The CI (*continuous integration*) workflow of your repository, which runs Ruff and the tests on every pull request (see [Testing and continuous integration](../09-testing/notes.md)).

## From images to a running application

Your registry holds the images of the API and of the web page, pushed by hand from your laptop. That is not yet an application anyone can use, and pushing by hand doesn't scale: nobody can tell which code an image came from, an Apple Silicon Mac builds under emulation, and the image is whatever was on your disk at the time. This page closes both gaps. First, GitHub Actions builds the images from the code in `main` after every merge, and signs in to Azure without any password to push them. Then Azure runs them: the API and the page as two **Container Apps**, and the data in a serverless **Azure SQL** database, with the password of the database kept as a **secret** of the platform, never in the image or in Git.

```text
push to main ──▶ checks ──▶ images ──▶ deploy
                 Ruff,      build and    update the two
                 pytest     push, tagged Container Apps to
                            with the     the new tag, and
                            commit       check that the API answers
```

## Which tag: `latest` or the commit

The tag `latest` is only a convention: it is the tag Docker uses when you give none, and it moves to every new image. In a registry that the cloud pulls from, that is a problem. If the cloud runs `ledger-api:latest`, you can't tell from the name which code is running, and if a new version fails, "go back to the previous one" has no name to go back to.

The usual practice is to tag each image with the **commit** it was built from, the hash Git gives every commit. GitHub Actions gives it to a workflow in the variable `GITHUB_SHA`. The tag then answers the question "which code is running?" with a link to the exact commit, and going back means running the image of an earlier commit, which is still in the registry.

## A workflow that publishes images

The CI workflow of your repository has one job, `checks`, which runs Ruff and the tests on every pull request and on every push to `main`. The next step is to make it produce something: on every push to `main`, and only if the checks passed, build the two images and push them to the registry. This is the first half of **continuous delivery**: every change merged into `main` becomes a tested image, ready to run.

A workflow can have several jobs. By default they all start at the same time, each on its own machine; three settings of a job change that:

- **`needs: checks`** makes the job wait for the job `checks`, and skips it if `checks` failed. Untested code never becomes an image.
- **`if:`** runs the job only when a condition holds. `github.event_name == 'push' && github.ref == 'refs/heads/main'` is true for a push to `main`, and false for a pull request: code that hasn't been reviewed and merged is never published.
- **`permissions:`** says what the job may do with GitHub. `id-token: write` lets it ask GitHub for a signed token that proves which repository and branch it runs for; the next section explains why Azure needs it.

Values like `${{ vars.ACR_NAME }}` are **expressions**, which GitHub replaces before the job runs. The new job of `.github/workflows/ci.yml`:

```yaml
  images:
    needs: checks
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write # lets the job ask GitHub for the token that azure/login exchanges with Azure
    env:
      REGISTRY: ${{ vars.ACR_NAME }}.azurecr.io
    steps:
      - uses: actions/checkout@v7
      - name: Sign in to Azure as the identity of the workflow
        uses: azure/login@v3
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
      - name: Sign in to the registry
        run: az acr login --name ${{ vars.ACR_NAME }}
      - name: Build and push the image of the API
        run: |
          docker build -t $REGISTRY/ledger-api:$GITHUB_SHA .
          docker push $REGISTRY/ledger-api:$GITHUB_SHA
```

and one more step builds and pushes `ledger-web` from the folder `frontend`. The runners of GitHub Actions are `amd64` machines, so `docker build` needs no `--platform`. `vars.ACR_NAME` and `secrets.AZURE_CLIENT_ID` are values stored in the settings of the repository on GitHub, not in the file: a **variable** for values anyone may read, the name of the registry, and a **secret** for values that are hidden in the logs. The three identifiers passed to `azure/login` are not passwords, but keeping them as secrets keeps them out of the logs of a public repository.

## How GitHub signs in to Azure without a password

To push to your registry, the workflow has to sign in to Azure. The old way was a password: create an account for the workflow, copy its password into a GitHub secret, and hope it never leaks. A password that lives in two places, never expires and works from anywhere is exactly what attackers look for. The modern way uses no stored password at all.

> 📘 **Definition: managed identity, federated credential and OIDC**
>
> - A **managed identity** is an identity in Azure for a program, not for a person. It can be given roles, like a user, but it has no password you could leak.
> - A **federated credential** on the identity says which outside system may sign in as it, and in which case: here, "GitHub Actions, in the repository `jsmith/smd-app`, on the branch `main`".
> - **OIDC** (*OpenID Connect*, a standard for proving who you are with signed tokens) is how GitHub proves it: each run of the workflow gets a short-lived token, signed by GitHub, that says which repository and branch it comes from. Azure checks the signature and the federated credential, and gives the workflow a session for a few minutes.

```text
GitHub Actions (repository jsmith/smd-app, branch main)
   │  1. asks GitHub for a signed token            (permissions: id-token: write)
   ▼
Azure: "is there a federated credential for this repository and branch?"
   │  2. yes: the workflow signs in as the identity ledger-github
   ▼
the identity's role (Contributor on rg-ledger) → 3. push to the registry, update the Container Apps
```

Nothing secret is stored on either side. A run of another repository, or of another branch, gets a token that matches no federated credential, and Azure refuses it. The **subject** of the federated credential, the text that names the repository and the branch, must match exactly what GitHub writes in its token. GitHub can write it in two forms: with names, `repo:jsmith/smd-app:ref:refs/heads/main`, or with the numeric identifiers of the owner and the repository, `repo:jsmith@1234567/smd-app@890123456:ref:refs/heads/main`. The lab registers both. If the subject doesn't match, `azure/login` fails with `No matching federated identity record found for presented assertion subject '…'`, and the message shows the subject GitHub sent.

The identity gets **Contributor on the resource group** `rg-ledger`: enough to push images to the registry in it and to update the Container Apps, but nothing outside the group. A smaller role, `AcrPush` on the registry only, would be enough to push; the deployment needs Contributor on the group.

## Running containers: Azure Container Apps

**Azure Container Apps** runs your images without you managing any server: you give it an image, the port the container listens on and its environment variables, and it starts the container, gives it a public HTTPS address, restarts it if it crashes, and starts more copies when requests grow. It is the PaaS (*platform as a service*) of the [kinds of cloud services](../12-cloud-registry/notes.md#what-you-rent-from-machines-to-services), and it is serverless: with **minimum replicas** set to 0, an app that gets no requests stops, and costs nothing until the next request wakes it up, a few seconds later.

> 📘 **Definition: environment, Container App, ingress and revision**
>
> - A **Container Apps environment** is the shared space where your apps run: one network, one place for their logs. The two apps of `ledger` live in one environment.
> - A **Container App** runs one image, as one or more **replicas** (copies of the container).
> - **Ingress** is how requests reach the app: *external* gives it a public address, `https://ledger-api.<random>.<region>.azurecontainerapps.io`, and forwards the requests to the **target port** of the container: 8000 for the API, 80 for nginx.
> - A **revision** is a snapshot of the app's settings and image. Every change of image or settings creates a new revision; the old ones stay, so you can go back.

Container Apps pulls its images from your private registry, so it has to sign in too. It doesn't use a password either: a second managed identity, `ledger-apps`, gets the role **AcrPull** on the registry, and each Container App uses it to pull. The identity of the workflow can change things; the identity of the apps can only read images.

## The database: Azure SQL Database, serverless

In Docker Compose, PostgreSQL was a container with a volume. In the cloud, the data is the one thing you can't lose, so it goes to a **managed service**, a database that Azure installs, updates and backs up for you. The managed PostgreSQL of Azure is a server that runs, and is billed, every hour, used or not. **Azure SQL Database** has a **serverless** tier, like the Container Apps: it **pauses** after a time without connections, wakes up with the next connection, and is billed only for the seconds it works. Each subscription can also have up to ten serverless databases inside a **free monthly amount**, which is far more than `ledger` uses. The price of that choice: in Azure the database is SQL Server, Microsoft's database, not PostgreSQL.

A database of Azure SQL lives in a **server**: not a machine you manage, but a name, an address, a sign-in and a firewall shared by its databases. The address is `<server>.database.windows.net`, and its **firewall** refuses every connection until you allow it. The rule "allow Azure services" (start and end address `0.0.0.0`) lets the Container Apps connect; your own IP address, added as another rule, lets you connect from your laptop to check the data. Connections are always encrypted.

The application itself doesn't change. SQLAlchemy reads the kind of database from the start of `DATABASE_URL` and uses the matching driver: `postgresql://` and `psycopg` in Compose, `mssql+pymssql://` and **`pymssql`** in Azure. The tables of `ledger` use only what both databases have (strings with a length, whole numbers, dates), so the same code creates them in both. The only addition is the driver, `uv add pymssql`, so that it is in the image:

```text
mssql+pymssql://ledger:<password>@ledger-sql-jsmith.database.windows.net/ledger
```

Running PostgreSQL on your laptop and SQL Server in the cloud is a trade-off. It is cheaper, and it works because `ledger` uses SQLAlchemy and plain tables; but the two databases differ in details (types, functions, error messages), so a query that works locally can still fail in the cloud. Teams that need the same database everywhere use it in both places, and pay for it.

When the database is paused, the first connection wakes it up, which takes up to a minute. If the API was asleep too, the first request of the day can be slow or fail once with `Database 'ledger' … is not currently available`; the next one works.

## Secrets in the cloud

`DATABASE_URL` contains the password of the database. It must not be in the image (anyone with the image could read it), in Git, or in the logs. A Container App keeps it as a **secret**: a value stored encrypted in the app's settings, which the portal and the CLI don't show by default. The environment variable then refers to the secret instead of holding the value:

```bash
az containerapp create ... \
  --secrets database-url="$DATABASE_URL" \
  --env-vars DATABASE_URL=secretref:database-url CORS_ORIGINS="$WEB_URL"
```

Variables that are not secret, such as the allowed origins of CORS (*cross-origin resource sharing*, the browser rule that decides which pages may call the API), are plain environment variables. For many secrets, or secrets shared by several apps, Azure has **Key Vault**, a store of secrets with its own permissions and history; for one database URL, the secret of the Container App is enough.

## Two addresses that point at each other

The page and the API now have different public addresses, so each one needs the other's:

| Container App | Setting | Value |
|---|---|---|
| `ledger-api` | `CORS_ORIGINS` | the address of the page, `https://ledger-web.<…>.azurecontainerapps.io` |
| `ledger-web` | `API_BASE` | the address of the API, followed by `/api` |

Both are set as environment variables of the apps, not in the code or the image: the same images that run in Compose with `localhost` run here with the Azure addresses. That is the [build once, configure per environment](../12-cloud-registry/notes.md#images-for-the-cloud-build-once-configure-per-environment) rule at work. Create the API first, read its address, create the page with `API_BASE`, read the page's address, and update `CORS_ORIGINS` of the API.

## The second half of delivery: deploying from the workflow

Once the two apps exist, deploying a new version is one command per app: `az containerapp update --image <registry>/ledger-api:<commit>` creates a new revision with the new image. A third job of the workflow, `deploy`, runs it after `images`, signed in as the same identity, and then calls the API until it answers, because the first request may have to wake the app up:

```yaml
  deploy:
    needs: images
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    env:
      REGISTRY: ${{ vars.ACR_NAME }}.azurecr.io
      RG: ${{ vars.RESOURCE_GROUP }}
    steps:
      - uses: azure/login@v3
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
      - name: Deploy the API
        run: az containerapp update --name ledger-api --resource-group $RG --image $REGISTRY/ledger-api:$GITHUB_SHA --output none
      - name: Deploy the web page
        run: az containerapp update --name ledger-web --resource-group $RG --image $REGISTRY/ledger-web:$GITHUB_SHA --output none
```

From now on, a merged pull request reaches the users without anyone typing a command: this is **continuous deployment**. Going back to an earlier version is the same command with the tag of an earlier commit.

## Cost and clean-up

Each resource of `ledger` and what it costs on a student subscription:

| Resource | Cost |
|---|---|
| Container Registry, Basic | about USD 5 a month, used or not |
| Azure SQL Database, serverless, free amount | nothing: up to ten databases per subscription inside the monthly free amount; it pauses when that amount runs out |
| Container Apps, minimum 0 replicas | nothing without requests; a monthly free amount of requests and compute covers a course |
| Log Analytics workspace of the environment | a few cents for the logs of a small app |
| Managed identities, resource group | nothing |

Check **Cost Management** after each lab. When you no longer need the application, `az group delete --name rg-ledger` deletes everything in the group, in one command.

## The cloud in your project

For the application of your group project, in your team's resource group:

1. **One identity** for the team's workflow, with a federated credential for the team repository and its branch `main`, and Contributor on the team's resource group only.
2. **The images built by GitHub Actions**, on every push to `main` after the checks, and tagged with the commit.
3. **One environment** with two Container Apps, the API and the web page, each with its public address, and minimum replicas 0.
4. **One Azure SQL server with one serverless database** (inside the free amount if the subscription has one left), with the firewall rule for Azure services, and the database URL as a secret of the API's Container App.
5. **A deploy job** that updates both apps after every push to `main`, and checks that the API answers.
6. **The commands in the README**, with the values in variables and no secret, and the monthly cost of each resource.

## Common mistakes

- **Tagging only with `latest`.** Nothing tells you which code is running, and there is no earlier image to go back to.
- **`azure/login` fails with "No matching federated identity record".** The subject of the federated credential doesn't match the repository or the branch: compare the subject in the message with `az identity federated-credential list`.
- **`azure/login` can't get a token.** The job has no `permissions: id-token: write`.
- **`AuthorizationFailed` right after giving a role.** Roles can take a few minutes to apply: wait, and run the job again.
- **The Container App can't pull its image** ("unauthorized" in its revision). The identity of the apps has no `AcrPull` on the registry, or the app was created without `--registry-identity`.
- **The API can't reach the database** (a timeout in its log). The firewall of the server has no rule for Azure services.
- **`No module named 'pymssql'`** in the log of the API. The image was built before the driver was added to `pyproject.toml`.
- **The first request fails with "not currently available".** The database was paused and is waking up: try again after a minute.
- **The page shows "failed to fetch".** `API_BASE` of the page doesn't point to the API, or `CORS_ORIGINS` of the API doesn't contain the exact address of the page, with `https://` and without a final `/`.
- **The password in a plain environment variable**, or in the README. Use `secretref:` and keep the value out of Git; if it leaked, change it.
- **The first request takes a few seconds.** That is the app waking up from zero replicas, not an error.

> ✅ **Key takeaways**
>
> - Tag images with the **commit** they were built from, so that you always know which code runs and can go back to any earlier version.
> - A workflow job with `needs`, `if` and `permissions` builds and pushes the images only for pushes to `main` and only after the checks pass. It signs in to Azure with **OIDC** as a **managed identity** with a **federated credential**: no password is stored anywhere.
> - **Azure Container Apps** runs the images of the API and the page in one environment, each with a public HTTPS address; with minimum replicas 0 they cost nothing without requests.
> - **Azure SQL Database, serverless**, is a managed database that pauses when idle and has a free monthly amount; its firewall must allow Azure services, the API needs the driver `pymssql`, and the database URL, with its password, is a **secret** of the Container App, never in the image or in Git.
> - The same images run with Compose and in Azure: only the environment variables change, and the page and the API each get the other's address.
> - A `deploy` job updates the Container Apps to the image of each new commit: every merged pull request reaches the users without anyone typing a command.

## Exercises

**1.** A classmate tags every image `ledger-api:latest` and runs `latest` in the cloud. On Monday they push a change that breaks the balances, and the image is built and pushed by the workflow. Explain two problems the tag causes, and what tagging with the commit changes.

<details>
<summary>✅ <b>Solution</b></summary>

First, nobody can tell which code is running: `latest` is Monday's image, Friday's, or one built by hand from a laptop. Second, going back is hard: Friday's image had the same tag, which now points to Monday's, so it has no name to run (it is still in the registry by its digest, if nobody deleted it). Tagged with the commit, each image has its own tag, linked to the code on GitHub: the broken one is `ledger-api:<Monday's commit>`, the good one is still `ledger-api:<Friday's commit>`, and going back means running that tag again.

</details>

**2.** Your identity `ledger-github` has a federated credential with the subject `repo:jsmith/smd-app:ref:refs/heads/main`. Will each of these runs be able to sign in to Azure? (a) The workflow on a push to `main` of `jsmith/smd-app`. (b) The workflow on a pull request from `feature/cloud` in the same repository. (c) A copy of the workflow in a classmate's fork, `asmith/smd-app`, on its `main`.

<details>
<summary>✅ <b>Solution</b></summary>

(a) Yes, if GitHub writes the subject with names. If it writes it with numeric identifiers, it fails with "No matching federated identity record": that is why the lab registers both forms. (b) No: the token of a pull request has another subject, which names the pull request, not `refs/heads/main`. That is what you want: code that isn't reviewed and merged can't push images. In the workflow, the `if` of the job `images` already skips pull requests. (c) No: the token says `asmith/smd-app`, and no federated credential matches it. Copying the workflow file gives the fork nothing, because nothing secret is in it.

</details>

**3.** Your workflow fails on the step "Build and push the image of the API" with `unauthorized: authentication required`, although `azure/login` succeeded. Give two possible causes, and how you would check each one.

<details>
<summary>✅ <b>Solution</b></summary>

(a) The step `az acr login` is missing, or names another registry: `azure/login` signs in to Azure, but Docker needs its own sign-in to the registry. Check that the step is there, with the same name as `vars.ACR_NAME`. (b) The identity has no role that allows a push to this registry, for example the role is on another resource group, or it was given minutes ago and is not active yet. Check with `az role assignment list --assignee <client id of the identity> --all --output table`, and run the job again a few minutes after giving the role. (c) A third cause: `vars.ACR_NAME` is empty or wrong, so the image is tagged with another login server; the log of the step shows the full name it pushed to.

</details>

**4.** After the deployment, the page of `ledger` loads, but the balances don't appear, and the browser's console shows an error that mentions CORS. What is wrong, and which setting of which Container App do you change?

<details>
<summary>✅ <b>Solution</b></summary>

The browser calls the API from the address of the page, and the API answers without allowing that origin: `CORS_ORIGINS` of the Container App `ledger-api` doesn't contain the exact address of the page. Read the page's address with `az containerapp show --name ledger-web --query properties.configuration.ingress.fqdn`, and set `CORS_ORIGINS=https://<that address>` on the API with `az containerapp update --set-env-vars`. The page itself is fine: its `API_BASE` already points to the API, or the error would be a failed request to the wrong address, not CORS.

</details>

**5.** A teammate suggests putting `DATABASE_URL` with the password in `compose.yaml` and in the `Dockerfile` of the API "so that it works everywhere". Explain what can go wrong, and where the password goes instead on a laptop and in Azure.

<details>
<summary>✅ <b>Solution</b></summary>

In the `Dockerfile`, the password is inside the image: anyone who can pull the image reads it, and it can't be changed without rebuilding. In `compose.yaml`, it is in Git, in the history forever, and public if the repository is. The same password would also be used in every environment, so a leak from a laptop opens the production database. On a laptop, the password goes in `.env`, which is in `.gitignore`, and `compose.yaml` refers to it with `${POSTGRES_PASSWORD}`. In Azure, it goes in a secret of the Container App, and `DATABASE_URL` refers to it with `secretref:database-url`. Each environment has its own password.

</details>

[← Back to the session](index.md) [Next: Lab →](lab.md)
