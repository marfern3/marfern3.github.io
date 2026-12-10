# marfern3.github.io

Personal portfolio and security notebook of Marco Fernández Callejón —
AI developer moving into offensive security (Bern, Switzerland).

A single static page: `index.html`. No build step, no dependencies to install
(the only external script is `marked`, loaded from a CDN for the writeups).

## Running it locally

Just open `index.html` in a browser.

## Deploy (GitHub Pages)

This repo is named `marfern3.github.io`, so GitHub Pages serves it
automatically from the `main` branch at https://marfern3.github.io.

## Adding a note or writeup

Each note is a `<script type="text/markdown" class="note">` block near the
bottom of `index.html`. Copy one, change its `id`, `data-title`, `data-date`,
`data-cat` and `data-sum`, and paste the Markdown body. It shows up in the
notebook and the search automatically.
