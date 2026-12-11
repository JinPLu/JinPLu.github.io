# Jinpeng Lu Homepage

This is Jinpeng Lu's static academic homepage, published with GitHub Pages at
`https://jinplu.github.io/`.

## Preview

Open `index.html` directly in a browser, or run a local server:

```bash
python3 -m http.server 4173
```

Then visit `http://127.0.0.1:4173/`.

## Contents

- `index.html` / `zh.html` - bilingual English and Simplified Chinese academic homepage pages.
- `assets/css/styles.css` - Hankai Liu-inspired blue-gray academic style, compact sidebar, and paper-box publication rows.
- `assets/img/profile.jpg` - resized profile photo generated from `../figure/me.jpg`.
- `assets/papers/` - original public arXiv TeX source figure assets plus full-page preview images.
- `docs/jinpeng-lu-cv-cn.pdf` - public Chinese CV PDF matching the application version, with private phone and QR-code contact details omitted.
- `docs/jinpeng-lu-cv-en.pdf` - public English CV PDF matching the application version, with private phone and QR-code contact details omitted.
- `tools/update_scholar_metrics.py` - updates the static Google Scholar citation badges in `index.html` and `zh.html`.
- `.github/workflows/update-scholar-metrics.yml` - scheduled GitHub Actions workflow for the published Pages repository.

## Scholar Metrics

Google Scholar citation counts in `index.html` are static badge URLs. GitHub Pages
does not refresh them by itself. The numbers come from the SerpApi Google Scholar
Author API, because Google Scholar answers GitHub-hosted runners with HTTP 403.
Update them with:

```bash
SERPAPI_API_KEY=... python3 homepage/tools/update_scholar_metrics.py
```

Pass `--metrics-json` with a saved SerpApi response to update offline, and
`--check` to report the numbers without writing the page.

When this `homepage/` directory is copied to the `JinPLu.github.io` repository,
the included GitHub Actions workflow refreshes the same badges daily and commits
only when the numbers change; it reads the key from the `SERPAPI_API_KEY`
repository secret. It updates the total citation badge, h-index/i10-index text,
and per-paper citation badges matched by Scholar `citation_for_view` IDs.

The updater fails instead of quietly doing nothing: a failed fetch, an
unparseable response, or a homepage badge whose `citation_for_view` id is no
longer in the profile all stop the run. The last case means Scholar re-issued
that entry, so both the badge and its link need the new id.

## Notes

- Current public CVs omit private phone and QR-code contact details, following the current repository instructions.
- Public academic/resource links currently use the supplied Google Scholar profile and public GitHub repositories.
- Selected publications use original source-figure previews with blue venue badges and text links.
- The page is English-first and can later be ported to Hugo Blox or another static-site generator if needed.
