# Changelog

Changes to the AMBSAAS website, including work done outside the code. Newest first.

## 2027-01-01 - Converter renamed

- Renamed `scripts/drive_to_hugo.py` to `scripts/drive_to_content.py` and removed its references to Hugo, which this site
  no longer uses. The workflow, README and code comments point to the new name. How Docs are converted has not changed.

## 2027-01-01 - Everything moves into this repository

- Moved the Next.js site here from `jondoblados/poc` (branch `poc2`, commit `e9f4bd0`), as a clean copy without its history.
- Moved the Google Docs converter and the published content here from `jondoblados/poc` (branch `main`, commit `bbb6706`).
- Replaced `deploy.yml` with one workflow, `publish.yml`: read Google Drive, commit content, build with Next.js, deploy
  to `/ambsaas/`, comment on the Docs. This repository no longer reads from `jondoblados/poc`.
- Doc comments now link to `/ambsaas/`. Saved page addresses were updated so the move does not re-comment on every Doc.
- `gcp_setup.sh` now gives this repository access to Google Drive.
- Removed the footer link to the Hugo POC.
- Fixed: the Resources section (main page, Professional Services, Student Mentoring) now appears on `/ambsaas/`. It had
  been missing because `poc` ignored any folder named `resources/`, a Hugo setting, so its content was never committed.

Outside the code:

- Backed up `jondoblados/poc` (all branches, live pages, settings) to `~/Perplexity/backups/poc-2027-01-01` on Jon's Mac.
- Gave this repository access to Google Drive (Google Cloud provider `ambsaas-repo`) and set its three repository variables.
- Turned off the Drive sync in `poc`, then confirmed a Doc edit reached `/ambsaas/` with a single "Published" comment.
- Deleted `jondoblados/poc`. `https://jon.doblados.net/poc/` is offline, so links to it in older Doc comments no longer work.
- Removed the old Google Cloud provider `poc-repo`, which had let `poc` sign in to Google Drive.
