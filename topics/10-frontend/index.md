# Frontend fundamentals and API consumption

`ledger` has a web API (*application programming interface*: a program that other programs call over the network) with tests, but its users are programs: to see the balances or record a lunch, a person still has to type `curl`. In this session you learn how a web page talks to an API. You see what **HTML** (*HyperText Markup Language*), **CSS** (*Cascading Style Sheets*) and **JavaScript** each do, where the page can be built (on the server or in the browser, **server-side** or **client-side rendering**), how JavaScript asks the API for data with **`fetch`** and puts the JSON (*JavaScript Object Notation*) it receives into the page, how a form sends a new transaction, and how the page shows the API's errors to the user. You also meet the rule that browsers apply to pages that call another server, the **same-origin policy**, and how an API allows its page with **CORS** (*Cross-Origin Resource Sharing*). Then you build a small dashboard for `ledger`, in plain HTML and JavaScript, on top of your API.

## The thread of the session

1. **[Frontend fundamentals and API consumption](notes.md).** How a page and an API work together, server-side and client-side rendering, HTML, a little CSS, JavaScript and the DOM (*Document Object Model*, the page as objects), the developer tools, `fetch` with `async` and `await`, rendering JSON into the page, forms that send data, showing the API's errors, the same-origin policy, CORS and its preflight, and serving the frontend.
2. **[Lab: a web page for the ledger](lab.md).** You add a folder `frontend/` with a page that lists the balances and the transactions, records and deletes transactions, and shows the API's errors. You see the browser block the page, allow it with CORS in the API, and add a test for the CORS header.

## Objectives

By the end of the session you should be able to:

- [ ] Explain how a web page served by one server gets its data from an API on another, and what HTML, CSS and JavaScript each do.
- [ ] Explain the difference between server-side and client-side rendering, and when each one fits.
- [ ] Find elements of the page and create new ones from JavaScript, and react to clicks and to a form being sent.
- [ ] Send requests to an API with `fetch`, `async` and `await`, and read the status code and the JSON of the answer.
- [ ] Put data from an API into the page safely, with `textContent`.
- [ ] Send a form to the API as a JSON `POST`, and show its errors (`400`, `404`, `422`) to the user.
- [ ] Explain what an origin is, why the browser blocks a page that reads answers from another origin, and how CORS and its preflight allow it.
- [ ] Configure `CORSMiddleware` in FastAPI with a list of origins, and test the CORS headers.
- [ ] Serve a static frontend in development, and keep the API's address in one configuration file.

## How to study this session

| Page | What you do |
|---|---|
| [Frontend fundamentals and API consumption](notes.md) | read, with the exercises |
| [Lab: a web page for the ledger](lab.md) | hands-on |

## Before you start

You need your repository `smd-app` with the web API of `ledger` and its tests merged into `main` (see [Lab: tests and CI for the ledger](../09-testing/lab.md)). If they aren't finished, the lab explains how to start from the reference version.

## Class slides

📄 [Slides (PDF)](slides.pdf)
