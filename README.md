# soydononega.github.io

Home, privacy and terms pages for GSync, the Obsidian plugin that syncs José's four vaults (Academic, Developer, Personal, Professional) between Google Drive and the iPad. GitHub Pages serves them at https://soydononega.github.io/.

## What GSync is for

- On the Mac, Drive for desktop mounts `My Drive/Obsidian` and Obsidian opens the vaults from it. GSync is not used there.
- On the iPad there is no Drive for desktop and Obsidian cannot open a Drive folder. GSync (Obsidian plugin) syncs each vault both ways with `My Drive/Obsidian/<Vault>` through the Drive API.
- To use the Drive API, GSync needs an OAuth client of its own: Google Cloud project `obsidian-gsync-514115`.

## Why these pages exist

- The OAuth app is published (In production since 2026-11-08). In testing mode the refresh token expires after 7 days and the iPad would need a new sign-in every week.
- To publish an OAuth app, Google asks for a home page and a privacy policy. These are those pages.
- If they go offline, sync keeps working day to day, but the consent screen no longer meets Google's rule: Google could flag it or send the app back to testing mode, and any change to the consent screen would be blocked.

## Why this repo is public

- On the GitHub Free plan, Pages serves a site only from a public repo. A private repo would take the pages offline.
- It is safe: the repo holds no notes, no tokens and no client secret. Nobody can read the vaults or the Drive with what is here.
- The only Drive access lives in the plugin's `data.json` on the iPad (the refresh token). It was never in this repo and `.gitignore` excludes `data.json` and `*.secret`. Never commit either.
- What it does show: how the sync is set up, the Google Cloud project ID and the vault names.
- If the iPad is lost: revoke GSync's access in the Google account (Security → Third-party apps).

## Layout

- `index.html`, `privacy.html`, `terms.html`, `style.css` — the site.
- `gsync/README.md` — full GSync setup notes (moved from the deleted repo `obsidian-gsync`, 2026-12-06). Not published on the site.
- `_config.yml` — keeps `README.md` and `gsync/` off the site.
