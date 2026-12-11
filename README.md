# bw

A single-page website for **bw**, a brand built only in pure black (`#000000`) and white (`#FFFFFF`): its design book, brought to life.

## Run it

Open `index.html` in a browser. There is no build step and no dependencies.

To serve it locally instead:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

Fonts load from Google Fonts (Instrument Serif, Geist, Geist Mono), so the first load needs an internet connection.

## What's inside

One self-contained file: HTML, CSS and vanilla JavaScript.

- **Cover**: the mark draws on black, then the split reveal (b on white, w on black).
- **Flip**: inverts the page with a circular wipe (View Transitions API; instant swap where unsupported).
- **Chapters**: Manifesto, Logo, Color (draggable balance), Tone (pattern slider), Type (live tester),
  Motion (nine demos, click to replay), Icons (search, click to copy SVG), Interface (working UI kit).
- **Details**: letter-by-letter chapter titles, floating chapter menu, magnetic buttons, difference-blend cursor.

## SEO and sharing

- Title, description, canonical URL and `WebPage` structured data for https://praneeth-rdy.com/bw/.
- `og.png` (1200×630) is the link preview for Open Graph and Twitter cards; `favicon.svg` follows the system theme.
- Google Analytics 4 (`G-1MC9WT1QHQ`) counts page views, on praneeth-rdy.com only, so local copies aren't counted.
- `sitemap.xml` lists the page; the domain's `robots.txt` (in praneeth-rdy.github.io) points to it.

## Theme and tokens

The whole palette is two CSS variables, `--w` and `--k`. Flip and dark mode swap them.
"Copy the tokens" at the end of the page copies the full token set.

## Accessibility

- Respects `prefers-reduced-motion` (animations land on their final frame, custom cursor off).
- Keyboard focus is visible on every control; motion demos replay with Enter or Space.

## Deploy

It's a static file, so any static host works. For GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / root**.

## License

Code is released under the [MIT License](LICENSE).

The fonts (Instrument Serif, Geist, Geist Mono) are served by Google Fonts under the SIL Open Font License and are not part of this repository.
