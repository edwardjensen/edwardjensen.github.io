# CLAUDE.md

> **Standing instruction: keep this file current.** It describes this repo **as it is now**, in one file. Every change that alters what's written here updates it **in the same PR**; a stale spec is a bug, so if you find it wrong, fix it before continuing. Unbuilt things are marked *(planned)*. Lessons go in as rules, in the PR that learned them.

**Last updated:** 2026-12-01 (`.github/copilot-instructions.md` retired; it and the two unused release-tag rulesets are listed in `.baseline-skip`. Earlier the same day: restyled in the edwardjensen.net v15 design language with self-hosted fonts and no CDNs; the photos section and its dead feed removed, so the publish works again; `modal.html`, `_redirects` and the get-in-touch draft removed. Earlier the same day: retrofitted to github-baselines v16: this spec, the `ci` check, Dependabot for Actions, npm and bundler, the GitHub rules as code; every dependency brought to its latest release: Ruby 4.0, Node 26, the gems, Tailwind 4.3 and the Actions, pinned by SHA; the repo's own docs and scripts kept out of the site)

## What edwardjensen.github.io is

Eddie's one-page personal landing page at <https://edwardjensen.github.io>: a short introduction, his recent essays, his recent public GitHub work and his links elsewhere (a newsletter sign-up waits as a draft section). A static Jekyll site, rebuilt daily so the feeds it pulls stay fresh, and served by GitHub Pages.

**Scope guardrail:** this is a single static landing page that points elsewhere, not a blog, a CMS or an app. A request that would make it one is rejected, not built smaller; content belongs on the sites this page links to.

## Where things stand

| State | What |
|---|---|
| ✅ Current | Published from the `gh-pages` branch by `publish.yml` on every push to `main` and daily at 17:30 UTC. |
| ✅ Current | Styled in the edwardjensen.net v15 design language: its colour tokens, light and dark by system preference, and its three typefaces, self-hosted. |

## Stack

| Part | Choice |
|---|---|
| Ruby | from `.ruby-version` |
| Site generator | Jekyll (`Gemfile`, `Gemfile.lock`), with `jekyll-postcss-v2` and `jekyll-seo-tag` |
| CSS | Tailwind CSS 4 through PostCSS (`package.json`, `postcss.config.mjs`); the tokens and text roles in `assets/css/main.css` |
| Fonts | Libre Caslon Condensed (display), Scoutie Sans (labels and meta) and Libertinus Serif (body), latin and latin-ext woff2 in `assets/fonts/`, each family's OFL licence beside it |
| Node | 26 (the current LTS), set in `publish.yml` |
| Hosting | GitHub Pages, legacy branch source: `gh-pages`, `/` |

Not an app: none of `.baseline/app-development.md` applies, and nothing here is hosted on the homelab platform.

## Structure

```text
_config.yml              site settings, the homepage collection, the social links
_homepage/               one file per section of the page, in front-matter order
                         (order: N; status: live | draft | off; section_title: the label; element: header | footer, default section)
_layouts/default.html    renders the live sections (in development, every section not "off")
_includes/header.html    <head>: meta, font preloads, CSS, jekyll-seo-tag
_data/weblinks.yml       the Elsewhere section's links (name, url)
_data/*.json             fetched at build time, gitignored: ejnet.json (the essays feed), github.json (repos)
assets/css/main.css      Tailwind, the @font-face rules, the v15 tokens and text roles
assets/fonts/            the self-hosted fonts and their licences
index.md                 the page itself (layout: default)
.github/workflows/       publish.yml (build and deploy), ci.yml (the ci check)
```

## Commands

```bash
bundle install && npm ci
# the build-time data, as publish.yml fetches it:
curl -fsSL -o _data/ejnet.json https://www.edwardjensen.net/feed.json
curl -fsSL -o _data/github.json "https://api.github.com/users/edwardjensen/repos?per_page=100"
bundle exec jekyll serve      # development: shows draft sections too
JEKYLL_ENV=production bundle exec jekyll build
# without Ruby 4 on the Mac, build in a container (named volumes keep its Linux node_modules and gems off the Mac's):
docker run --rm -v "$PWD":/site -v ghio_nm:/site/node_modules -v ghio_bundle:/usr/local/bundle -w /site -e JEKYLL_ENV=production ruby:4.0 bash -c 'apt-get update -qq && apt-get install -y -qq nodejs npm && npm ci --omit=dev && bundle install && bundle exec jekyll build'
```

## CI/CD

- **`ci`** (`ci.yml`, on pull requests): gitleaks over the whole history, ShellCheck when a shell script changes, and the baseline's docs, Dependabot-coverage and repo-rules checks. It doesn't build the site.
- **`publish.yml`** (push to `main`, daily schedule, manual): installs the gems through setup-ruby's `bundler-cache` and the npm packages with `npm ci --omit=dev`, writes `_data/buildinfo.yml`, fetches the essays feed and the repo list with `curl -fsSL` (so an HTTP error fails the step instead of writing an error page into `_data`), builds with `JEKYLL_ENV=production` and pushes `_site` to `gh-pages` with `GITHUB_TOKEN` (hence `contents: write`). A failed fetch fails the run, and the live site stays at the last good build.
- **Dependabot** keeps the Actions, npm and bundler dependencies current. Bumped by hand: `.ruby-version`, the Node version in `publish.yml`, and the gitleaks and ShellCheck versions and checksums in `ci.yml`.

## Testing

No tests: the page is checked by building it and looking at it, at phone (390px) and desktop widths in light and dark mode, and with pa11y (WCAG2AA) against the built page. `ci` checks only the repo's hygiene.

## Known limitations

- The essays feed (`/feed.json`) has the 10 newest essays and no image alt text, so the cards' images are decorative (`alt=""`) beside their titles. edwardjensen.net publishes no photos feed, so the page has no photos section.

## Rules specific to this repo

- **Issues and the board:** this repo's own work goes in its issues (working agreement §3 says where everything else goes); the project board is *Homelab*.
- **No Copilot instructions file:** `.github/copilot-instructions.md` was retired on 2026-12-01 and is listed in `.baseline-skip`, so a `--seed` sync doesn't bring it back. Claude Code reads this file, and other agents read `AGENTS.md`, which points here. Instructions for any tool go in this file, not in a tool-specific copy.
- **No release-tag rulesets:** nothing here is tagged as a release, so `.baseline-skip` also lists `release-tags-create.json` and `release-tags-immutable.json`; "Protect main" is the repo's only ruleset.
- **`gh-pages` is build output**, written only by `publish.yml`; never edit or branch from it. The "Protect main" ruleset covers `main` only, so the workflow can push there.
- **The design follows edwardjensen.net.** Colour values, typefaces and text roles are copied from the site's current design language (its `src/styles/global.css`); when the site's tokens change, change them here. Fonts are self-hosted, never loaded from a CDN, and only the faces the page uses are vendored.
- **A new section** is a `.html` file (not `.md`, so kramdown leaves its markup alone) in `_homepage/` with `order`, `status` and `section_title`; set `status: draft` to see it in development without publishing it.
- **Only the site's own files are published:** Jekyll copies every path not starting with `_` or `.`, so a new top-level file or folder that isn't part of the page (docs, scripts, tooling) goes in `_config.yml`'s `exclude` in the same change.
- **Data a section needs at build time** is fetched in `publish.yml`'s *Generate build info* step into a gitignored `_data/*.json`, never committed.

## Shared rules

The rules below are verbatim copies from [`github-baselines`](https://github.com/edwardjensen/github-baselines), kept in sync by its `scripts/sync-baseline.sh`; don't edit them here.

@.baseline/working-agreement.md
@.baseline/platform.md
@.baseline/claude-code.md

## Memory

@.claude/memory/MEMORY.md
