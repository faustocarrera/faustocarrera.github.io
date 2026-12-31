# faustocarrera.github.io

Personal GitHub Pages site listing open source projects by Fausto Carrera: [faustocarrera.github.io](https://faustocarrera.github.io).

Plain static HTML, CSS and SVG with no build step or dependencies.

## Structure

- `index.html` — Project index grouped by category (AI tools, web apps, command line, archived).
- `style.css` — Shared stylesheet with light and dark mode support (`prefers-color-scheme`).
- `favicon.svg` — Adaptive `FC` monogram icon matching the site palette.
- `pysmoke/index.html` — Archived documentation page for [pysmoke](https://github.com/faustocarrera/pysmoke).

## Local preview

```sh
python3 -m http.server
```

Then open `http://localhost:8000`.

## License

[GPL-2.0](LICENSE)
