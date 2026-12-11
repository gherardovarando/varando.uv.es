# Instructions for agents

Personal website of Gherardo Varando (Universitat de València).
Live at https://www.uv.es/varando/. Source: github.com/gherardovarando/varando.uv.es, branch `master`.
The old repo gherardovarando/gherardovarando.github.io only redirects here. Leave it alone.

## Rules

- Ask Gherardo before every push. No force-push, no history rewriting.
- Deploy only with Gherardo's yes (the one exception is under "CV"). See "Deploy" for how.
- Never send anything outside (mail, issues, PRs, external services) without his yes.
- The site is public. No private data, and no unpublished work without his yes.
- Publication entries and dates must be checked against the real paper (DOI, arXiv, journal page). Never invent them.
- Build the site and check links before saying a change is done.
- Ask before installing anything. Prefer user-level installs, no sudo.

## Tech stack

- Jekyll 4.4 (see `Gemfile` and `Gemfile.lock`).
- Theme: `gherardovarando/web-group-theme`, loaded with `jekyll-remote-theme`.
  Theme changes go in that repo, not here. Ask before pushing to it.
- Plugins: `jekyll-feed`, `jekyll-seo-tag`, `jekyll-sitemap`, `jekyll-remote-theme`, `jekyll-scholar` (publication list).
- `baseurl: "/varando"`, `url: "https://www.uv.es"`.
- Build output goes to `_site/web/` (git-ignored).
- `CLAUDE.md`, `README.md` and `LICENSE` are excluded from the built site in `_config.yml`.

## Build

Standard commands:

- Build: `bundle exec jekyll build`
- Serve locally: `bundle exec jekyll serve` (pages are under `/varando/`)

On the VM `varando` Ruby lives in a micromamba env called `jekyll`, with gems in `~/.local/share/bundle`.
Use the wrapper instead of `bundle`: `jbundle exec jekyll build`.

## Deploy

The live site www.uv.es/varando is the folder `web` on UV DISCO. On the VM `varando` it is the rclone
WebDAV remote `disco:web`, also mounted at `~/disco/web/` (systemd user service `rclone-disco`).
Whatever is written there is public at once.

1. Before deploying, compare the live folder with a fresh build. The site was once deployed from
   outside git, so look for live content that isn't in the repo:
   `rclone check _site/web disco:web --download --combined -`
2. Build, then copy: `rclone copy _site/web disco:web --ignore-times`.
   `--ignore-times` matters: `feed.xml`, `sitemap.xml` and `thoughts/feed.xml` change content but not size.
3. Check again with the `rclone check` command above (no lines should start with `*`, `+` or `-`),
   and check the pages with `curl` on https://www.uv.es/varando/.
4. `rclone copy` never deletes. Delete stale files on the live site only with Gherardo's yes
   (`rclone deletefile disco:web/<path>`).

Leave the other folders on DISCO alone (`cloud`, `pgm2026`, `probabilities`, ...).
If the mount hangs: `systemctl --user restart rclone-disco`; if it says "already mounted":
`systemctl --user stop rclone-disco; fusermount3 -uz ~/disco; systemctl --user start rclone-disco`.

## Structure

- `index.md`, `research.md`, `thoughts.md`: main pages (code is on GitHub, linked in the top bar). Menu order follows `weight`.
- `_news/`: news items.
- `_thoughts/`: short posts by Gherardo.
- `_layouts/thought.html`: layout for one post (title, date, text).
- `bibtex/bibtex_gherardovarando.bib`: publications. jekyll-scholar renders them at build time (theme include `biblio-scholar.html`).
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

References: he writes a note like "(cite The Slow Professor)". Replace it with an author-year link to the list,
e.g. `([Berg and Seeber, 2016](#refs))`, and add a list at the end of the post:
```markdown
<a id="refs"></a>
**References**

- Maggie Berg and Barbara K. Seeber. *The Slow Professor: Challenging the Culture of Speed in the Academy*. University of Toronto Press, 2016. [link](https://...)
```
Plain Markdown, no jekyll-scholar. Take every entry from the real source (publisher page, DOI, arXiv) and link it there.
If a note is ambiguous, ask. Show him the list with the page.
The list is at `thoughts.html`, the RSS feed at `thoughts/feed.xml`.

## Publications

Edit `bibtex/bibtex_gherardovarando.bib`. jekyll-scholar renders it at build time.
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
