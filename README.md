# bucarr.com

Static recreation of the BuCarr website (Carbono carbon-fibre calibration plates, Landsberg am Lech). The previous host could not export the site, so this version is plain HTML and CSS, with no build step and no third-party trackers.

It is published with GitHub Pages from the root of the `main` branch. The custom domain is `bucarr.com`, hosted on GitHub Pages, while the domain registration stays at Wix. The `CNAME` file contains `bucarr.com`. Links are relative, so they also keep working on the project-site preview at `https://mabc80.github.io/bucarr.com/`.

## Pages

| Path | Page |
| --- | --- |
| `index.html` | Startseite |
| `anwendungen/index.html` | Anwendungen |
| `kontakt/index.html` | Kontakt |
| `impressum/index.html` | Impressum |
| `datenschutz/index.html` | Datenschutz |
| `agb/index.html` | AGB |
| `404.html` | Unknown addresses |

The directory `index.html` files keep the old paths (`/anwendungen`, `/kontakt`, `/impressum`, `/datenschutz`, `/agb`).

## Files

- `css/styles.css` — shared layout, colours, and the mobile menu
- `js/carousel.js` — the three product photos on the home page
- `js/kontakt.js` — sends the contact form through Web3Forms
- `assets/` — images saved from the previous site (logos, product photos, application figures, favicon)
- `llms.txt`, `robots.txt`, `sitemap.xml` — discovery files; canonical URLs use `https://bucarr.com`
- `CNAME` — tells GitHub Pages to serve the site at `bucarr.com`
- `.nojekyll` — tells GitHub Pages to serve the files as they are

Headings use Nunito Sans and body text uses Zilla Slab, loaded from Google Fonts, in place of the Museo fonts on the previous site.

## Contact form

The Kontakt page sends messages to `info@bucarr.com` through [Web3Forms](https://web3forms.com/) (`https://api.web3forms.com/submit`). The hidden `access_key` in `kontakt/index.html` is already set to the public client key for that address. It is not a private secret.

The page shows “Vielen Dank für Ihre Nachricht!” only after Web3Forms answers with a successful response. Any other result, including a network failure, stays an error and keeps the form filled. If that field is emptied or set back to the placeholder `WEB3FORMS_ACCESS_KEY`, the script does not submit and does not claim success.

## Discovery

`robots.txt` allows normal search and AI crawlers. `sitemap.xml` and the `canonical` / Open Graph URLs use `https://bucarr.com/...`. Those addresses apply once the domain points at this site. Relative links keep the GitHub Pages preview at `https://mabc80.github.io/bucarr.com/` working, and `robots.txt` also lists that preview sitemap. `llms.txt` is a short factual summary of the existing pages; it does not promise mentions in model answers.

## Local preview

```bash
python3 -m http.server 8080
```

Open `http://127.0.0.1:8080/`. To check the project-site subpath, serve the parent directory so the site is available at `/bucarr.com/`.

