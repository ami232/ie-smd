# Lab: the images of the ledger in Azure

> ℹ️ **What you need first**
>
> Your repository `smd-app` with `ledger` in containers merged into `main` (see [Lab: the ledger in containers](../11-docker/lab.md)): the `Dockerfile` of the API, `compose.yaml` and the settings from environment variables. Docker working on your computer, and the GitHub CLI signed in (`gh auth status`). The concepts of [The cloud and container registries](notes.md): subscriptions, resource groups and regions, the Azure CLI, registries, repositories and tags.

In this lab you open your own space in Azure and put the images of `ledger` in it. You activate your Azure for Students subscription, create a resource group and a **container registry** with the Azure CLI, and push the image of the API to it by hand. Then you turn the web page into an image of its own, which writes its `config.js` when it starts, so that the same image works on your laptop and in the cloud.

Keep the resources you create: the application runs from them in Azure.

> ⚠️ **Type the commands one block at a time**
>
> Every command in this lab creates or changes something in your subscription. Run them one block at a time, read the answer, and check the "What you should see" box before the next block. If a command fails, fix it before you go on: the next ones depend on it.

## 1. Your Azure for Students subscription

If you don't have it yet, activate **Azure for Students** at [azure.microsoft.com/free/students](https://azure.microsoft.com/free/students) with your IE account. It needs no credit card. When it is active, open the [Azure portal](https://portal.azure.com), and check under **Subscriptions** that you have one called *Azure for Students*.

<details>
<summary>ℹ️ <b>I already have Azure for Students from another course</b></summary>

Use the same subscription if it still has credit: the portal shows it under **Subscriptions** → *Azure for Students* → **Overview**. Your allowed regions are the same as before.

</details>

Install the Azure CLI on your computer if `az version` doesn't work.

<details>
<summary>💡 <b>Hint</b></summary>

On macOS, `brew install azure-cli`. On Ubuntu or Debian (your VM on Windows), Microsoft's script: `curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash`. Then `az version` prints the version.

</details>

Sign in, list the subscriptions your account can use, and make *Azure for Students* the default one.

<details>
<summary>💡 <b>Hint</b></summary>

`az login` opens the browser. Then `az account list --output table`, and `az account set --subscription "Azure for Students"`. `az account show --output table` confirms which one is selected.

</details>

<details>
<summary>✅ <b>What you should see</b></summary>

`az account show` names *Azure for Students*, with `IsDefault` true. If your account sees other subscriptions, for example the one of your group project, they are listed too: from now on, every command works on *Azure for Students*, because it is the default.

</details>

## 2. Your region and your variables

Azure for Students lets you create resources only in a few regions, and the list is not the same for everyone. Read yours:

```bash
az policy assignment list \
  --query "[?displayName=='Allowed resource deployment regions'].parameters.listOfAllowedLocations.value[]" \
  --output tsv
```

<details>
<summary>✅ <b>What you should see</b></summary>

Five regions, one per line, such as `francecentral`, `spaincentral`, `switzerlandnorth`, `austriaeast` and `germanywestcentral`. Your list may differ from your neighbour's: use your own.

</details>

Now write the values that are yours in one place. Create the file `~/smd/azure.sh`, **outside** your repository, with this content, and replace the values in angle brackets:

```bash
# My Azure settings for the ledger labs. Load them in every new terminal: source ~/smd/azure.sh
LOCATION=<one region from your list, e.g. francecentral>
RG=rg-ledger
ACR=ledger<your GitHub username, in lowercase, without hyphens or other symbols>
GH_REPO=<your GitHub username>/smd-app
```

The name of the registry becomes its address, `<name>.azurecr.io`: it must be unique in all of Azure and contain only lowercase letters and digits, between 5 and 50 of them. Load the file, and check that the name of your registry is free:

```bash
source ~/smd/azure.sh
az acr check-name --name "$ACR" --output table
```

<details>
<summary>✅ <b>What you should see</b></summary>

`NameAvailable` is `True`. If it says `False`, someone already has that name: add a digit or two to `ACR` in `~/smd/azure.sh`, load it again with `source`, and check again.

</details>

Every command from here on uses these variables. **When you open a new terminal, run `source ~/smd/azure.sh` first.** Nothing in this file is secret, but it is yours: it never goes into the repository.

## 3. A resource group and a registry

Register the resource providers that `ledger` needs in Azure: the registry, Container Apps, their logs, PostgreSQL and managed identities. You do this once per subscription, and it takes a few minutes, so start it now:

```bash
for p in Microsoft.ContainerRegistry Microsoft.App Microsoft.OperationalInsights Microsoft.DBforPostgreSQL Microsoft.ManagedIdentity; do
  az provider register --namespace "$p"
done
```

While Azure registers them, create the resource group of `ledger` in your region.

<details>
<summary>💡 <b>Hint</b></summary>

`az group create` with `--name "$RG"` and `--location "$LOCATION"`. Add `--output table` for an answer you can read.

</details>

<details>
<summary>✅ <b>What you should see</b></summary>

A table with `rg-ledger`, your region and `Succeeded`. Azure creates a resource group in any region: the list of your subscription applies to the resources inside it, so a wrong region shows up in the next command.

</details>

Check the provider of the registry:

```bash
az provider show --namespace Microsoft.ContainerRegistry --query registrationState --output tsv
```

When it says `Registered`, create the registry, in the tier **Basic**:

```bash
az acr create --resource-group "$RG" --name "$ACR" --sku Basic --output table
```

<details>
<summary>✅ <b>What you should see</b></summary>

After a few seconds, a table with the name of your registry, `Basic`, and the **login server**, `<your registry>.azurecr.io`. In the portal, open the resource group `rg-ledger`: the registry is in it.

If you get `RequestDisallowedByAzure`, your resource group is in a region that is not in your list, and the registry is created in the region of its group. Delete the group with `az group delete --name "$RG"`, correct `LOCATION`, load the file again, and create the group and the registry again.

</details>

## 4. Push the image of the API by hand

Before a workflow does it, push one image yourself, to see each step. Sign Docker in to your registry:

```bash
az acr login --name "$ACR"
```

<details>
<summary>✅ <b>What you should see</b></summary>

`Login Succeeded`. Docker can now push to `<your registry>.azurecr.io` for the next three hours.

</details>

In your repository, `~/smd/smd-app`, on an up-to-date `main`, build the image of the API for `linux/amd64`, with its **full name**: the login server, the repository `ledger-api`, and the tag `manual`. Then push it.

<details>
<summary>💡 <b>Hints</b></summary>

- The same `docker build --platform linux/amd64` as in the containers lab, with `-t "$ACR.azurecr.io/ledger-api:manual"`, and `.` at the end.
- `docker push` with the same full name.

</details>

<details>
<summary>✅ <b>What you should see</b></summary>

The build is quick if the layers are in your cache from the containers lab. The push lists the layers with `Pushed`, and ends with `manual: digest: sha256:…`. On an Apple Silicon Mac, the build is slower, because it runs under emulation: that is one reason why teams build their images in CI, on `amd64` machines.

</details>

List the repositories of your registry and the tags of `ledger-api`.

<details>
<summary>💡 <b>Hint</b></summary>

`az acr repository list --name "$ACR" --output table`, then `az acr repository show-tags` with `--repository ledger-api`.

</details>

<details>
<summary>✅ <b>What you should see</b></summary>

The repository `ledger-api`, with the tag `manual`. In the portal: your registry → **Repositories** → `ledger-api`, with the tag and its digest.

</details>

## 5. Start a branch

Back in your repository, bring `main` up to date with GitHub, check that the working tree is clean, and create a branch called `feature/registry` for this lab.

<details>
<summary>ℹ️ <b>My ledger isn't in containers yet</b></summary>

Steps 1 to 3 only need Azure: do them now. Steps 4 to 7 need the `Dockerfile` and `compose.yaml` of [Lab: the ledger in containers](../11-docker/lab.md): finish that lab first, then come back to step 4.

</details>

## 6. An image for the web page

The page becomes an image of nginx with its files inside, and a script that writes `config.js` from the environment variable `API_BASE` when the container starts (see [Images for the cloud](notes.md#images-for-the-cloud-build-once-configure-per-environment)). In the folder `frontend/`, create the file `write-config.sh`:

```sh
#!/bin/sh
# Runs when the container starts, before nginx: writes config.js with the address
# of the API from the environment variable API_BASE, so that the same image works
# on your laptop and in the cloud. Without API_BASE, config.js stays as it is.
set -eu
if [ -n "${API_BASE:-}" ]; then
    echo "const API_BASE = \"$API_BASE\";" > /usr/share/nginx/html/config.js
    echo "write-config.sh: API_BASE is $API_BASE"
fi
```

and next to it, `frontend/Dockerfile`:

```dockerfile
# The image of the web page: nginx serving the files of frontend/.
FROM nginx:1.29-alpine

# The page. config.js is the default for development; the container rewrites it when it starts.
COPY index.html app.js style.css config.js /usr/share/nginx/html/

# nginx runs every script in /docker-entrypoint.d/ before it starts.
COPY --chmod=755 write-config.sh /docker-entrypoint.d/40-write-config.sh
```

If your page has other files, for example a second stylesheet or an image, add them to the `COPY` line.

In `compose.yaml`, the service `web` stops mounting the folder and builds this image instead. Replace the lines `image:` and `volumes:` of `web` (keep its `ports` and `depends_on`) with:

```yaml
    build: ./frontend
    environment:
      API_BASE: http://localhost:8000/api
```

Start the whole application, as in the containers lab, and open the page.

<details>
<summary>💡 <b>Hint</b></summary>

`docker compose up --build` in your first terminal, then `http://localhost:8080` in the browser. Your `.env` from the containers lab is still there.

</details>

<details>
<summary>✅ <b>What you should see</b></summary>

Compose builds two images now, `api` and `web`. Among the logs of `web`: `write-config.sh: API_BASE is http://localhost:8000/api`, then nginx starting. The page works as before, with your data in PostgreSQL. `http://localhost:8080/config.js` shows the line the script wrote. `http://localhost:8080/Dockerfile` answers `404 Not Found`: only the four files of the page are served.

</details>

Stop Compose, and run the image of the page alone, with another value of `API_BASE`, to see that the setting really comes from the container:

```bash
docker compose build web
docker run --rm -p 8081:80 -e API_BASE=https://example.com/api smd-app-web
```

<details>
<summary>💡 <b>Hint</b></summary>

Compose names the image after the folder of the project and the service. If `smd-app-web` doesn't exist, `docker image ls` shows the name it used.

</details>

<details>
<summary>✅ <b>What you should see</b></summary>

In another terminal, `curl http://localhost:8081/config.js` prints `const API_BASE = "https://example.com/api";`. The same image, with another environment, points to another API. Stop it with <kbd>Ctrl</kbd>+<kbd>C</kbd>.

</details>

## 7. Commit and merge

Check that the tests and Ruff still pass, and commit your work on `feature/registry`: `frontend/Dockerfile`, `frontend/write-config.sh` and `compose.yaml`. Push the branch and open a pull request to `main`.

<details>
<summary>✅ <b>What you should see</b></summary>

In the pull request, the check `checks` of your CI workflow runs and turns green: nothing in Python changed.

</details>

In the description of the pull request, say what the image of the page does when it starts, and why. Merge it with **Create a merge commit**, bring your local `main` up to date and delete the branch.

## 8. Your commands in the README

In the `README.md` of your repository, add a section **Azure** with the commands that created your resources, in order, from step 3 to step 4: the providers, the resource group, the registry, and the sign-in and push of the image. Write the values as variables (`"$RG"`, `"$ACR"`), not your own values, and say that they come from `~/smd/azure.sh`. Commit it on a branch, and merge it through a pull request.

Check what you have spent so far: in the portal, **Cost Management** → **Cost analysis**, with the scope of your *Azure for Students* subscription.

<details>
<summary>✅ <b>What you should see</b></summary>

A few cents, or nothing yet: costs appear with a delay of up to a day. The registry costs about USD 0.17 a day, used or not; the resource group costs nothing.

</details>

Keep the resource group, the registry and the image `ledger-api:manual`: the application runs from them in Azure.

[← Previous: The cloud and container registries](notes.md) [Back to the session ↑](index.md)
