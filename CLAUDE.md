# CLAUDE.md

> **Standing instruction: keep this file current.** It describes this repo **as it is now**, in one file. Every change that alters what's written here updates it **in the same PR**; a stale spec is a bug, so if you find it wrong, fix it before continuing. Unbuilt things are marked *(planned)*. Lessons go in as rules, in the PR that learned them.

**Last updated:** 2026-12-01 (retrofitted to github-baselines v16: this spec, the `ci` check, Dependabot for Actions, npm and bundler, the GitHub rules as code; every dependency brought to its latest release: Ruby 4.0, Node 26, the gems, Tailwind 4.3 and the Actions, pinned by SHA; the repo's own docs and scripts kept out of the site)

## What edwardjensen.github.io is

Eddie's one-page personal landing page at <https://edwardjensen.github.io>: a short bio, his recent blog posts, photos and GitHub activity, a newsletter sign-up and his social links. A static Jekyll site, rebuilt daily so the feeds it pulls stay fresh, and served by GitHub Pages.

**Scope guardrail:** this is a single static landing page that points elsewhere, not a blog, a CMS or an app. A request that would make it one is rejected, not built smaller; content belongs on the sites this page links to.

## Where things stand

| State | What |
|---|---|
| ✅ Current | Published from the `gh-pages` branch by `publish.yml` on every push to `main` and daily at 17:30 UTC. |
| ❓ Undecided | The daily publish fails while `micro.edwardjensen.net` doesn't resolve: the photos feed `curl` exits non-zero and stops the build (see *Known limitations*). |

## Stack

| Part | Choice |
|---|---|
| Ruby | from `.ruby-version` |
| Site generator | Jekyll (`Gemfile`, `Gemfile.lock`), with `jekyll-postcss-v2` and `jekyll-seo-tag` |
| CSS | Tailwind CSS 4 through PostCSS (`package.json`, `postcss.config.mjs`) |
| Node | 26 (the current LTS), set in `publish.yml` |
| Hosting | GitHub Pages, legacy branch source: `gh-pages`, `/` |

Not an app: none of `.baseline/app-development.md` applies, and nothing here is hosted on the homelab platform.

## Structure

```text
_config.yml              site settings, the homepage collection, the social links
_homepage/               one file per section of the page, in front-matter order
                         (order: N; status: live | draft | off; boxed: false for no frame)
_layouts/default.html    renders the live sections (in development, every section not "off")
_includes/header.html    <head>: meta, CSS, Alpine.js
_data/weblinks.yml       the social links section
_data/redirects.yml      short URLs, rendered into _redirects (see Known limitations)
_data/*.json             fetched at build time, gitignored: ejnet.json (blog feed), github.json (repos), microphotos.json (photos)
_drafts/                 sections not on the page
index.md                 the page itself (layout: default)
.github/workflows/       publish.yml (build and deploy), ci.yml (the ci check)
```

## Commands

```bash
bundle install && npm ci
# the build-time data, as publish.yml fetches it:
curl -o _data/ejnet.json https://www.edwardjensen.net/feed.json
curl -o _data/github.json https://api.github.com/users/edwardjensen/repos
curl -o _data/microphotos.json https://micro.edwardjensen.net/photos/index.json
bundle exec jekyll serve      # development: shows draft sections too
JEKYLL_ENV=production bundle exec jekyll build
```

## CI/CD

- **`ci`** (`ci.yml`, on pull requests): gitleaks over the whole history, ShellCheck when a shell script changes, and the baseline's docs, Dependabot-coverage and repo-rules checks. It doesn't build the site.
- **`publish.yml`** (push to `main`, daily schedule, manual): installs the gems through setup-ruby's `bundler-cache` and the npm packages with `npm ci --omit=dev`, writes `_data/buildinfo.yml`, fetches the three feeds, builds with `JEKYLL_ENV=production` and pushes `_site` to `gh-pages` with `GITHUB_TOKEN` (hence `contents: write`). A failed fetch fails the run, and the live site stays at the last good build.
- **Dependabot** keeps the Actions, npm and bundler dependencies current. Bumped by hand: `.ruby-version`, the Node version in `publish.yml`, and the gitleaks and ShellCheck versions and checksums in `ci.yml`.

## Testing

No tests: the page is checked by building it and looking at it. `ci` checks only the repo's hygiene.

## Known limitations

- `micro.edwardjensen.net` doesn't resolve, so every publish fails at the photos fetch until the feed returns or the section and its fetch are removed.
- `_redirects` is Netlify/Cloudflare Pages syntax; GitHub Pages ignores it, so the short URLs in `_data/redirects.yml` don't redirect.

## Rules specific to this repo

- **Issues and the board:** this repo's own work goes in its issues (working agreement §3 says where everything else goes); the project board is *Homelab*.
- **`gh-pages` is build output**, written only by `publish.yml`; never edit or branch from it. The "Protect main" ruleset covers `main` only, so the workflow can push there.
- **A new section** is a file in `_homepage/` with `order`, `status` and `section_title`; set `status: draft` to see it in development without publishing it.
- **Only the site's own files are published:** Jekyll copies every path not starting with `_` or `.`, so a new top-level file or folder that isn't part of the page (docs, scripts, tooling) goes in `_config.yml`'s `exclude` in the same change.
- **Data a section needs at build time** is fetched in `publish.yml`'s *Generate build info* step into a gitignored `_data/*.json`, never committed.

## Shared rules

The rules below are verbatim copies from [`github-baselines`](https://github.com/edwardjensen/github-baselines), kept in sync by its `scripts/sync-baseline.sh`; don't edit them here.

@.baseline/working-agreement.md
@.baseline/platform.md
@.baseline/claude-code.md

## Memory

@.claude/memory/MEMORY.md
