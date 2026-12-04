# Frontend fundamentals and API consumption

> ℹ️ **What you need first**
>
> `ledger` with a web API (*application programming interface*: a program that other programs call over the network) and its tests (see [Lab: tests and CI for the ledger](../09-testing/lab.md)): the endpoints under `/api`, their status codes (`200`, `201`, `204`, `400`, `404`, `422`) and their JSON (*JavaScript Object Notation*, the text format of the data they exchange; see [Web APIs with FastAPI](../08-fastapi/notes.md)). You don't need to know any JavaScript: this page explains the parts you use.

## How a web page talks to an API

The API of `ledger` answers HTTP (*HyperText Transfer Protocol*, the protocol of the web) requests with JSON. That is perfect for programs, and useless for a person who wants to see the balances or record a lunch without typing `curl`. A **frontend** is the part of an application that people use: here, a web page with the balances, the list of transactions, a form to add one and a button to delete one. The API, the code that keeps the data and applies the rules, is the **backend**.

A web page is made of three kinds of file, each with one job:

- **HTML** (*HyperText Markup Language*) describes the **content and structure** of the page: a heading, a list, a table, a form.
- **CSS** (*Cascading Style Sheets*) describes its **appearance**: fonts, colours, spacing, layout.
- **JavaScript** gives it **behaviour**: code that runs in the browser, reacts to clicks, asks the API for data and changes the page.

When you open the page, the browser makes several requests. First it asks a server for the HTML file. The HTML names the CSS and JavaScript files, so the browser asks for those too. Then the JavaScript runs in the browser and sends its own requests, to the API, and puts the JSON it receives into the page:

```mermaid
sequenceDiagram
    participant B as Browser
    participant F as Frontend server (port 5500)
    participant A as API (port 8000)
    B->>F: GET /index.html, /style.css, /app.js
    F-->>B: the files of the page
    B->>A: GET /api/accounts (sent by app.js)
    A-->>B: 200, JSON
    Note over B: app.js puts the balances into the page
```

The two servers do very different work. The frontend server only sends files, the same to everybody; it runs no code of yours. Your JavaScript runs on the user's computer, inside the browser. Only the API runs your Python, holds the database and decides what is allowed.

### Server-side or client-side rendering

The diagram above is one of two ways to put data into a web page. The difference is **where the HTML with the data is built**: on the server, or in the browser.

> 📘 **Definition: server-side and client-side rendering**
>
> With **server-side rendering**, the server builds the complete HTML of the page for every request: it reads the database, fills an HTML template with the data and sends the result. The browser only shows it.
>
> With **client-side rendering**, the server sends a page with no data. JavaScript running in the browser asks an API for the data, as JSON, and builds the visible content from it.

Take the list of transactions. With server-side rendering, the browser asks for `/transactions` and receives a table that already has its 56 rows: a **template engine** (Jinja2 in Python, used by Flask and available in FastAPI) turned the rows of the database into `<tr>` elements on the server. Recording a transaction sends the form to the server, which saves it and answers with a whole new page. With client-side rendering, the browser receives an empty table and `app.js`. The script sends `GET /api/transactions`, receives a JSON list and adds the rows. Recording a transaction is a `POST` of JSON, after which the script updates the table without reloading the page.

| | Server-side rendering | Client-side rendering |
|---|---|---|
| What the server sends | complete HTML, data included | files with no data, then JSON from the API |
| Where your code builds the page | on the server (Python and a template) | in the browser (JavaScript) |
| First view | complete when it arrives | empty until the script runs and the data arrives |
| After a click or a form | a new page from the server | the script changes only what changed |
| Other clients (a mobile app, scripts) | get HTML pages, which they can't use: the server needs an API as well | use the same API as the page |
| Search engines and link previews | read the content | may see an empty page |
| Servers and origins | one server, one origin | files and API apart, two origins: the API needs CORS (*Cross-Origin Resource Sharing*, explained below) |

**Advantages of server-side rendering.** The first view is fast and complete, because there is no second request for the data. The page works with little or no JavaScript, and search engines read all of it. There is one server and one origin, so the browser's [same-origin policy](#the-same-origin-policy) never gets in the way, and the data and the rules stay on the server.

**Advantages of client-side rendering.** The backend is a single API that every client uses: the web page, a mobile app, other programs, tests with `curl`. The page can change one row or one balance without reloading, so it feels like an application. The frontend is a few static files that any web server can send, and it can be developed and deployed apart from the API, even by another team.

Neither is better in general. Sites whose content must appear at once and be found by search engines, such as news, online shops or documentation, lean towards server-side rendering. Tools that people use for a while after logging in, such as dashboards, email or online banking, often use client-side rendering. Many frameworks mix both: they build the first view on the server and let JavaScript take over afterwards.

`ledger` uses client-side rendering because its API already exists and is tested: the page is just one more client of it, and the same holds for the modules of the group project. The price is the second origin, which the second half of this page deals with, in [The same-origin policy](#the-same-origin-policy) and [CORS](#cors-the-api-says-who-may-call-it).

## HTML: the structure

An HTML file is text with **elements**: a start tag, content, and an end tag. Tags can have **attributes**, written inside the start tag:

```html
<h2>Balances</h2>
<ul id="accounts"></ul>
<label>Amount <input name="amount" placeholder="-12.50" required></label>
```

- `<h2>` is a heading; `<ul>` a list, whose items are `<li>` elements; `<table>`, `<tr>` (a row) and `<td>` (a cell) a table.
- `id="accounts"` gives an element a unique name, so that JavaScript can find it.
- `<input>` is a text field and has no end tag. `name` is the name of its value when the form is sent, and `required` stops the form from being sent while the field is empty.

The elements nest inside each other and form a tree. The whole page lives inside `<html>`, with two parts: `<head>`, with information about the page (its title, the CSS and the scripts it loads), and `<body>`, with what is shown. The `<head>` of the `ledger` page loads its other files:

```html
<link rel="stylesheet" href="style.css">
<script src="config.js" defer></script>
<script src="app.js" defer></script>
```

`href` and `src` are relative paths: the browser asks the same server for them. `defer` runs the scripts in order once the whole HTML has been read, so that the elements they look for already exist.

## CSS: a little appearance

A CSS file is a list of **rules**. Each rule has a **selector**, which says which elements it applies to, and **declarations**, `property: value;`:

```css
.amount {
  text-align: right;
}

.error {
  color: #b00020;
}
```

`table` selects every `<table>` element, `#accounts` the element with `id="accounts"`, and `.amount` every element with `class="amount"`. A class is a label that many elements can share, so JavaScript can change how an element looks by changing its class: an element with `class="error"` turns red. This is all the CSS this session needs; a page works without any.

## JavaScript in the browser

JavaScript is a different language from Python, but the ideas you need are the same:

| Python | JavaScript |
|---|---|
| `total = 0` | `let total = 0;` (can change) or `const API_BASE = "...";` (can't) |
| `def show(text):` | `function show(text)` |
| `f"{name}: {balance}"` | `` `${name}: ${balance}` `` (between backticks) |
| `{"name": "checking"}` (dict) | `{ name: "checking" }` (object), read with `account.name` |
| `[1, 2, 3]` (list) | `[1, 2, 3]` (array) |
| `for account in accounts:` | `for (const account of accounts)` |
| `None` | `null` |
| `# a comment` | `// a comment` |

Blocks are delimited by braces `{ }`, not by indentation, and statements end with `;`. JSON looks like JavaScript objects and arrays because it comes from them, as its name, *JavaScript Object Notation*, says.

### The DOM: the page as objects

When the browser reads the HTML, it builds the **DOM** (*Document Object Model*): the tree of elements as objects that JavaScript can read and change. Changing the DOM changes the page on the screen, at once, without reloading it.

```javascript
const accountsList = document.querySelector("#accounts");   // find an element

const item = document.createElement("li");                   // create a new one
item.textContent = "checking: 3349.10";                      // set its text
accountsList.append(item);                                   // add it to the page

accountsList.replaceChildren();                              // empty the list
```

`document.querySelector` takes a CSS selector and returns the first element that matches it. `textContent` is the text of an element.

### Events

JavaScript reacts to what the user does through **events**: a click, a key, a form being sent. `addEventListener` registers a function that the browser calls each time the event happens:

```javascript
button.addEventListener("click", () => deleteTransaction(t.id));
```

`() => ...` is a short way to write a function with no name, like `lambda` in Python. The page doesn't run from top to bottom and stop: after its first run, the code waits for events.

### The developer tools

Every browser has **developer tools**, opened with <kbd>F12</kbd> (or right-click on the page and **Inspect**). Three tabs matter here:

- **Console**: the errors of your JavaScript, and the messages of `console.log(...)`, the `print` of JavaScript.
- **Network**: every request the page sent, with its method, URL (*Uniform Resource Locator*, its address), status code, headers and body. **Headers** are lines `Name: value` sent before the body of a request or an answer, with information about the message rather than the data: the type of the body (`Content-Type: application/json`), its size, or the website that sent the request (`Origin`). It is the browser's version of `curl -i`.
- **Elements**: the DOM as it is now, after your JavaScript changed it.

When the page doesn't do what you expect, open the console first.

## Asking the API with `fetch`

`fetch` sends an HTTP request from JavaScript. Asking for the balances looks like this:

```javascript
const response = await fetch("http://localhost:8000/api/accounts");
const accounts = await response.json();
// accounts is [{name: "checking", balance: "3349.10"}, {name: "savings", ...}]
```

A request over the network takes time, from milliseconds to seconds. A browser can't stop while it waits, or the page would freeze. So `fetch` doesn't return the response: it returns a **promise**, an object that will hold the response when it arrives. `await` waits for the promise and gives its value, while the browser goes on with other work. `response.json()` reads the body, which may still be arriving, so it returns a promise too.

> 📘 **Definition: async and await**
>
> A function that takes time returns a **promise** of its result. Inside a function declared with **`async`**, **`await`** waits for a promise and returns its value; meanwhile, the browser keeps responding to the user. An `async` function itself returns a promise, so its caller uses `await` too.

The `response` has what `curl -i` showed you: `response.status` (`200`, `404`…), `response.ok` (true for any `2xx` status), `response.headers`, and the body.

### `fetch` doesn't fail on `4xx`

This is the most common surprise. `fetch` raises an error only when there is **no answer**: the server isn't running, the network is down, or the browser blocked the answer (see [The same-origin policy](#the-same-origin-policy)). A `404` or a `400` is an answer, so `fetch` returns it normally, and your code must check `response.ok`. The page of the lab does it once, in a function that every request goes through:

```javascript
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
```

`try`, `catch` and `throw` work like `try`, `except` and `raise` in Python. `callApi` turns both kinds of failure into an `Error` with a message for the user, so the code that calls it handles all errors in one place.

### Where the API is

`API_BASE` is the address of the API, `"http://localhost:8000/api"`. It changes from one place to another: on your laptop it is `localhost`, and in the cloud it will be another address. So it lives alone in a small file, `config.js`, loaded before `app.js`, and nothing else in the code has the address written in it. Changing where the frontend looks for the API means changing one line, not searching the code. It is the same idea as keeping the database URL in one place in `db.py`.

## Rendering JSON into the page

To show the transactions, the page asks for them, empties the table, and adds one row per transaction, with one cell per field:

```javascript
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
    transactionsBody.append(row);
  }
}
```

The page is built again from the API's data after every change. It is the simplest way to keep the page and the database in agreement: the database is the truth, and the page is a picture of it.

### `textContent`, not `innerHTML`

Elements also have `innerHTML`, which reads its value as HTML. It is tempting, `row.innerHTML = "<td>" + t.description + "</td>"`, and dangerous: the description is text typed by a user, and if someone records a transaction whose description is `<img src=x onerror="...">`, the browser of everyone who opens the page runs their code. This attack is called **cross-site scripting** (XSS). `textContent` always shows text as text. Use it for any data that comes from the API.

### Money stays a string

JavaScript has a single type of number, a binary floating-point number like Python's `float`, so `0.1 + 0.2` is `0.30000000000000004` there too. The API sends amounts as strings, `"-12.50"`, precisely so that no client reads them as floats. The page shows them as they come, and sends what the user typed as a string, without converting it into a number. The calculations stay in the API, in `Decimal`.

## Forms that send data

A form groups the fields of a new transaction and a button. Clicking the button sends a **submit** event. By default, the browser then sends the form itself and loads a new page. The page of `ledger` stops that, and sends the data with `fetch` instead:

```javascript
form.addEventListener("submit", async (event) => {
  event.preventDefault(); // stay on this page: the code below sends the data
  const transaction = Object.fromEntries(new FormData(form));
  // transaction is {date: "2026-03-31", account: "checking", ..., amount: "-12.50"}
  const created = await callApi("/transactions", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(transaction),
  });
  ...
});
```

- `new FormData(form)` collects the value of every field by its `name`, and `Object.fromEntries` turns them into an object whose keys are the names of the fields. That is why the fields are called `date`, `account`, `description`, `category` and `amount`: the names of the fields of `NewTransaction` in the API.
- The second argument of `fetch` sets the method, the headers and the body, as `-X`, `-H` and `-d` do in `curl`.
- `JSON.stringify` turns the object into JSON text, and the header `Content-Type: application/json` tells the API that the body is JSON. Without it, FastAPI answers `422`.

After a `201`, the page clears the form and loads the data again, so the new transaction and the new balance appear.

## Showing errors to the user

An error the user can't see is an error the user can't fix. The API already explains every refusal in the field `detail` of its JSON, and the page should show that explanation, not just "something went wrong". The shape of `detail` depends on who refused the request:

| Status | Who refused | `detail` | Example |
|---|---|---|---|
| `400` | your code, a business rule | a string | `"there is no account called 'credit'"` |
| `404` | your code, nothing with that id | a string | `"there is no transaction 57"` |
| `422` | FastAPI and Pydantic, the shape of the request | a list of problems | `[{"loc": ["body", "amount"], "msg": "Input should be a valid decimal", ...}]` |

For a `422`, each problem names the field in `loc` (its last element is the field's name) and explains it in `msg`. A good message for the user puts the status and the explanation together: `422 Unprocessable Content: amount: Input should be a valid decimal`.

The browser can check some things before sending, with attributes such as `required` or `type="date"`, which gives the user a quicker answer. That is a convenience, not a protection: anyone can send a request to the API without the page, with `curl` or a script. The API must check everything, always, and the page must be ready to show what it refuses.

## The same-origin policy

The page comes from `http://localhost:5500` and the API is at `http://localhost:8000`. The first time the page calls the API, nothing appears, and the console says:

```text
Access to fetch at 'http://localhost:8000/api/accounts' from origin 'http://localhost:5500'
has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the
requested resource.
```

The API received the request and answered `200` (its terminal shows it), but the browser refused to give the answer to your JavaScript.

> 📘 **Definition: origin and same-origin policy**
>
> The **origin** of a page is the combination of its scheme, host and port: `http://localhost:5500`. Two URLs have the **same origin** only if all three are equal. By the **same-origin policy**, JavaScript in a page can read answers only from its own origin, unless the other server says that it allows it.

So `http://localhost:5500` and `http://localhost:8000` are different origins (different port), and so are `http://localhost:5500` and `http://127.0.0.1:5500` (different host, even if it is the same computer). The path doesn't count: `http://localhost:8000/api/accounts` and `http://localhost:8000/docs` have the same origin.

An origin is the address of the **website the page came from**, not the address of the computer that runs it. In production, the page of `ledger` is served at, say, `https://ledger.example.com`. Thousands of users open it, from home, from a phone, from the office, each with a different IP address; all their browsers loaded the page from `https://ledger.example.com`, so all their requests carry that origin. If the same user also has a page from `https://evil.example` open in another tab, the requests of that page carry `https://evil.example`, a different origin. The IP address of the user plays no part. Limiting which IP addresses can reach a server is a different tool, a firewall rule.

The reason is your browser's cookies. You are logged in to your bank in one tab, and you open a malicious page in another. If its JavaScript could send requests to the bank and read the answers, the browser would add your bank's cookies to them, and the page would read your accounts. The same-origin policy stops this: a page can't read what other sites answer, unless those sites agree.

## CORS: the API says who may call it

**CORS** (*Cross-Origin Resource Sharing*) is how a server agrees. The browser adds a header `Origin` to every request that a page sends to another origin, and the server answers with a header `Access-Control-Allow-Origin` naming the origins it accepts. If the page's origin is there, the browser hands the answer to the JavaScript; if not, it blocks it.

```mermaid
sequenceDiagram
    participant P as Page from localhost:5500
    participant A as API on localhost:8000
    P->>A: GET /api/accounts<br/>Origin: http://localhost:5500
    A-->>P: 200, JSON<br/>Access-Control-Allow-Origin: http://localhost:5500
    Note over P: allowed: the browser gives the JSON to app.js
```

**The server decides, the browser blocks.** The API doesn't refuse anything: it runs the request and sends the whole answer, data included, as it always does. Its decision is only the header it adds, or leaves out: a note that says which websites may read this answer. The browser receives the answer, compares the note with the origin of the page, and gives the answer to the page's JavaScript or hides it. That is why, when a page is blocked, the API's terminal shows `200 OK` and the error appears only in the browser's console. Each server keeps its own list: there is no list of the servers a page may call. A page can send requests anywhere; each server says which websites may read its answers.

### The preflight

For some requests, the browser asks permission before sending them, with a request of method `OPTIONS` called the **preflight**, and sends the real request only if the answer allows it. Which requests depends on what they look like, not on whether they change data:

- A **simple request** is sent directly, and the browser only checks the answer. It is a `GET`, or a `POST` with a body of a kind that an HTML form can send (form fields or plain text), and no headers other than a few basic ones.
- **Any other request gets a preflight**: another method, such as `DELETE` or `PUT`; a body with `Content-Type: application/json`; or extra headers, such as `Authorization`.

The line is there for historical reasons. HTML forms could always send simple requests to any website, so servers already had to be ready for them. Anything a form couldn't send is new, and needs the server's permission first. So a `POST` from an HTML form changes data and gets no preflight, while a `GET` with an `Authorization` header changes nothing and gets one. In `ledger`, the `GET`s are simple requests; the `POST` with JSON and the `DELETE` get a preflight.

```mermaid
sequenceDiagram
    participant P as Page from localhost:5500
    participant A as API on localhost:8000
    P->>A: OPTIONS /api/transactions<br/>Origin: http://localhost:5500<br/>Access-Control-Request-Method: POST<br/>Access-Control-Request-Headers: content-type
    A-->>P: 200<br/>Access-Control-Allow-Origin: http://localhost:5500<br/>Access-Control-Allow-Methods: GET, POST, DELETE
    P->>A: POST /api/transactions, the JSON body
    A-->>P: 201, the new transaction
```

In the **Network** tab, a `POST` from the page appears as two requests: the `OPTIONS` and the `POST`. If the preflight is refused, the `POST` is never sent.

### CORS in FastAPI

FastAPI answers CORS with a **middleware**: code that runs around every request, before and after the endpoint. You give it the list of allowed origins, methods and headers:

```python
from fastapi.middleware.cors import CORSMiddleware

# The origins of the web pages that may call this API from a browser.
CORS_ORIGINS = ["http://localhost:5500", "http://127.0.0.1:5500"]

app.add_middleware(
    CORSMiddleware,
    allow_origins=CORS_ORIGINS,
    allow_methods=["GET", "POST", "DELETE"],
    allow_headers=["Content-Type"],
)
```

The middleware answers the preflights by itself, and adds `Access-Control-Allow-Origin` to the answers for an origin in the list. For other origins, it adds nothing, and the browser blocks the answer.

Three things to remember about CORS:

- **The server decides, the browser enforces.** `curl` and Python scripts don't apply the same-origin policy: they read any answer. So CORS is not a protection of the API. An API that must be private needs authentication; CORS only controls which web pages can use it **from a browser**.
- **List the origins.** `allow_origins=["*"]` accepts every page on the internet. It is acceptable for public data that needs no login, and a mistake for anything else. The list changes from one environment to another (your laptop, the cloud), so it is configuration, like `API_BASE`.
- **A CORS error is reported in the browser's console, not by the API.** The API's terminal shows `200 OK`, because for the API everything went well.

## Serving the frontend

The browser needs to get the files of the page from a server. Opening `index.html` by double-clicking it loads it from a `file://` address instead, whose origin is `null`: many browsers then refuse requests to the API, and the result changes between browsers. Serve the files over HTTP instead.

The frontend is **static**: three or four files that are sent as they are. Python includes a small server for this:

```bash
uv run python -m http.server 5500 --directory frontend
```

It sends the files of the folder `frontend/` at `http://localhost:5500`. It is meant for development: in production, a web server such as nginx, or a hosting service for static sites, does the same job, faster and safer.

The page and the API then run on two ports, and so on two origins: that is why the API needs CORS. An alternative is to put both behind a single server that sends `/` to the files and `/api` to the API: then the page and the API have the same origin, and CORS is not needed. Both designs are common; with separate origins, the frontend and the API can be deployed and scaled separately.

## Frameworks and build tools

This page uses no framework: plain HTML, CSS and JavaScript, which every browser runs as they are. For a page like `ledger`'s, that is enough, and it shows what any frontend does underneath: requests with `fetch`, and changes to the DOM.

Larger frontends use a **framework** such as React, Vue, Angular or Svelte. They split the page into **components** (a table of transactions, a form) and update the DOM automatically when the data changes, so the code doesn't build rows by hand. They usually come with a **build step**: tools such as Vite, installed with npm (the package manager of JavaScript, as `uv` is for Python), that turn the source code (often TypeScript, JavaScript with types) into the files the browser loads. The ideas of this page stay the same: the page is a client of the API, it must check `response.ok`, show the API's errors, and needs CORS when it comes from another origin.

## Designing the frontend of your module

For the module you own in the group project:

1. **One section of the page per resource** of your module: a list or table that shows it, loaded from your `GET` endpoint.
2. **One form per action** that creates or changes data, whose field names are the names of the fields of your Pydantic model.
3. **Every error of your API shown to the user**, with its `detail`: the `400`s of your business rules, the `404`s and the `422`s.
4. **One configuration file** with the API's address, and the page's origin in the API's CORS list.

## Common mistakes

- **Opening `index.html` from the file explorer.** Its origin is `null`. Serve the folder over HTTP.
- **Forgetting `await`.** Without it, `fetch(...)` gives a promise, not a response, and `response.json` is not what you think. If you see `[object Promise]` on the page, an `await` is missing.
- **Not checking `response.ok`.** `fetch` doesn't fail on `400` or `404`: the code goes on and tries to show the error's JSON as if it were data.
- **Forgetting `event.preventDefault()` in a form.** The browser sends the form itself and reloads the page, and the error message disappears before you can read it.
- **Forgetting the header `Content-Type: application/json`.** The API doesn't read the body as JSON and answers `422`.
- **`localhost` in one place and `127.0.0.1` in another.** They are different origins: the page at `http://127.0.0.1:5500` is blocked if CORS allows only `http://localhost:5500`.
- **Looking for a CORS error in the API's terminal.** It says `200 OK`. The error is in the browser's console.
- **`innerHTML` with data from the API.** Use `textContent`.
- **Converting amounts into numbers in JavaScript.** Keep them as strings; the API calculates.

> ✅ **Key takeaways**
>
> - A web page is **HTML** (structure), **CSS** (appearance) and **JavaScript** (behaviour). In **server-side rendering**, the server sends the complete HTML with the data; in **client-side rendering**, used here, the page's JavaScript asks the API for JSON and builds the page from it by changing the **DOM**. The first suits content that must appear at once and be found by search engines; the second, one API shared by several clients and pages that change without reloading.
> - **`fetch`** sends HTTP requests and returns a promise; `await` waits for it inside an `async` function. `fetch` fails only when there is no answer: a `4xx` must be detected with **`response.ok`**.
> - Data goes into the page with **`textContent`**, never `innerHTML`. Forms send data with `preventDefault`, `FormData`, `JSON.stringify` and the header `Content-Type: application/json`. Every refusal of the API is shown to the user with its `detail`.
> - The **same-origin policy** stops a page from reading answers from another origin (scheme, host and port). **CORS** lets the API name the origins it allows; the browser enforces it, with a **preflight** before any request that an HTML form couldn't send, such as a JSON `POST` or a `DELETE`. In FastAPI, `CORSMiddleware` with an explicit list of origins.
> - The frontend is static files, served over HTTP (`python -m http.server` in development). The API's address (`API_BASE`) and the allowed origins are configuration, kept in one place each.

## Exercises

**1.** For each pair, say whether the two URLs have the same origin, and why.

1. `http://localhost:5500/index.html` and `http://localhost:5500/app.js`
2. `http://localhost:5500` and `http://localhost:8000`
3. `http://localhost:8000` and `http://127.0.0.1:8000`
4. `http://ledger.example.com` and `https://ledger.example.com`

<details>
<summary>✅ <b>Solution</b></summary>

1. Same origin: the scheme, host and port are equal; the path doesn't count.
2. Different: the port is different.
3. Different: the host is different (`localhost` and `127.0.0.1` are different names, even for the same computer).
4. Different: the scheme is different (`http` and `https`; their default ports, 80 and 443, are different too).

</details>

**2.** A colleague writes this function, and the page shows `undefined` instead of the balances, with no error in the console. What is wrong?

```javascript
async function loadAccounts() {
  const response = fetch(API_BASE + "/accounts");
  const accounts = response.json;
  showAccounts(accounts);
}
```

<details>
<summary>✅ <b>Solution</b></summary>

Two things. `fetch` returns a promise, and without `await`, `response` is the promise, not the response. And `response.json` without parentheses is the function itself, not its result; it must be called, `response.json()`, and awaited, because it also returns a promise. The correct lines are `const response = await fetch(API_BASE + "/accounts");` and `const accounts = await response.json();`. It should also check `response.ok` before reading the data.

</details>

**3.** After adding a form, a `POST` from the page fails. In the **Network** tab you see a request `OPTIONS /api/transactions` with the status `400`, and no `POST`. The `GET`s of the page work. What is the most likely cause, and how do you fix it?

<details>
<summary>✅ <b>Solution</b></summary>

The preflight was refused, so the browser never sent the `POST`. `CORSMiddleware` answers `400` to a preflight when the origin, the method or a header is not allowed. The `GET`s work, so the origin is allowed: most likely `POST` is missing from `allow_methods` (its default allows only `GET`). Add `"POST"` (and `"DELETE"` for the delete button) to `allow_methods`, restart the API if needed, and reload the page.

</details>

**4.** Somebody suggests: "To stop other websites from using our API, let's restrict CORS to our own frontend." Does that protect the API? What does?

<details>
<summary>✅ <b>Solution</b></summary>

No. CORS is enforced by browsers, only on JavaScript running in web pages. A script, `curl` or a server can send any request to the API and read the answer, whatever the CORS headers say. CORS protects the users of a browser from pages that would use their cookies against them; it doesn't protect the API. An API that must not be public needs authentication (a login, an API key or a token checked by the API on every request), and it must check every request it receives, as `ledger` already does with its business rules.

</details>

**5.** The form of the page has `required` on every field, and the amount can only be typed in the field `amount`. Can the API remove its check that an amount has at most two decimals? Why?

<details>
<summary>✅ <b>Solution</b></summary>

No. The checks of the page run in the user's browser, which the user controls: they can be removed with the developer tools, and any client can send requests to the API without the page at all (`curl`, a script, a mobile app). The page's checks only give a quicker answer to an honest user. The API is the only place where a rule is guaranteed, so every rule must be checked there.

</details>

**6.** For each application, would you use server-side or client-side rendering for its web page? Explain why.

1. The public pages of an online shop, one per product, which people find through search engines.
2. The dashboard of `ledger`, used after logging in, whose API also serves a mobile app.

<details>
<summary>✅ <b>Solution</b></summary>

1. Server-side rendering. Each product page must appear complete at once and be read by search engines, and it changes little between requests. A complete HTML from the server gives both.
2. Client-side rendering. The API already exists for the mobile app, so the web page can be one more client of it, and a dashboard updates its balances and tables without reloading. Search engines don't matter for a page that needs a login. The cost is the second origin: the API must allow the page with CORS.

</details>

[← Back to the session](index.md) [Next: Lab →](lab.md)
