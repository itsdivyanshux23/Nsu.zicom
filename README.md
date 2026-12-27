# NSU Trading — CCTV and security solutions website

A static, single-page website concept for presenting CCTV and security products and inviting visitors to make contact.

## Run locally

The site is plain HTML, CSS, and JavaScript. No package installation or build step is required.

From the repository root, start a local server:

```bash
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000).

The GitHub Pages entrypoint is `index.html`. The original `index2.html` source is retained.

## Project structure

- `index.html` — root page used by static hosting (added in the companion entrypoint change).
- `index2.html` — original page source.
- `README.md` — project setup and limitations.

The page uses inline CSS and JavaScript. Font Awesome is loaded from a public CDN, so its icons require an internet connection.

## Current limitations

This repository is a front-end demonstration, not a complete commerce or customer-enquiry system.

- The contact form currently displays a browser alert and resets the fields. It does not send the message to a server or email address.
- No backend, database, order processing, payment integration, or inventory service is included.
- Product information and prices are presentation content; they are not connected to live stock or pricing data.

Before using the site for real customer enquiries or orders, connect the form to a trusted backend and implement server-side validation, secure order handling, and a payment provider where required.

## Validation

There is no package manifest or automated test suite. A manual smoke test is to open the page through the local server and check navigation, responsive layout, product sections, and the contact-form alert. This does not validate message delivery or any commerce workflow.
