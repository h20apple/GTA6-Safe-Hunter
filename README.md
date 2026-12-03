# Leonida Collectibles

An unofficial, mobile-friendly companion guide for finding in-game safes, combinations and location clues in Grand Theft Auto VI.

**[Open the app](https://h20apple.github.io/GTA6-Safe-Hunter/)**

> Community guide — contains potential story spoilers. Codes and locations are reported by third parties and have not all been independently tested. This project is not affiliated with Rockstar Games or Take-Two Interactive.

## Features

- 45 initial safe entries in a searchable database.
- Search by safe name, region, combination or location clue.
- Filter by region, opened/unopened status, reported, disputed, mission or random codes.
- Copy combinations, including leading zeroes.
- Mark safes as opened and track completion.
- Progress saved locally in your browser, without an account.
- Location screenshot galleries with captions and source links when available.
- Image search links when a verified screenshot is unavailable.
- Last database update date, update history and recent discovery indicators.
- Manual refresh, automatic refresh hourly while open, and refresh when returning to the app.
- Cached database fallback if a network request fails. Full offline app launch is not guaranteed.

## How to use

1. Open the app in your browser.
2. Search for a safe or choose its region.
3. Read the location clue and view any available screenshots.
4. Copy the combination or follow the clue for a random safe.
5. Mark the safe as opened after collecting its contents.

On iPhone, open the website in Safari and choose **Share → Add to Home Screen**. Progress is specific to the browser/device and may be lost if website data is cleared.

## Understanding safe statuses

| Status | Meaning |
| --- | --- |
| Reported | A community-reported combination; not necessarily verified. |
| Disputed | Conflicting codes or uncertain location details. |
| Mission | Reported to be associated with a mission. |
| Random | Reported to use a variable combination; look for the current in-game clue. |

These labels are guide classifications, not guarantees. Screenshots and source links should be checked against the actual game.

## Daily updates

A separate ChatGPT scheduled research task is intended to check for new safe locations and code corrections daily at 06:00 UK time, cross-check sources and update `safes.json` when reliable changes are found. It is not a GitHub Actions workflow and depends on the maintainer's connected GitHub access and task availability. Successful execution has not yet been independently verified. The browser refreshes the published database; it does not itself search the web.

Screenshot display is implemented, but verified location photographs have not yet been populated in the initial database. The existing daily task has not been confirmed to collect photographs.

## Project structure

| File | Purpose |
| --- | --- |
| `index.html` | Responsive interface, filters, progress tracking and screenshot rendering. |
| `safes.json` | Safe entries, update date and history. |
| `README.md` | Project documentation. |

The app uses plain HTML, CSS and JavaScript. No build tools, paid API keys or database server are required for the website.

## Hosting

For GitHub Pages, open repository Settings → Pages, select Deploy from a branch, then select `main` and `/ (root)`. Save and wait for deployment. The live deployment has not yet been independently tested.

For local development, clone the repository and run `python3 -m http.server 8000` from its root, then open `http://localhost:8000`. Opening the HTML file directly may prevent the JSON database from loading.

## Database format

The root JSON object contains `updated` (date), `history` (array of update descriptions) and `safes` (array of entries). Each entry uses a stable unique `id`, `name`, `area`, `code` (string), `status` and `clue`. Optional fields include `added` (ISO date), `source` (HTTPS guide URL), and `images` (array of objects with HTTPS `url`, `caption` and optional HTTPS `source`).

Keep existing IDs unchanged to preserve completion progress. Keep codes as strings to preserve leading zeroes. Do not add fabricated screenshots or guess missing combinations.

## Contributing

Use [GitHub Issues](https://github.com/h20apple/GTA6-Safe-Hunter/issues) to report missing safes, incorrect codes, broken links or bugs. Include the location, mission if applicable, exact code or clue, and a reliable source or gameplay screenshot you have permission to share. Pull requests are welcome.

## Privacy and costs

No login is required. Completion progress and cached guide data are stored in the browser. External image hosts and search links may receive ordinary web request information. Public GitHub Pages hosting is intended to be free; the separate research task depends on the maintainer's ChatGPT access and usage limits.

## Disclaimer

This is an unofficial fan project for fictional in-game safes only. Grand Theft Auto and related game assets belong to their respective rights holders. No claim is made that the guide is complete or that every code is correct. No open-source license has been specified in this repository; public visibility alone does not grant a license to redistribute its contents.

## Watch Hunter

Select the Watches tab to browse 29 reported luxury watch models out of 34. Search by model or location, open linked community guides and game maps, and mark watches collected. Progress is stored separately from safes. The `watches.json` database contains stable IDs, names, regions, clues and source/map links. Some entries currently have county-level information only; five models remain unlisted. The safe updater does not yet maintain this separate database.

## Interactive Map

The Interactive Map tab uses the [IGN Leonida interactive map](https://www.ign.com/maps/gta-6/leonida). Use IGN's own filters for available collectible categories. The app attempts to embed the map and provides a direct link if embedding is blocked. Map availability, marker coverage and controls depend on IGN; progress is not synchronized with the app. No IGN map artwork or coordinates are copied into this repository. Embedding and live deployment have not been verified.
