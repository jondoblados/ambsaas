# ambsaas: Google Docs → Next.js → GitHub Pages

The AMBSAAS website, live at **https://jon.doblados.net/ambsaas/**. Content is edited in Google Docs; the site is a
Next.js (React) app exported as static files. This repository holds all of it: converter, content, site and deployment.

## How it works

`.github/workflows/publish.yml` runs every 15 minutes 08:00-24:00 SGT, daily at 00:10 SGT, on every push to `main`, or
from **Actions > Publish from Google Drive > Run workflow**:

```
Google Docs (Drive LIVE folder)
  1. scripts/drive_to_hugo.py build   Docs → content/ + data/, committed to main (audit trail and rollback)
  2. skip the rest if this commit is already live (scheduled runs only; reads /ambsaas/build.json)
  3. npm ci && npm run build
       scripts/prepare-images.mjs     images → WebP (max 1200 px) + JPG social previews, with dimensions
       lib/content.ts                 reads front matter + Markdown, renders and sanitises HTML (raw HTML dropped)
       app/                           React layouts: home, pages, sections with drop-down menus, posts, RSS
  4. deploy to GitHub Pages → /ambsaas/
  5. scripts/drive_to_hugo.py comment "Published: <link>" or "Could not publish: <reasons>" on each changed Doc
```

Do not edit `content/` or `data/` by hand: the next run overwrites them from Google Drive. The converter keeps its
original name; its output format (Markdown with front matter) is what `lib/content.ts` reads.

## Google Drive access

GitHub signs in to Google with Workload Identity Federation, so no keys are stored. `scripts/gcp_setup.sh` sets this up
for the `main` branch of this repository only. Repository variables: `GCP_WIF_PROVIDER`, `GCP_SERVICE_ACCOUNT` and
`LIVE_FOLDER_ID`. While they are unset, the Drive steps are skipped and the committed content is published.

## Develop locally

```bash
npm ci
npm run dev                     # http://localhost:3000/ambsaas/
npm run build                   # static site in out/
BASE_PATH= npm run build        # build for a domain root (e.g. a future production host)
```

Run `git pull` first to get the latest Drive content.

## Templates and the Home Doc

Drive templates live in `MBSAAS POC Web - DRAFTS/00 Help & Templates` (Page, Event, News, Member Spotlight,
Post and Home Page templates, plus "Templates Guide (read me)"). They hold content only; layout and styling stay in this code.

- `lib/home.ts` reads the optional `LIVE > Pages > Home` Doc (`content/home/index.md`): one Heading 1 per home
  section with a `Field | Value` table. Missing sections or blank values fall back to the built-in copy. The Home Doc
  has no page of its own.
- Template hints in brackets that start with Insert, Optional, Delete, Paste or Leave are dropped when rendering, as is
  an "(optional ...)" suffix on headings (`dropTemplateHints` in `lib/content.ts`).
- `templates/` holds the placeholder pictures used by the Page Template.

See [CHANGELOG.md](CHANGELOG.md) for what changed and when.
