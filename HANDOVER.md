# Mini-MBA: Cyber expert to C-level advisor — handover

A case course in business fluency for a senior cyber expert moving into strategy consulting. 17 click-through cases, 109 concept cards, a searchable concept library and a final "unscripted boardroom". Built as an offline progressive web app (PWA) for GitHub Pages, in the same way as the Pompeii and Herculaneum guide.

Version: 2026-12-02-2

## What is in this folder

| File | Purpose |
| --- | --- |
| `index.html` | The whole course: start page, 17 cases, concept library, boardroom |
| `fonts.css`, `fonts/` | Newsreader and Public Sans, bundled for offline use (SIL Open Font License, licences included) |
| `manifest.json` | Makes the course installable as an app (name, colours, icons) |
| `sw.js` | Service worker: stores everything on the device so the app works offline |
| `icons/` | App icons: white doctoral hat with a blue tassel on navy |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Publish on GitHub Pages (browser only, no scripts)

1. On github.com, create a new repository, for example `mini-mba`, separate from the Pompeii guide. GitHub Pages on a free account needs a **public** repository.
2. Choose "uploading an existing file", drag in the **contents** of this folder (not the folder itself), including the `fonts` and `icons` folders, and commit. The hidden file `.nojekyll` may not show in your file browser; it is optional.
3. Settings → Pages → Source "Deploy from a branch", branch `main`, folder `/ (root)`, Save.
4. After a minute or two the course is live at `https://<your-user>.github.io/mini-mba/`.

## Install on a phone or laptop

- iPhone/iPad: open the link in Safari → Share → "Add to Home Screen".
- Android: open in Chrome → menu → "Install app" (or "Add to Home screen").
- Laptop: Chrome or Edge show an install icon in the address bar.

Open it once while online; from then on it works offline. Progress is saved on that device only.

## What works offline, and what doesn't

- All 17 cases, the concept cards, the library and progress tracking work fully offline.
- The optional "Get feedback" buttons in the cases and the live boardroom need an AI. In the app they fall back automatically: the cases show a model answer, and the boardroom offers "Copy the boardroom prompt" to paste into any AI chat.

## Updating the course later

1. Replace `index.html` in the repository with the new version.
2. In `sw.js`, change the line `const VERSION = "2026-12-02-2";` to a new value, for example `"2027-01-15-1"`, and commit.
3. Installed apps pick up the new version the next time they are opened online (sometimes it needs a second opening).

If only `sw.js` is unchanged, devices may keep showing the old cached course, so always change VERSION.

## Differences from the private Claude versions

- Named "Mini-MBA" instead of "Micro-MBA".
- In case 9 (CrowdStrike, part 2), "Birgit" is replaced by "your colleague", because the GitHub Pages site is public.
- New start page with the cases as selectable tiles in four themes: Reading the numbers; Costs, deals and dependencies; Investment decisions; Strategy and value.

The private versions published in Claude are unchanged.

## Rebuilding

The build sources (case data, start page, build script) are kept separately in `mini-mba-build`. Rebuilding requires running a script, so ask Claude to do it in a chat and hand back a new `index.html` and `sw.js`.
