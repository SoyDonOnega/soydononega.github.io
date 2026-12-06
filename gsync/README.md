# GSync setup notes

How the four Obsidian vaults sync between Google Drive and the iPad with the GSync plugin. Set up 2026-11-08. These are the setup notes only: no plugin code, no tokens, no client secret. Moved here from the deleted repo `obsidian-gsync` on 2026-12-06.

## Plugin

- GSync 1.0.4 ([dg0988/ObsidianGSync](https://github.com/dg0988/ObsidianGSync)), MIT licence. It is a young project (14 commits) and Obsidian staff have not reviewed it.
- Why this one: it was picked from about 30 Drive plugins. It works on a Drive folder that already exists, runs next to Drive for desktop, and needs no server between the iPad and Drive.
- On the Mac, Drive for desktop syncs the vaults. GSync is not used there.

## How it runs on the iPad

- Each vault is a local vault in Obsidian's own storage, not in iCloud. It syncs both ways with `My Drive/Obsidian/<Vault>`.
- GSync syncs when the vault opens and every 10 minutes while it stays open.
- Deleted files go to the trash.
- `.obsidian` and hidden folders never sync. GSync skips files over 25 MB and skips `.gdoc`, `.gsheet` and `.gslides` files.
- iOS gives Obsidian no background sync. Only the vault that is open syncs; another vault catches up when it is opened. The cable is not needed.
- The four vaults share one refresh token.

## Vaults

- **Developer:** the whole vault was pushed first, and its sync was tested.
- **Academic, Professional and Personal:** only `.obsidian` was pushed: a copy of the Developer config without `workspace-mobile.json`. Each vault has its own `remoteFolder` (`Obsidian/<Vault>`) and an empty `state`. GSync downloads the notes the first time the vault is opened. On that first open, turn off Restricted mode.
- First syncs on 2026-11-08: Developer 2,871 files, Academic 29, Professional 20, Personal 25.

## Google Cloud

- Project: `obsidian-gsync-514115`, on José's Google account.
- Drive API is on. The consent screen is External, with José as a test user.
- GSync uses the **Desktop** OAuth client `GSync Desktop`. The Web client `GSync iPad` has no redirect URI and can be deleted.
- The client secret is not stored on the Mac. To get one, make a new secret in the console.
- **Published (In production) 2026-11-08.** Because of this, the refresh token does not expire after 7 days (the token response has no `refresh_token_expires_in`).
- Google asked for a home page and a privacy policy. They are at `soydononega.github.io`, served from the root of this repo (home, privacy and terms, no email).
- The app is not verified, so Google shows a warning at sign-in.

## How it was installed without touching the iPad

1. Copy the vault, the plugin and its `data.json` (client, refresh token, folder) over USB into Obsidian's Documents folder:
   `pymobiledevice3 apps push --documents md.obsidian`.
2. Get the token on the Mac with a PKCE flow to `http://127.0.0.1:8765`. José clicked the consent.
3. Close Obsidian before you write the token into the iPad's `data.json`, because the running plugin rewrites `data.json` from memory:
   `xcrun devicectl device process terminate`, then `xcrun devicectl device process launch md.obsidian`.
4. On the iPad, José opened the vault and trusted its plugins.

## Lessons

- **A long first sync needs the screen on.** The first full sync (2,885 files) stopped at 56 files while the screen was off. With Auto-Lock set to Never and Obsidian in front, it continued and finished in about 40 minutes.
- **Do not push a vault over USB again.** Let GSync download it. If a file changes on the Mac after the USB push but before GSync first sees it, GSync reports a conflict. It keeps the iPad copy and saves the Mac copy as `<name> (conflict <date>).md`. On 2026-11-08 this put an old version of a note back in place; it was restored from the conflict copy. After the first sync each file has a saved state, so normal edits do not conflict.
- **Test 2026-11-08:** a note written on the Mac reached the iPad, and an edit on the iPad came back to the Mac (about 23 minutes, during the first full sync).
