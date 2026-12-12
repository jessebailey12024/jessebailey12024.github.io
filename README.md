# presentation: Hugo Source

This folder is the Hugo source of my documentation and portfolio site for the Library API. To publish it, copy the
**contents** of this folder into the **root** of my `yourusername.github.io` repository (so `hugo.toml` and
`.github/workflows/hugo.yml` are at that repository's root). In my Canvas ZIP the files keep their names **without
leading dots** (`github/`, `gitignore`); they are renamed to `.github/` and `.gitignore` only in that repository.

## Contents

| Path | What it is |
|---|---|
| `hugo.toml` | Site title, base URL, GitHub link, and email |
| `content/_index.md`, `content/about.md` | Home and About pages |
| `content/projects/` | Projects page, API tutorial (every endpoint), Docker deployment guide |
| `layouts/`, `static/css/` | Page templates and styles |
| `static/images/` | Screenshots: `docker-ps.png` (deployment), `actions-run.png` (Actions run), `published-site.png` (live site) |
| `github/workflows/hugo.yml` | GitHub Actions workflow that builds with `hugo --minify` and deploys to Pages |
| `gitignore` | Ignore file for the GitHub repository |

TODO: name which course files (`2_Hugo/my-portfolio/layouts/`, `static/css/`, and the Module 3 `hugo.yml` and `gitignore`)
these were adapted from, and cite them in the project `README.md`.

## Build and Preview (from this folder)

```bash
hugo server -D     # preview, including drafts
hugo --minify      # build exactly what is published (no drafts)
```
