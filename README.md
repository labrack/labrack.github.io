# tomduff.net — Life & Work

The personal website of Tom Duff, inspired by traditional printed books.

**Website:** https://tomduff.net/

## Structure

| File | Purpose |
| --- | --- |
| `index.html` | All page content: preface, faith and service, professional endeavours, selected works, correspondence |
| `assets/book.css` | Typography, colours, responsive layout and print styles |
| `assets/device.svg` | Original network illustration and favicon |
| `404.html` | Custom not-found page |
| `CNAME` | GitHub Pages custom domain |
| `.nojekyll` | Disables Jekyll processing |

## Preview locally

Open `index.html` in a browser, or from the repository root run:

```sh
python3 -m http.server 8000
```

Visit http://localhost:8000.

## Maintenance and publication

Edit the HTML directly to change text or add projects. For a new section, add a unique ID and a matching link in the table of contents. Edit the CSS for design changes.

Commit changes to the configured GitHub Pages publishing branch. Check **Settings → Pages** for the publishing branch and root folder. Preserve `CNAME` and `.nojekyll`.

No Jekyll, Astro, npm, JavaScript, database or build step is required. EB Garamond is loaded from Google Fonts with local serif fallbacks. No analytics are included.
