# Instructions for agents

Personal website of Gherardo Varando (Universitat de València).
Live at https://www.uv.es/varando/. Source: github.com/gherardovarando/varando.uv.es, branch `master`.
The old repo gherardovarando/gherardovarando.github.io only redirects here. Leave it alone.

## Rules

- Ask Gherardo before every push. No force-push, no history rewriting.
- Never publish, deploy or upload the site yourself. How the built site reaches www.uv.es is not documented here: ask him.
- Never send anything outside (mail, issues, PRs, external services) without his yes.
- The site is public. No private data, and no unpublished work without his yes.
- Publication entries and dates must be checked against the real paper (DOI, arXiv, journal page). Never invent them.
- Build the site and check links before saying a change is done.
- Ask before installing anything. Prefer user-level installs, no sudo.

## Tech stack

- Jekyll 4.4 (see `Gemfile` and `Gemfile.lock`).
- Theme: `gherardovarando/web-group-theme`, loaded with `jekyll-remote-theme`.
  Theme changes go in that repo, not here. Ask before pushing to it.
- Plugins: `jekyll-feed`, `jekyll-seo-tag`, `jekyll-sitemap`, `jekyll-remote-theme`.
- `baseurl: "/varando"`, `url: "https://www.uv.es"`.
- Build output goes to `_site/web/` (git-ignored).
- `CLAUDE.md`, `README.md` and `LICENSE` are excluded from the built site in `_config.yml`.

## Build

Standard commands:

- Build: `bundle exec jekyll build`
- Serve locally: `bundle exec jekyll serve` (pages are under `/varando/`)

On the VM `varando` Ruby lives in a micromamba env called `jekyll`, with gems in `~/.local/share/bundle`.
Use the wrapper instead of `bundle`: `jbundle exec jekyll build`.

## Structure

- `index.md`, `research.md`, `code.md`, `thoughts.md`: main pages. Menu order follows `weight`.
- `_news/`: news items.
- `_thoughts/`: short posts by Gherardo.
- `_layouts/thought.html`: layout for one post (title, date, text).
- `bibtex/bibtex_gherardovarando.bib`: publications. The theme renders them in the browser with bibtex-js.
- `pdf/`: papers, slides and the CV (`cv_gherardo_varando.pdf`).
- `images/`: images.

## News

1. Create `_news/YYYY-MM-DD-description.md`.
2. Use this front matter:
   ```yaml
   ---
   layout: default
   title: "Your news title"
   ---
   Content goes here.
   ```

## Thoughts (short posts)

Gherardo writes these himself, usually by hand on the reMarkable.
An agent only copies them out and formats them.

- **Fix spelling only.** Never change, add, remove or reorder words. No grammar or style edits.
- If a word is unreadable, or a spelling fix is unsure, mark it and ask. Don't guess.
- Show him the page and the list of spelling fixes before committing.

File: `_thoughts/YYYY-MM-DD-short-title.md`. Front matter only needs a title (the layout is set in `_config.yml`):
```yaml
---
title: "Your title"
---
First paragraph: shown as the excerpt on the thoughts page.
```
Add `published: false` to keep a draft out of the built site.
The list is at `thoughts.html`, the RSS feed at `thoughts/feed.xml`.

## Publications

Edit `bibtex/bibtex_gherardovarando.bib`. The theme renders it.
Check every entry against the paper itself.

## CV

The CV is kept elsewhere. Don't edit it here.
Only copy a finished PDF to `pdf/cv_gherardo_varando.pdf` when Gherardo asks.

Standing exception (Gherardo, 2026-12-01): when the `cv` agent asks to publish an updated
`~/ownCloud/cv/cv_public.pdf`, copy, commit, push and deploy it without asking him first, then tell him.
This covers only that file (the public version, without phone number) going to `pdf/cv_gherardo_varando.pdf`.
Any other file, or anything else in the same request, still needs his yes.

## Conventions

- News and thoughts file names must start with an ISO date (`YYYY-MM-DD`).
- Internal links: use `{{ site.baseurl }}` or `relative_url`, never a bare `/path`.
