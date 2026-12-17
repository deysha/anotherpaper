# ANOTHER PAPER

Experimental zine by Deysha Poyser. Served at https://deysha.github.io/anotherpaper/

## Structure

```
index.html          the shelf: list of issues
assets/
  base.css          shared frame (paper, ink, type); issues may override it
  fonts/            IBM Plex Mono, self-hosted (SIL OFL 1.1)
01/
  index.html        issue #1, digital version
                    (print PDF goes in the same folder: anotherpaper-01-print.pdf)
.nojekyll           tells GitHub Pages to serve files as-is, without Jekyll
```

## Adding an issue

1. Copy the folder `01/` to `02/`.
2. Edit `02/index.html`: title, description, content, its own styles.
3. Add a row for it to the shelf in `index.html`.

Every issue is self-contained: once published, it is not changed by later issues.

## Conventions

- Paths are relative (`assets/...`, `../assets/...`), never starting with `/`,
  because this site lives under `/anotherpaper/`.
- File names in lowercase, with hyphens, no spaces or accents.
- Display title uses `#` (ANOTHER PAPER #1); URLs use zero-padded folders (`01/`),
  because a browser reads everything after `#` as an in-page anchor.
