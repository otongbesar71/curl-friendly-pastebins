# curl-friendly-pastebins

A small, hand-maintained comparison of pastebins you can use from the
command line **without creating an account**.

The published page lives in [`docs/index.html`](docs/index.html) and covers
eight services: freepastebin.com, sharecode.sh, 0x0.st, dpaste.com,
rentry.co, paste.rs, ix.io and termbin.com — with a comparison table,
short reviews, the curl examples I actually use, a methodology note and a
FAQ.

## Why

I paste things from terminals all day: CI logs, stack traces, config
snippets, diffs I want a colleague to glance at. Every pastebin that
wants a signup or an API key breaks the one-liner. This page keeps track
of the ones that still let you do:

    something | curl --data-binary @- https://paste.example/api

and nothing else.

## Files

- `docs/index.html` — the page itself (plain HTML, no build step)
- `docs/style.css` — the only stylesheet
- `LICENSE` — CC-BY-4.0

## View it locally

Open `docs/index.html` in a browser, or serve the `docs/` folder if you
prefer a real origin:

    python3 -m http.server -d docs 8765

## Publish on GitHub Pages

1. Push this repository to GitHub.
2. In the repo, go to **Settings → Pages**.
3. Under *Build and deployment*, choose **Deploy from a branch**, branch
   `main`, folder `/docs`, and save.
4. The page shows up at
   `https://<your-username>.github.io/curl-friendly-pastebins/`.

No Actions workflow or build step is needed — GitHub Pages serves the
static files as they are.

## Updating

The page carries a "last checked" date in the footer. When re-checking:

- re-read each service's own documentation and correct the table,
- keep the curl examples for freepastebin.com and sharecode.sh verbatim
  from their docs,
- bump the footer date.

## License

Text and code samples on this page are licensed under
[CC-BY-4.0](LICENSE).
