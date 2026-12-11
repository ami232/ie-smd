# Lab: the ledger in Azure

> ℹ️ **What you need first**
>
> The images of `ledger` in your registry, and the web page as an image that writes its `config.js` when it starts, merged into `main` (see [Lab: the images of the ledger in Azure](../12-cloud-registry/lab.md)). Your settings in `~/smd/azure.sh` (`LOCATION`, `RG`, `ACR`, `GH_REPO`), the GitHub CLI signed in, and the concepts of [Cloud deployment and secrets](notes.md): tags with the commit, the workflow jobs, managed identities and federated credentials, Container Apps, the managed database and secrets.

In this lab `ledger` goes live. GitHub Actions builds the two images on every push to `main` and pushes them to your registry, signed in to Azure without a password. Azure runs them as two Container Apps, with the data in a serverless Azure SQL database and its password as a secret. At the end, a third job of the workflow deploys every merged pull request by itself.

> ⚠️ **Type the commands one block at a time**
>
> Every command in this lab creates or changes something in your subscription. Run them one block at a time, read the answer, and check the "What you should see" box before the next block. Load your settings first in every new terminal: `source ~/smd/azure.sh`.

## 1. The database

`ledger` keeps its data in **Azure SQL Database**, in the tier **serverless**: it pauses when nobody uses it, and each subscription can have up to ten of them free every month. A database lives in a **server**, a name and a sign-in for its databases. Add two lines to `~/smd/azure.sh`: the name of the server, which must be unique in all of Azure, and the file where its password lives:

```bash
SQL_SERVER=ledger-sql-<your GitHub username, in lowercase>
DB_PASSWORD_FILE=~/smd/db-password
```

Generate a password into that file, readable only by you, and load both. Azure SQL asks for capitals, lowercase letters, digits and a symbol, and refuses a password that contains the user name (`ledger`); this one meets both rules:

```bash
source ~/smd/azure.sh
echo "Db-$(openssl rand -hex 12)" > "$DB_PASSWORD_FILE"
chmod 600 "$DB_PASSWORD_FILE"
```

Switch on the service of Azure SQL in your subscription, then create the server and allow connections from Azure services (the rule from `0.0.0.0` to `0.0.0.0`):

```bash
az provider register --namespace Microsoft.Sql --wait
az sql server create --resource-group "$RG" --name "$SQL_SERVER" --location "$LOCATION" \
  --admin-user ledger --admin-password "$(cat "$DB_PASSWORD_FILE")" --output none
az sql server firewall-rule create --resource-group "$RG" --server "$SQL_SERVER" \
  --name allow-azure --start-ip-address 0.0.0.0 --end-ip-address 0.0.0.0 --output none
```

Create the database `ledger` in it: serverless, inside the free monthly amount, and paused after an hour without connections:

```bash
az sql db create --resource-group "$RG" --server "$SQL_SERVER" --name ledger \
  --edition GeneralPurpose --family Gen5 --capacity 2 --compute-model Serverless \
  --use-free-limit --free-limit-exhaustion-behavior AutoPause --auto-pause-delay 60 \
  --query "{name:name, tier:currentSku.name, status:status, free:useFreeLimit}" --output table
```

<details>
<summary>✅ <b>What you should see</b></summary>

The server takes a minute or two, the database about one. The last command prints `ledger`, `GP_S_Gen5` (*S* for serverless), `Online` and `True`. If you get `RequestDisallowedByAzure` or a message that the region doesn't accept new servers, create the server in another region of your list (`--location`; keep `LOCATION` for the rest). If the free amount is refused because the subscription already has ten free databases, leave out the two `--free-limit` options: a serverless database that pauses costs little.

</details>

## 2. An identity for GitHub Actions

The workflow signs in to Azure as a managed identity of its own, which may only be used by your repository's branch `main`. Create the identity in your resource group, and keep its two identifiers in variables:

```bash
az identity create --resource-group "$RG" --name ledger-github --output none
CLIENT_ID=$(az identity show --resource-group "$RG" --name ledger-github --query clientId --output tsv)
PRINCIPAL_ID=$(az identity show --resource-group "$RG" --name ledger-github --query principalId --output tsv)
echo "$CLIENT_ID $PRINCIPAL_ID"
```

<details>
<summary>✅ <b>What you should see</b></summary>

Two identifiers of the form `1fb3b778-aa4c-…`. The client ID is what GitHub uses to name the identity; the principal ID is what roles are given to.

</details>

Give it the role **Contributor** on your resource group, and nothing else:

```bash
RG_ID=$(az group show --name "$RG" --query id --output tsv)
az role assignment create --assignee-object-id "$PRINCIPAL_ID" --assignee-principal-type ServicePrincipal \
  --role Contributor --scope "$RG_ID" --output none
```

Now the **federated credentials**: who may sign in as this identity. GitHub writes the repository in its token either by name or by numeric identifiers (see [How GitHub signs in to Azure](notes.md#how-github-signs-in-to-azure-without-a-password)), so register both subjects, for the branch `main` of your repository:

```bash
SUBJECT_NAMES="repo:${GH_REPO}:ref:refs/heads/main"
SUBJECT_IDS=$(gh api "repos/${GH_REPO}" --jq '"repo:\(.owner.login)@\(.owner.id)/\(.name)@\(.id):ref:refs/heads/main"')
echo "$SUBJECT_NAMES"
echo "$SUBJECT_IDS"
az identity federated-credential create --resource-group "$RG" --identity-name ledger-github \
  --name github-main-names --subject "$SUBJECT_NAMES" \
  --issuer https://token.actions.githubusercontent.com --audiences api://AzureADTokenExchange --output none
az identity federated-credential create --resource-group "$RG" --identity-name ledger-github \
  --name github-main-ids --subject "$SUBJECT_IDS" \
  --issuer https://token.actions.githubusercontent.com --audiences api://AzureADTokenExchange --output none
az identity federated-credential list --resource-group "$RG" --identity-name ledger-github --query "[].subject" --output tsv
```

<details>
<summary>✅ <b>What you should see</b></summary>

The two subjects, for example `repo:jsmith/smd-app:ref:refs/heads/main` and `repo:jsmith@1234567/smd-app@890123456:ref:refs/heads/main`, printed by the `echo` lines and listed again at the end. If the second `echo` prints nothing, `gh` is not signed in or `GH_REPO` is wrong: check `gh auth status` and `~/smd/azure.sh`.

</details>

## 3. The settings of the workflow on GitHub

The workflow needs five values: the three identifiers for `azure/login`, as **secrets**, and the names of the registry and of the resource group, as **variables**. Set them from the terminal with the GitHub CLI:

```bash
gh secret set AZURE_CLIENT_ID --repo "$GH_REPO" --body "$CLIENT_ID"
gh secret set AZURE_TENANT_ID --repo "$GH_REPO" --body "$(az account show --query tenantId --output tsv)"
gh secret set AZURE_SUBSCRIPTION_ID --repo "$GH_REPO" --body "$(az account show --query id --output tsv)"
gh variable set ACR_NAME --repo "$GH_REPO" --body "$ACR"
gh variable set RESOURCE_GROUP --repo "$GH_REPO" --body "$RG"
```

<details>
<summary>✅ <b>What you should see</b></summary>

`gh secret list --repo "$GH_REPO"` lists the three secrets, without their values, and `gh variable list --repo "$GH_REPO"` lists `ACR_NAME` and `RESOURCE_GROUP`. On GitHub: your repository → **Settings** → **Secrets and variables** → **Actions**.

</details>

## 4. The workflow builds and pushes the images

In `.github/workflows/ci.yml`, add a second job after `checks`, at the same indentation as `checks`:

```yaml
  # Builds the two images and pushes them to the registry, only on main and only if
  # the checks passed. Each image is tagged with the commit it was built from.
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
      # TODO: a last step, "Build and push the image of the web page", that builds the
      #       image of frontend/ as ledger-web, tagged with the commit, and pushes it.
```

**TODO, in `.github/workflows/ci.yml`:** write the last step, as the comment describes.

<details>
<summary>💡 <b>Hints</b></summary>

- Copy the step of the API, and change its name, the repository (`ledger-web`) and the folder Docker builds from.
- The last argument of `docker build` is the folder of the build: `.` for the API, `frontend` for the page, where its `Dockerfile` is.

</details>

In Azure, the API connects to SQL Server instead of PostgreSQL, and SQLAlchemy needs the driver for it in the image. On the same branch, add it to your project:

```bash
uv add pymssql
```

`psycopg` stays: Compose still runs PostgreSQL on your laptop. The code doesn't change, because SQLAlchemy chooses the driver from the start of `DATABASE_URL`: `postgresql://` in Compose, `mssql+pymssql://` in Azure.

Work on a branch `feature/images` from an up-to-date `main`. Commit `.github/workflows/ci.yml`, `pyproject.toml` and `uv.lock`, push the branch and open a pull request to `main`.

<details>
<summary>✅ <b>What you should see</b></summary>

In the pull request, the check `checks` runs and turns green. The job `images` doesn't appear, or appears as skipped: it only runs on pushes to `main`. Images are only built from code that has been reviewed and merged.

</details>

In the description of the pull request, say when the new job runs, and how it signs in to Azure. Merge it with **Create a merge commit**, bring your local `main` up to date and delete the branch. Then follow the run of the workflow on `main`, in the **Actions** tab or from the terminal.

<details>
<summary>💡 <b>Hint</b></summary>

`gh run watch` follows the latest run, job by job.

</details>

<details>
<summary>✅ <b>What you should see</b></summary>

The job `checks`, then `images`: signing in to Azure, `Login Succeeded` for the registry, and the two builds and pushes, which take a minute or two. Then list the tags of the two repositories of your registry:

```bash
az acr repository show-tags --name "$ACR" --repository ledger-web --output table
```

`ledger-api` has `manual` and the hash of the merge commit; `ledger-web` has the hash. It is the same hash as the last commit of `main` (`git log -1 --format=%H`).

If `azure/login` fails with `No matching federated identity record found for presented assertion subject '…'`, compare the subject in the message with your federated credentials (step 2), and add one with exactly that subject. If a push fails with `unauthorized` or `AuthorizationFailed`, the role of step 2 may not be active yet: wait five minutes and use **Re-run failed jobs**.

</details>

## 5. Where the apps run

Create the **environment** of the two Container Apps, and the identity they use to pull images, with the role `AcrPull` on your registry and nothing else:

```bash
az containerapp env create --name ledger-env --resource-group "$RG" --location "$LOCATION" --output none
az identity create --resource-group "$RG" --name ledger-apps --output none
APPS_ID=$(az identity show --resource-group "$RG" --name ledger-apps --query id --output tsv)
APPS_PRINCIPAL_ID=$(az identity show --resource-group "$RG" --name ledger-apps --query principalId --output tsv)
ACR_ID=$(az acr show --name "$ACR" --query id --output tsv)
az role assignment create --assignee-object-id "$APPS_PRINCIPAL_ID" --assignee-principal-type ServicePrincipal \
  --role AcrPull --scope "$ACR_ID" --output none
```

<details>
<summary>✅ <b>What you should see</b></summary>

The environment takes a minute or two. In the portal, `rg-ledger` now has the registry, the two identities, the SQL server and its database, the environment and a **Log Analytics workspace**, where the environment keeps the logs of the apps.

</details>

## 6. The API in the cloud

Read the tag of the latest image the workflow pushed, and build the database URL from the password file, without printing it:

```bash
TAG=$(az acr repository show-tags --name "$ACR" --repository ledger-api --orderby time_desc --top 1 --output tsv)
echo "$TAG"
DATABASE_URL="mssql+pymssql://ledger:$(cat "$DB_PASSWORD_FILE")@$SQL_SERVER.database.windows.net/ledger"
```

Create the Container App of the API: its image, the identity that pulls it, a public address on port 8000, zero replicas when idle, and the database URL as a secret:

```bash
az containerapp create --name ledger-api --resource-group "$RG" --environment ledger-env \
  --image "$ACR.azurecr.io/ledger-api:$TAG" \
  --registry-server "$ACR.azurecr.io" --registry-identity "$APPS_ID" \
  --ingress external --target-port 8000 --min-replicas 0 --max-replicas 1 --cpu 0.25 --memory 0.5Gi \
  --secrets database-url="$DATABASE_URL" \
  --env-vars DATABASE_URL=secretref:database-url \
  --output none
API_URL=https://$(az containerapp show --name ledger-api --resource-group "$RG" --query properties.configuration.ingress.fqdn --output tsv)
curl "$API_URL/api/accounts"
```

<details>
<summary>✅ <b>What you should see</b></summary>

`echo "$TAG"` prints a commit hash, the same as the last commit of your `main`. `curl` answers `[]`: an empty list of accounts from Azure SQL. The first time can take up to a minute, while the app starts and the database wakes up. In the portal, the app's **Revisions** shows one revision, and its **Secrets** shows `database-url` with the value hidden.

</details>

<details>
<summary>💡 <b>If curl doesn't answer</b></summary>

`az containerapp logs show --name ledger-api --resource-group "$RG"` shows the log of the container. `Database 'ledger' on server '…' is not currently available` means the database is waking up from a pause: wait a minute and try again. A timeout or `Cannot open server` means the firewall: check the rule with `az sql server firewall-rule list --resource-group "$RG" --server "$SQL_SERVER"`. `ModuleNotFoundError: No module named 'pymssql'` means the image was built before you added the driver: check that `pymssql` is in `pyproject.toml` on `main`, and that the tag is of a later commit. `unauthorized` when pulling the image means the role `AcrPull` isn't active yet: wait five minutes and run `az containerapp update --name ledger-api --resource-group "$RG" --image "$ACR.azurecr.io/ledger-api:$TAG"`.

</details>

## 7. The web page in the cloud

**TODO, in the terminal:** create the Container App `ledger-web` from the image `ledger-web` with the same tag, the same identity and environment, external ingress on port **80**, and the environment variable `API_BASE` set to the address of the API followed by `/api`. Then keep its address in `WEB_URL`.

<details>
<summary>💡 <b>Hints</b></summary>

- Copy the command of the API, and change the name, the image, the target port and the environment variables. The page has no secret.
- `API_BASE="$API_URL/api"`.
- `WEB_URL` is read like `API_URL`, from the app `ledger-web`.

</details>

Now the API has to allow the page's origin. Set `CORS_ORIGINS` on the API:

```bash
az containerapp update --name ledger-api --resource-group "$RG" --set-env-vars CORS_ORIGINS="$WEB_URL" --output none
echo "$WEB_URL"
```

<details>
<summary>✅ <b>What you should see</b></summary>

Open the address in the browser: the page of `ledger`, served by nginx in Azure, with empty balances. Add a transaction with the form: it appears, and `curl "$API_URL/api/accounts"` shows its account. `$WEB_URL/config.js` shows the address of the API that `write-config.sh` wrote. Send the address to a classmate: it works on their computer too.

</details>

## 8. Every merge deploys itself

In `.github/workflows/ci.yml`, on a branch `feature/deploy`, add a third job after `images`:

```yaml
  # Deploys the images of this commit to the two Container Apps, and checks that the API answers.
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
      - name: Sign in to Azure as the identity of the workflow
        uses: azure/login@v3
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
      - name: Deploy the API
        run: az containerapp update --name ledger-api --resource-group $RG --image $REGISTRY/ledger-api:$GITHUB_SHA --output none
      # TODO: a step "Deploy the web page" that does the same for the Container App ledger-web.
      - name: Check that the API answers
        run: |
          API_URL=https://$(az containerapp show --name ledger-api --resource-group $RG --query properties.configuration.ingress.fqdn --output tsv)
          # The first request may wake the API up: try for up to two minutes.
          for attempt in $(seq 1 12); do
            if curl --silent --fail --max-time 10 "$API_URL/api/accounts"; then
              echo
              echo "The API answers at $API_URL"
              exit 0
            fi
            echo "Attempt $attempt: no answer yet"
            sleep 10
          done
          echo "The API doesn't answer at $API_URL"
          exit 1
```

**TODO, in `.github/workflows/ci.yml`:** write the step "Deploy the web page", as the comment describes.

To see the deployment change something, also change a visible text of the page, for example its title in `frontend/index.html`. Commit, push, open a pull request, merge it with **Create a merge commit**, and follow the run.

<details>
<summary>✅ <b>What you should see</b></summary>

Three jobs in a row: `checks`, `images`, `deploy`. The last step prints the accounts and `The API answers at https://…`. Reload the page: it shows the new title. In the portal, each app has a second revision, with the image of the merge commit. From now on, every merged pull request reaches the cloud by itself.

</details>

## 9. The README and the cost

Delete the image `ledger-api:manual`: only the workflow pushes images now.

<details>
<summary>💡 <b>Hint</b></summary>

`az acr repository delete` with `--image ledger-api:manual`. It asks for confirmation.

</details>

In the section **Azure** of your `README.md`, add the commands of this lab, in order, with the values as variables and **never the password**: the database, the identity of the workflow and its federated credentials, the settings on GitHub, the environment, the identity of the apps, and the two Container Apps. Add the address of the page, and the cost of each resource (see [Cost and clean-up](notes.md#cost-and-clean-up)). Merge it through a pull request.

<details>
<summary>✅ <b>What you should see</b></summary>

Anyone with an Azure subscription can recreate your deployment from the README, with their own password. In **Cost Management**, the registry is the only resource that costs something: the database stays at zero inside its free monthly amount.

</details>

Keep everything running: the application is live at the address of the page.

[← Previous: Cloud deployment and secrets](notes.md) [Back to the session ↑](index.md)
