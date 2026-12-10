# hpk-website

Harsh Keshruwala's portfolio, served by GitHub Pages at [portfolio.inkandinfra.com](https://portfolio.inkandinfra.com).

The site is a black-and-white design: dither background, a greyscale orb in the hero, glass top bar,
and a bento grid of the four working demos. Colour appears only on status pills (green for live,
amber for simulated) and on each project's film loop. Plain HTML, CSS and JavaScript, no build step
needed to serve it.

## Run it locally

Browsers block fonts on pages opened straight from disk, so serve the folder:

```bash
python3 -m http.server 8080   # then open http://localhost:8080
```

## Change content

- Project text: `data/projects.json`
- Blog posts and "How it works" write-ups: `content/notes/*.md`
- One plain line per tool, shown at the top of each project post: `data/tool-uses.json`

After editing either, rebuild the pages:

```bash
python3 build.py   # rewrites index.html, notes.html, projects/*.html and articles/*.html
```

Each note has a short header; `status: planned` lists it without a page, `draft` builds a page marked
Draft, and `published` builds a normal page.

## Folders

| Path | What it holds |
|---|---|
| `assets/` | CSS, JS (dither, orb, site), fonts, project film loops and post images |
| `projects/`, `articles/`, `blogs.html` | Built pages (don't edit by hand; run `build.py`). `notes.html` only redirects to `blogs.html` |
| `tools/` | The film-art generator `build.py` uses for project art and alt text |
| `docs/resume.pdf` | Résumé linked from the top bar |
| `images/` | Media from the previous design, kept so old links still work |

The film-art generator is developed on the `preview/bw-redesign` branch of
[hpk369/portfolio-ui](https://github.com/hpk369/portfolio-ui/tree/preview/bw-redesign), where a weekly
task adds to it. Copy new art from there when you want it on the live site.

Third-party code and fonts: see `THIRD_PARTY_NOTICES.md`.
