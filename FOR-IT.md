# OpenTrak — summary for IT

OpenTrak is a construction scheduling tool (critical path method). It is a **single HTML file** that runs in Chrome, Edge, Firefox or Safari. There is no installer, no server, no database and no user accounts.

## Where it runs

Either of these:

- **A copy of `opentrak.html` on a network share or the PC**, opened in the browser. Updating it means replacing that one file.
- **The GitHub Pages site** (`https://stevelindgren.github.io/OpenTrak/`), a static page with no server-side code.

## Data

| What | Where it lives |
|---|---|
| Schedules (project files, `.json`) | Wherever the user saves them: their PC or the shared drive |
| PDFs and CSV exports | Wherever the user saves them |
| Autosave and the recent-projects list | The browser's own storage (localStorage) on that PC, for that user |
| User's name ("saved by"), office template, theme | The browser's own storage on that PC |
| Permission to save back to a file the user opened | The browser's own storage (IndexedDB). The browser asks the user before allowing it |

Nothing is uploaded or sent anywhere. Clearing the browser's site data removes autosaves but not saved files.

## Network and security

- **No network access.** The app's Content-Security-Policy sets `connect-src 'none'`, so the browser itself blocks any network request from the page. It loads no external scripts, fonts or images; everything is inside the one file.
- **Opened files are treated as untrusted.** Every project or template file is rebuilt field by field: types are checked, lengths and counts are capped, dates are validated and unknown fields are dropped. Files over 50 MB are refused.
- **No unescaped HTML and no `eval`.** Text from files or users is escaped before display.
- **CSV exports** neutralize cells starting with `= + - @` so Excel won't run them as formulas.
- **File access** uses the browser's standard file picker (File System Access API in Chrome and Edge). The page can only read or write a file the user picked, and the browser asks before writing.
- **Dependencies** are pinned and bundled at build time: jsPDF 2.5.2 (MIT), nspell 2.1.5 (MIT) with the SCOWL en_US dictionary (MIT/BSD), IBM Plex Sans and Carlito fonts (SIL OFL 1.1).
- **Source code** is public under the MIT license: https://github.com/stevelindgren/OpenTrak

## What it does not do

No sign-in, user roles or audit trail: each person works on files they control, with the same protections as any other document on the share (folder permissions, backups). A shared multi-user server version is on the roadmap but is not part of this.
