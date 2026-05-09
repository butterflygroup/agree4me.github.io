# agree4me

A small, single-page **Belief Agreement** generator hosted on GitHub Pages at
[agree4me.github.io](https://agree4me.github.io/).

Fill in three lists — *I like*, *I don't like*, and *I agree* — optionally add
a printed name and date, draw a signature with mouse, finger, or stylus, then
**Print**, **Download PDF**, or copy a **share link** that re-populates the
text fields for someone else.

## Features

- Three dynamic bulleted-list sections with add and remove controls.
- Optional printed name and date (toggle on demand; date defaults to today).
- Drawable signature pad with high-DPI, touch, mouse, and stylus support.
- Print to paper or "Save as PDF" via the browser's print dialog.
- One-click **Download PDF** (multi-page, Letter size).
- **Copy share link** that encodes the text in the URL hash. The signature is
  intentionally **not** included in the link — each recipient signs their own
  copy.
- Automatic dark mode that follows the operating system.
- No build step, no dependencies on disk, no backend.

## Project layout

```text
index.html   markup and CDN script tags
styles.css   screen, print, and dark-mode styles
script.js    list logic, signature pad, print, PDF, share link
README.md    this file
```

## Running locally

The page is fully static and uses only relative paths, so any static file
server works. The simplest options:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000/>.

You can also just double-click `index.html` to open it in a browser; the only
caveat is that the CDN scripts (`signature_pad`, `html2pdf.js`) require an
internet connection.

## Deployment

The repository is named `agree4me.github.io`, which makes it a [GitHub Pages
user/organization site](https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages#types-of-github-pages-sites).
Anything committed and pushed to `main` is published at
`https://agree4me.github.io/` automatically. No workflow file or Pages
configuration is required.

## External dependencies (loaded from CDN)

- [signature_pad](https://github.com/szimek/signature_pad) — MIT licensed,
  ~5 KB, used for the signature canvas.
- [html2pdf.js](https://github.com/eKoopmans/html2pdf.js) — MIT licensed,
  bundles `html2canvas` and `jsPDF` for the **Download PDF** button.

Both are pinned to a major version via jsDelivr.

## Sharing and privacy

Everything happens in your browser. Nothing is sent to a server. The share
link encodes only the text fields you typed into the URL fragment (`#d=...`),
which is never sent to a server by the browser.

That last bit has a nice side effect: when someone pastes an agree4me share
link into Slack, iMessage, Discord, or X, the social-card scraper only sees
the bare URL (`https://agree4me.github.io/`) and gets the generic site
preview — the brand wordmark, tagline, and a checkmark — never the contents
of the agreement. The unfurl is intentionally generic; your typed text and
signature stay in your browser.
