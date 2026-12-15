# mentalibra.org

Source of the website [mentalibra.org](https://mentalibra.org), served with GitHub Pages.

Plain HTML and CSS: no build step, no JavaScript, no cookies, no trackers and no external fonts. Push to `main` to publish.

## Languages

The page exists in four languages, each a hand-written copy of the same markup:

| Language | File | URL |
| --- | --- | --- |
| English (default, `x-default`) | `index.html` | `/` |
| German | `de/index.html` | `/de/` |
| French | `fr/index.html` | `/fr/` |
| Spanish | `es/index.html` | `/es/` |

When you change the page, change all four files the same way, so the markup stays identical and only the text differs. Each page links its siblings with `hreflang` tags in the head and with the language switcher in the header. To add a language, copy a page into a new folder, translate it, and add it to the `hreflang` tags and the switcher of every page.

## Preview

Run a local server from the repository root, for example `python3 -m http.server`, and open <http://localhost:8000>. Opening the files directly works too, but the language links then show folder listings.

The app itself lives in [mentalibra/mentalibra](https://github.com/mentalibra/mentalibra).
