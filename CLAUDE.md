# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Yihong Zhu's personal academic site (https://yihong-zhu.github.io), built from the [Academic Pages](https://github.com/academicpages/academicpages.github.io) Jekyll template and deployed via GitHub Actions (`.github/workflows/jekyll.yml`). Do not open PRs back to the upstream template repo.

## Commands

- Install: `bundle install` (if it fails, delete `Gemfile.lock`; use `bundle config set --local path 'vendor/bundle'` for permission errors)
- Serve locally: `bundle exec jekyll serve -l -H localhost` → http://localhost:4000. Changes to `_config.yml` require a restart.
- Rebuild minified JS (only after editing `assets/js/_main.js`, `assets/js/theme.js` or plugins): `npm install && npm run build:js` → writes `assets/js/main.min.js`
- Regenerate default social preview image: `python3 scripts/make-og-image.py` (needs Pillow)
- Docker alternative: `docker-compose.yaml` + `_config_docker.yml` (`JEKYLL_ENV=docker`)

There is no test or lint suite. In this WSL environment Ruby is installed but Bundler is not, so a full local build may not be possible; to check how a Markdown snippet renders, run it through the `kramdown` + `kramdown-parser-gfm` gems with `input: "GFM"` (the site's parser settings).

## Architecture

Content is Markdown with YAML front matter, rendered by layouts in `_layouts/` and partials in `_includes/`. Styling is SCSS under `_sass/` (themes in `_sass/_themes.scss`; `site_theme` in `_config.yml`).

- **Site config**: `_config.yml` holds author sidebar info (`author:` block; empty fields hide their icons), collections, and `defaults:` (which assign layouts/front matter per collection and per `_pages`).
- **Navigation**: `_data/navigation.yml` controls the header links. Removing an entry hides the link but not the page. The "Projects" tab points to `/portfolio/` (`_pages/portfolio.html` and the `_portfolio` collection); only the title was renamed.
- **Pages**: `_pages/*.md|html` (about, resume, misc, etc.). `.html` pages are not run through Markdown, so text added there must be HTML. The Resume page (`_pages/cv.md`, permalink `/resume/`) embeds `files/Yihong_Zhu_CV.pdf`; update that PDF to update the resume (file keeps its old "CV" name).
- **Collections** (`collections:` in `_config.yml`): `_publications`, `_talks`, `_teaching` have `output: false` — they are only listed on their index pages (`_pages/publications.html`, `talks.html`, `teaching.html`) via `_includes/archive-single*.html`, not given individual URLs. `_portfolio` has `output: true`, so each item gets its own page at `/portfolio/<name>/`.
- **Publications**: each file's front matter includes a preformatted `citation` HTML string (author name bolded with `<b>`), `category` (`conferences`, `manuscripts`, `preprints`, …) used for grouping on the publications page, `paperurl`, and `venue`.
- **Bulk generation**: `markdown_generator/` has scripts/notebooks that turn a TSV/BibTeX into publication and talk Markdown files (see its README). `talkmap.py`/`talkmap.ipynb` generate the talk map from talk locations.
- **Other directories**: `files/` (PDFs served at `/files/...`), `images/`, `assets/`, `_drafts/`, `_posts/` (blog is disabled in nav).

## Content conventions and gotchas

- **Math**: MathJax 4 is loaded unconfigured in `_includes/footer/custom.html`, so it only recognizes `\(...\)` and `\[...\]`. Kramdown produces those only from `$$...$$`. Write **all** math, including inline math, as `$$...$$`; single-dollar `$...$` shows as raw text. A `$$...$$` block renders as display math only when it has blank lines before and after it.
- **Hiding content**: add `published: false` to a page's or collection item's front matter so Jekyll doesn't build it (the URL returns 404 and the item drops out of all listings), and comment out its entry in `_data/navigation.yml`. The Talks and Teaching pages and one preprint are currently hidden this way. Liquid still runs inside HTML comments, so commented-out loops (e.g. at the bottom of `_pages/cv.md`) still put entries into the page source.
- **Images with captions**: use `<figure style="display: block; ...">` + `<img>` + `<figcaption style="text-align: center;"><em>…</em></figcaption>`, as in `_pages/about.md` and `_pages/misc.md`. The theme styles every `figure` as a wrapping flex container (`_sass/layout/_base.scss`), so without `display: block` the caption detaches from the image and won't center. A single centered image uses `width: 65%; margin: 2em auto;`. For side-by-side images, wrap the figures in a `display: flex; gap: 1em; flex-wrap: wrap; align-items: center;` div.
- **Spacing tweaks**: kramdown attribute lists (`{: .align-center style="..."}`) attach classes and styles to the preceding element. For a nested list, put the `{: ...}` line directly after the sub-items at the same indentation to style the inner list (used in `_pages/about.md` to remove the theme's `margin-top` on sub-lists).
