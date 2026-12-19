# AGENTS.md

Follow this file on every change to jereme.xyz, including Grok Build on desktop, in the TUI or CLI, and in cloud agents.

## What this repo is

A static site. There is no package manifest, bundler, or app server. Live pages are the HTML at the repo root, styled by `style.css`, with shared behavior in `site.js`. `CNAME` is `jereme.xyz`.

`*.md` is excluded from the Pages artifact, so this file and `SECTION-UPDATES.md` are not published.

## Deployment and branch safety

A push to `main` deploys directly to live GitHub Pages at https://jereme.xyz.

The only workflow is `.github/workflows/pages.yml` (`Publish site and refresh Substack`). It runs on every push to `main` and on `workflow_dispatch`. It does not run on a schedule. `cancel-in-progress` is false, so a second push does not cancel a deploy already in progress.

On each run it:

1. Checks out the repo and sets up Python 3.12.
2. Runs `python scripts/update_substack.py index.html`. That script rewrites the single `<article class="latest-post">` in the workflow workspace from `https://jeremedotxyz.substack.com/feed`. It does not commit the result. It stops the job if that block is missing or duplicated. If the feed is unreachable, it leaves the article already saved in `index.html` and warns that freshness is not confirmed.
3. Copies the site into `_site` with `rsync`, excluding `_site/`, `.git/`, `.github/`, `scripts/`, `tests/`, `*.md`, and `.DS_Store`.
4. Uploads the Pages artifact and deploys with `actions/deploy-pages@v5`, up to 3 attempts.

Always work on a feature branch. Preview locally before opening a pull request into `main`. Do not push straight to `main`.

## Hands-off guardrails

Do not change live site functionality, existing layout, or the weekly Monday update workflow or format unless Jer explicitly asks for that specific change.

Leave these alone unless the task names them:

- Markup, navigation, the vinyl game in `index.html`, the mobile menu, the theme toggle, and the layout in `style.css` and `site.js`. The contact form only opens a mailto draft to `jeremedotxyz@gmail.com`.
- Venture redirects (`drift.html`, `pine.html`, `nrthrn.html`, `fwr.html`, `fw-r.html` all refresh to `work.html`), plus `work.html`, `about.html`, `contact.html`, `privacy.html`, and `terms.html`.
- Alternate pages `index2.html` and `indexxxx.html`, and the nested `site/` tree. The live site is the repo root.
- `.github/workflows/pages.yml` and `scripts/update_substack.py`.
- `SECTION-UPDATES.md`.

### Weekly Monday update

Monday updates are content commits, titled like `Monday update …`. The recent ones edit only `index.html` and `listening-archive.html`: a new listening rotation, plus on my radar, podcasts, and audiobooks. Keep that shape.

Date rules live in `SECTION-UPDATES.md`. Short version:

- Put the date directly under the section title and before the description, in a `section-updated` paragraph with a `<time>` element.
- Update only the section whose content changed. Use the real date in America/Los_Angeles. Keep the visible date and the `datetime` attribute in sync.
- Do not bump a date for a deploy, a typography or layout change, or an edit in another section.
- Radar, listening, podcasts, audiobooks, templates, and repositories each have their own date.
- Substack shows the article publication date, labeled `latest on substack` inside `.latest-post`. The deploy script rewrites that block. It is not a `section-updated` date.
- Listening stays at five songs. Before replacing them, copy the outgoing rotation into `listening-archive.html` under its original date, and skip the copy if that date is already there.
- "where i hide all the bodies." (`#repositories`) stays at exactly five entries. Add the new repository first, remove the last, and change only the repositories date.

After a content change is on `main`, check the dates and the new copy on https://jereme.xyz.

## Design

Scandinavian minimalism, with editorial restraint. The site already has the look: white paper, near-black ink (`#171717`), hairline rules, Helvetica, and wide margins. `.site` max-width is 1088px, or 1120px from 1500px up (`style.css`). Personality is specific and quiet. The vinyl game and a dry aside belong. Extra chrome does not.

Match the page that is already there. Skip startup hype, gradient heroes, and generic personal-brand layouts. Leave the light theme and `html[data-theme="dark"]` as they are unless Jer asks.

## Copy and voice

Write the way the homepage already sounds: lowercase, conversational, deadpan.

- "hi, i’m jer."
- "i make things. and then talk about them here."
- "not a ranking. that would require a committee, and i don't want one."

No corporate jargon. No fake enthusiasm. No cheerleading punctuation. Use an em dash only when the sentence actually needs one. Keep sentences short. If a line could sit on any other personal site, rewrite it until it sounds like Jer.

Proper nouns stay themselves (artist names, product names, LiDAR). The Substack script lowercases excerpts and then restores `LiDAR`.

## Local preview

From the repo root:

```bash
python3 -m http.server 8000
```

Open http://localhost:8000. This serves the committed files. It does not refresh Substack. That happens only in the Pages workflow on `main`.

Before opening a pull request:

- Click every link you added or edited, including in-page anchors and off-site links.
- Check the homepage and any other page you touched at desktop width and at the real layout breakpoints in `style.css` (800px and 580px).
- If a dated section changed, confirm the visible date, the `datetime` value, and that every other section kept its old date.
- Confirm `git status` lists only the files the task asked for.

## Scope

Do the change Jer asked for, and nothing next to it. Do not tidy nearby copy, spacing, dates, or sections on the way through.
