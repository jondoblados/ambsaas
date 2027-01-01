# Changelog

Changes to the AMBSAAS website, including work done outside the code. Newest first.

## 2027-01-01 - Everything moves into this repository

- Moved the Next.js site here from `jondoblados/poc` (branch `poc2`, commit `e9f4bd0`), as a clean copy without its history.
- Moved the Google Docs converter and the published content here from `jondoblados/poc` (branch `main`, commit `bbb6706`).
- Replaced `deploy.yml` with one workflow, `publish.yml`: read Google Drive, commit content, build with Next.js, deploy
  to `/ambsaas/`, comment on the Docs. This repository no longer reads from `jondoblados/poc`.
- Doc comments now link to `/ambsaas/`. Saved page addresses were updated so the move does not re-comment on every Doc.
- `gcp_setup.sh` now gives this repository access to Google Drive.
- Removed the footer link to the Hugo POC.
- Outside the code: backed up `jondoblados/poc` (all branches, live pages, settings) to
  `~/Perplexity/backups/poc-2027-01-01` on Jon's Mac, ahead of deleting that repository.
