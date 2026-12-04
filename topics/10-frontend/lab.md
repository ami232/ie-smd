# Lab: a web page for the ledger

> ℹ️ **What you need first**
>
> Your repository `smd-app` with the web API (*application programming interface*) of `ledger` and its tests (see [Lab: tests and CI for the ledger](../09-testing/lab.md)) merged into `main`: the endpoints under `/api`, with their `400`, `404` and `422`, the folder `tests/` and the CI (*continuous integration*) workflow. The concepts of [Frontend fundamentals and API consumption](notes.md): HTML (*HyperText Markup Language*), the DOM (*Document Object Model*), `fetch` with `async` and `await`, forms, the API's errors, the same-origin policy and CORS (*Cross-Origin Resource Sharing*).

In this lab `ledger` gets a **web page**: a small dashboard with the balances, the list of transactions, a form to record a transaction and a button to delete one. The page lives in a new folder, `frontend/`, next to `src/`, with plain HTML, CSS (*Cascading Style Sheets*) and JavaScript: no framework and nothing to install. Its JavaScript talks to the API you already have, which only needs one change, CORS, and a test for it. The code is on this page, except for three places marked `// TODO`: showing the balances, sending the form, and showing the API's errors.

You need **three terminals** in this lab: one for the API, one for the server of the page, and one for `curl`, Git and the tests.

## 1. Start a branch and the API

In your repository, `~/smd/smd-app`, bring `main` up to date with GitHub, check that the working tree is clean, and create a branch called `feature/frontend` for this lab.

<details>
<summary>ℹ️ <b>My ledger has no tests yet</b></summary>

Copy the files of the tag **`ledger-tests`** of [github.com/ami232/ie-smd-ledger](https://github.com/ami232/ie-smd-ledger) into your repository (switch to the tag, **Code → Download ZIP**): `pyproject.toml`, `uv.lock`, and the folders `src/`, `tests/` and `.github/`. Commit them on `main` with a message that says where they come from, push, and then start this step. Checkpoint 3 checks your own API and tests, so finish them too if you can.

</details>

Then start from a database with only the transactions of the CSV (*comma-separated values*) file, so that the numbers on this page are the same as yours: delete `ledger.db` and import the CSV file again. In your first terminal, start the API.

<details>
<summary>💡 <b>Hint</b></summary>

`rm`, then `uv run ledger ...` to import. The API starts with `uv run fastapi dev ...` and the path of `api.py`.

</details>

<details>
<summary>✅ <b>What you should see</b></summary>

`Imported 56 transactions from data/transactions.csv`, and the server running at `http://127.0.0.1:8000`. Leave it running for the whole lab.

</details>

## 2. The page

Create a folder `frontend` at the root of the repository, next to `src`, and in it a file `index.html` with this code:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>ledger</title>
  <link rel="icon" href="data:,">
  <link rel="stylesheet" href="style.css">
  <script src="config.js" defer></script>
  <script src="app.js" defer></script>
</head>
<body>
  <h1>ledger</h1>
  <p id="message"></p>

  <section>
    <h2>Balances</h2>
    <ul id="accounts"></ul>
  </section>

  <section>
    <h2>New transaction</h2>
    <form id="new-transaction">
      <label>Date <input name="date" type="date" required></label>
      <label>Account <input name="account" required></label>
      <label>Description <input name="description" required></label>
      <label>Category <input name="category" required></label>
      <label>Amount <input name="amount" placeholder="-12.50" required></label>
      <button type="submit">Add</button>
    </form>
  </section>

  <section>
    <h2>Transactions</h2>
    <table id="transactions">
      <thead>
        <tr>
          <th>Id</th>
          <th>Date</th>
          <th>Account</th>
          <th>Description</th>
          <th>Category</th>
          <th class="amount">Amount</th>
          <th></th>
        </tr>
      </thead>
      <tbody></tbody>
    </table>
  </section>
</body>
</html>
```

- The page has three sections, all empty: the JavaScript fills the list `#accounts` and the body of the table `#transactions`, and writes in the paragraph `#message`.
- The `name` of each field of the form is the name of a field of `NewTransaction` in `api.py`.
- The amount is a text field, not a number field: amounts travel as strings.
- `<link rel="icon" href="data:,">` says that the page has no icon, so the browser doesn't ask for one.

In `frontend`, create `config.js`, with the address of the API:

```javascript
// Where the API is. The only line to change when the API moves.
const API_BASE = "http://localhost:8000/api";
```

And `style.css`, so that the page is easier to read:

```css
body {
  font-family: system-ui, sans-serif;
  max-width: 60rem;
  margin: 2rem auto;
  padding: 0 1rem;
}

form {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem 1rem;
  align-items: end;
}

label {
  display: flex;
  flex-direction: column;
  font-size: 0.9rem;
}

table {
  border-collapse: collapse;
  width: 100%;
}

th,
td {
  border-bottom: 1px solid #ddd;
  padding: 0.3rem 0.5rem;
  text-align: left;
}

.amount {
  text-align: right;
}

.error {
  color: #b00020;
}

.ok {
  color: #1b5e20;
}
```

In your second terminal, in the repository, serve the folder `frontend` on the port `5500`:

```bash
uv run python -m http.server 5500 --directory frontend
```

Open [http://localhost:5500](http://localhost:5500) in your browser (in the browser of your virtual machine, if you work in one).

<details>
<summary>✅ <b>What you should see</b></summary>

The heading **ledger**, the headings of the three sections, the form and the header of the table, with no data. In the terminal of the page's server, one line per file the browser asked for: `"GET / HTTP/1.1" 200`, `"GET /style.css HTTP/1.1" 200`, `"GET /config.js HTTP/1.1" 200`, and `code 404, message File not found` for `/app.js`, which doesn't exist yet. Leave this server running too.

</details>

## 3. The JavaScript

In `frontend`, create `app.js` with this code:

```javascript
// The dashboard: asks the API for data and shows it on the page.
// API_BASE comes from config.js, which index.html loads first.

const message = document.querySelector("#message");
const accountsList = document.querySelector("#accounts");
const transactionsBody = document.querySelector("#transactions tbody");
const form = document.querySelector("#new-transaction");

// Sends one request to the API and returns the JSON of its answer.
// Throws an Error with a message for the user if there is no answer, or if
// the answer has an error status (4xx or 5xx).
async function callApi(path, options = {}) {
  let response;
  try {
    response = await fetch(API_BASE + path, options);
  } catch {
    throw new Error(`No answer from the API at ${API_BASE}: see the browser console`);
  }
  if (!response.ok) {
    throw new Error(await errorMessage(response));
  }
  if (response.status === 204) {
    return null; // 204 No Content: there is no body to read
  }
  return response.json();
}

// The message for an answer with an error status.
async function errorMessage(response) {
  const status = `${response.status} ${response.statusText}`;
  if (!response.headers.get("content-type")?.includes("application/json")) {
    return status; // no JSON body, for example a 500 error
  }
  const body = await response.json();
  // TODO 3: add the reason, which FastAPI puts in body.detail, after the status.
  //         For a 400 or a 404, body.detail is a string. For a 422, it is a list
  //         of problems, each with the field in loc and the message in msg.
  return status;
}

// Shows a message above the dashboard; kind is "ok" or "error" (see style.css).
function showMessage(text, kind) {
  message.textContent = text;
  message.className = kind;
}

async function loadAccounts() {
  const accounts = await callApi("/accounts");
  accountsList.replaceChildren(); // empty the list
  for (const account of accounts) {
    // TODO 1: add to accountsList an item <li> with the name and the balance
    //         of the account, such as "checking: 3349.10".
  }
}

async function loadTransactions() {
  const transactions = await callApi("/transactions");
  transactionsBody.replaceChildren(); // empty the table
  for (const t of transactions.reverse()) {
    const row = document.createElement("tr");
    for (const value of [t.id, t.date, t.account, t.description, t.category, t.amount]) {
      const cell = document.createElement("td");
      cell.textContent = value;
      row.append(cell);
    }
    row.lastElementChild.className = "amount";

    const button = document.createElement("button");
    button.textContent = "Delete";
    button.addEventListener("click", () => deleteTransaction(t.id));
    const cell = document.createElement("td");
    cell.append(button);
    row.append(cell);

    transactionsBody.append(row);
  }
}

async function refresh() {
  try {
    await loadAccounts();
    await loadTransactions();
  } catch (error) {
    showMessage(error.message, "error");
  }
}

async function deleteTransaction(id) {
  try {
    await callApi(`/transactions/${id}`, { method: "DELETE" });
    showMessage(`Deleted transaction ${id}`, "ok");
    await refresh();
  } catch (error) {
    showMessage(error.message, "error");
  }
}

form.addEventListener("submit", async (event) => {
  event.preventDefault(); // stay on this page: the code below sends the data
  const transaction = Object.fromEntries(new FormData(form));
  try {
    // TODO 2: send `transaction` to the API with callApi: a POST request to
    //         /transactions, with the header Content-Type: application/json and
    //         the body JSON.stringify(transaction). Keep the answer in `created`.
    throw new Error("TODO 2: not written yet");
    showMessage(`Added transaction ${created.id}`, "ok");
    form.reset();
    await refresh();
  } catch (error) {
    showMessage(error.message, "error");
  }
});

refresh();
```

Read it from the top:

- **`callApi`** sends every request of the page. It throws an `Error` when there is no answer and when the status is not `2xx`, because `fetch` itself doesn't fail on a `4xx` (see [`fetch` doesn't fail on `4xx`](notes.md#fetch-doesnt-fail-on-4xx)). **`errorMessage`** builds the message of that error.
- **`loadAccounts`** and **`loadTransactions`** ask the API for data, empty their part of the page and fill it again, with `textContent`. The transactions are shown newest first (`reverse`), each with a button that calls **`deleteTransaction`**.
- **`refresh`** loads both, and shows the message of any error. The last line calls it once, when the page opens.
- The **`submit`** handler of the form stops the browser from sending the form itself, collects its fields into an object, and (TODO 2) sends it to the API.
- `throw new Error("TODO 2: ...")` marks the TODO, as `pytest.fail` did in the tests: the rest of the block doesn't run until you replace it.

Reload the page.

<details>
<summary>✅ <b>What you should see</b></summary>

The message, in red: `No answer from the API at http://localhost:8000/api: see the browser console`, and no data. Yet in the API's terminal, a line `"GET /api/accounts HTTP/1.1" 200 OK`: the API answered.

</details>

Open the developer tools (<kbd>F12</kbd>) and look at the **Console** tab.

<details>
<summary>✅ <b>What you should see</b></summary>

```text
Access to fetch at 'http://localhost:8000/api/accounts' from origin 'http://localhost:5500'
has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on
the requested resource.
```

The wording depends on the browser; Firefox starts with `Cross-Origin Request Blocked`. The page and the API have different origins (port `5500` and port `8000`). The browser received the answer, and refused to give it to `app.js` because the API didn't say that it allows this origin (see [The same-origin policy](notes.md#the-same-origin-policy)).

</details>

See it from the API's side. In your third terminal, send the same request that the browser sent, with its header `Origin`:

```bash
curl -i -H "Origin: http://localhost:5500" http://localhost:8000/api/accounts
```

<details>
<summary>✅ <b>What you should see</b></summary>

`HTTP/1.1 200 OK`, the headers and the balances, and no header `access-control-allow-origin`. `curl` shows you the answer because it doesn't apply the same-origin policy: only browsers do.

</details>

## 4. CORS in the API

In `src/ledger/api.py`, add the import of the middleware with the other imports from `fastapi`:

```python
from fastapi.middleware.cors import CORSMiddleware
```

And, right after the line `app = FastAPI(...)`, the list of allowed origins and the middleware:

```python
# The origins of the web pages that may call this API from a browser.
CORS_ORIGINS = ["http://localhost:5500", "http://127.0.0.1:5500"]

app.add_middleware(
    CORSMiddleware,
    allow_origins=CORS_ORIGINS,
    allow_methods=["GET", "POST", "DELETE"],
    allow_headers=["Content-Type"],
)
```

- `CORS_ORIGINS` lists the two addresses of the page on your computer: `localhost` and `127.0.0.1` are different origins.
- `allow_methods` lists the methods the page uses; without it, only `GET` is allowed. `allow_headers` allows the header that says the body is JSON (*JavaScript Object Notation*).

Save the file (the API restarts by itself), and send the `curl` request of step 3 again.

<details>
<summary>✅ <b>What you should see</b></summary>

The same answer, now with two more headers: `access-control-allow-origin: http://localhost:5500` and `vary: Origin`.

</details>

Reload the page.

<details>
<summary>✅ <b>What you should see</b></summary>

No message, and the table with the 56 transactions, the newest first: `56`, `2026-03-28`, `savings`, `Interest`. The list of balances is still empty: that is TODO 1.

</details>

## 5. The balances

**TODO 1, in `app.js`:** in `loadAccounts`, add to `accountsList` one item `<li>` for each account, with its name and balance, as the comment describes.

<details>
<summary>💡 <b>Hints</b></summary>

- `loadTransactions` does the same with its cells: create an element, set its `textContent`, append it.
- `document.createElement("li")` creates an item.
- A template literal builds the text: `` `${account.name}: ${account.balance}` ``, between backticks.

</details>

Save the file and reload the page.

<details>
<summary>✅ <b>What you should see</b></summary>

`checking: 3349.10` and `savings: 906.00`, the same balances as `uv run ledger balance`. If the page doesn't change, the browser may be using an old copy of `app.js`: reload with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd> (<kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd> on macOS). If the list is still empty, look at the console: a mistake in JavaScript is reported there, with the file and the line.

</details>

## 6. Send the form

Fill in the form with a lunch: date `2026-03-31`, account `checking`, description `Lunch with a client`, category `restaurants`, amount `-12.50`, and click **Add**.

<details>
<summary>✅ <b>What you should see</b></summary>

The message `TODO 2: not written yet`, in red. The form keeps its values.

</details>

**TODO 2, in `app.js`:** in the `submit` handler, replace the line `throw new Error(...)` with a call to `callApi` that sends `transaction` as a `POST` request to `/transactions`, as the comment describes.

<details>
<summary>💡 <b>Hints</b></summary>

- `callApi` passes its second argument to `fetch`: an object with the keys `method`, `headers` and `body` (see [Forms that send data](notes.md#forms-that-send-data)).
- `headers` is an object too: `{ "Content-Type": "application/json" }`.
- `callApi` is `async`: `const created = await callApi(...)`.

</details>

Save, reload the page, and send the same lunch.

<details>
<summary>✅ <b>What you should see</b></summary>

`Added transaction 57` in green, the form empty, the lunch at the top of the table, and `checking: 3336.60`. In the **Network** tab of the developer tools, two requests to `transactions` for one click: the preflight, `OPTIONS`, with status `200`, and the `POST`, with status `201`. Click the `POST` to see the body it sent and the JSON of the answer.

</details>

## 7. Show the API's errors

Send the lunch again, with the account `credit`, which doesn't exist.

<details>
<summary>✅ <b>What you should see</b></summary>

`400 Bad Request` in red. The API explained why in its JSON, `{"detail": "there is no account called 'credit'"}` (you can read it in the **Network** tab, under **Response**), but the page doesn't show it.

</details>

**TODO 3, in `app.js`:** in `errorMessage`, add the reason of `body.detail` after the status, as the comment describes: the string for a `400` or a `404`, and the field and message of each problem for a `422`.

<details>
<summary>💡 <b>Hints</b></summary>

- `typeof body.detail === "string"` is true for a `400` or a `404`: then return the status and the detail together, with a template literal, as `status` is built.
- For a `422`, each problem `p` of the list has its field in `p.loc.at(-1)` (the last element of `loc`) and its explanation in `p.msg` (see [Showing errors to the user](notes.md#showing-errors-to-the-user)).
- `list.map((p) => ...)` builds an array with one text per problem, like a list comprehension, and `.join("; ")` joins it into one string.

</details>

Save, reload, and send three lunches that the API refuses: with the account `credit`, with the amount `abc`, and with the amount `-1.005`.

<details>
<summary>✅ <b>What you should see</b></summary>

- `400 Bad Request: there is no account called 'credit'`
- `422 Unprocessable Content: amount: Input should be a valid decimal`
- `400 Bad Request: -1.005 has more than two decimals`

The rules and the messages are the API's, the same as for `curl` and the command line: the page only shows them.

</details>

Last, a `404`. Open the page in a second tab. Delete the lunch, transaction `57`, in the first tab; then, in the second tab, which still shows it, delete it again.

<details>
<summary>✅ <b>What you should see</b></summary>

`Deleted transaction 57` in the first tab, and the balance of `checking` back to `3349.10`. In the second tab, `404 Not Found: there is no transaction 57`: the page showed old data, and the API, which holds the truth, refused.

</details>

## 8. Test the CORS header

CORS is part of the API's contract with its page: if a change removes it, the page stops working, and no test of the endpoints would notice. At the end of `tests/test_api.py`, add these tests:

```python
FRONTEND = "http://localhost:5500"


def test_cors_allows_the_frontend(client):
    response = client.get("/api/accounts", headers={"Origin": FRONTEND})

    assert response.status_code == 200
    assert response.headers["access-control-allow-origin"] == FRONTEND


def test_cors_ignores_other_origins(client):
    response = client.get("/api/accounts", headers={"Origin": "https://example.com"})

    assert response.status_code == 200
    assert "access-control-allow-origin" not in response.headers


def test_cors_preflight_of_a_post(client):
    response = client.options(
        "/api/transactions",
        headers={
            "Origin": FRONTEND,
            "Access-Control-Request-Method": "POST",
            "Access-Control-Request-Headers": "content-type",
        },
    )

    assert response.status_code == 200
    assert response.headers["access-control-allow-origin"] == FRONTEND
    assert "POST" in response.headers["access-control-allow-methods"]
```

- The tests send the headers a browser sends: `Origin`, and for the preflight, the method and the headers of the request it asks permission for.
- An origin that is not allowed still gets its `200`: the API answers, and it is the missing header that makes the browser block the answer.

Run the tests, and check Ruff.

<details>
<summary>💡 <b>Hint</b></summary>

`uv run pytest`, then `uv run ruff check` and `uv run ruff format --check`.

</details>

<details>
<summary>✅ <b>What you should see</b></summary>

All the tests pass, three more than before, and Ruff passes.

</details>

Stop both servers with <kbd>Ctrl</kbd>+<kbd>C</kbd> in their terminals.

## 9. Commit and merge

Check that no `TODO` is left in `frontend` and in `src/ledger`.

<details>
<summary>💡 <b>Hint</b></summary>

`grep -rn "TODO" ...` with the two folders.

</details>

<details>
<summary>✅ <b>What you should see</b></summary>

`grep` prints nothing.

</details>

Commit your work on `feature/frontend` and push the branch. The commit has the folder `frontend` with its four files, `api.py` and `tests/test_api.py`; check that `ledger.db` is **not** in it.

On GitHub, open a pull request from `feature/frontend` to `main`. In the description, say what the page shows and does, how to run it (the two servers, and the address to open), and which origins the API allows. Wait for the CI check to turn green, merge it with **Create a merge commit**, then bring your local `main` up to date and delete the branch.

## What checkpoint 4 checks from this lab

This page is the first half of **checkpoint 4** (frontend and containers). There is no tag yet: checkpoint 4 also includes running the API and the page in containers. From this lab, it checks:

- [ ] a folder `frontend/` with `index.html`, `app.js`, `style.css` and `config.js`, and the API's address only in `config.js`, as `API_BASE`;
- [ ] the balances shown by the page (TODO 1);
- [ ] the form recording a transaction with a `POST` (TODO 2), and the delete button;
- [ ] the API's errors shown to the user with their `detail`, for `400`, `404` and `422` (TODO 3);
- [ ] data put into the page with `textContent`, not `innerHTML`, and amounts kept as strings;
- [ ] `CORSMiddleware` in `api.py` with an explicit list of origins, and the three CORS tests in `tests/test_api.py`;
- [ ] `uv run pytest` and `uv run ruff check` passing, and no `TODO` left;
- [ ] a merged pull request from `feature/frontend`, with a description and a green check, merged with a merge commit.

[← Previous: Frontend fundamentals and API consumption](notes.md) [Back to the session ↑](index.md)
