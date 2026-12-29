# Kodi Media Manager

A simplified [tinyMediaManager](https://www.tinymediamanager.org/)-style tool for [Kodi](https://kodi.tv/). It scans your movie and TV folders, looks up each title on [The Movie Database (TMDB)](https://www.themoviedb.org/), and writes Kodi-compatible **NFO files** and **artwork** (posters, fanart, season posters) right next to your media.

Kodi then reads that local metadata with its **"Local information only"** scraper. The app never talks to Kodi directly — it just prepares the files on disk, so your library is portable and works offline.

Windows desktop app, built on Electron.

---

## Contents
- [What it does](#what-it-does)
- [Getting a TMDB API token](#getting-a-tmdb-api-token)
- [First run](#first-run)
- [How scanning works](#how-scanning-works)
- [How scraping works](#how-scraping-works)
- [Fixing wrong or missing matches](#fixing-wrong-or-missing-matches)
- [Shows numbered differently on TMDB](#shows-numbered-differently-on-tmdb)
- [Loose movie files](#loose-movie-files)
- [Folder layout it expects](#folder-layout-it-expects)
- [What gets written](#what-gets-written)
- [Pointing Kodi at your library](#pointing-kodi-at-your-library)
- [Known limitations](#known-limitations)
- [Building from source](#building-from-source)
- [FAQ / troubleshooting](#faq--troubleshooting)

---

## What it does

- **Scan** your movie and TV source folders to find what you have.
- **Import** any existing NFO files (e.g. from a previous tinyMediaManager library) without overwriting them — they're marked done and left alone.
- **Scrape** new items from TMDB, auto-matching by title and year, and write Kodi NFOs + artwork.
- Send anything ambiguous to a **Review Queue** so you can pick the right match by hand.
- Let you **re-match** or **re-scrape** any item, **re-scan** a single show for new episodes, **edit metadata by hand**, **rename** files to the naming convention, and tidy **loose** movie files into folders.

It does **not** transcode anything, read media details (codecs/resolution), or modify Kodi — it only writes metadata files. Renaming your media is supported but never automatic: it only happens when you explicitly trigger it on an item, and it never deletes anything.

---

## Getting a TMDB API token

The app needs a free TMDB **API Read Access Token** to look up titles. This is a one-time setup.

1. **Create a TMDB account** at <https://www.themoviedb.org/signup> (free).
2. Verify your email and sign in.
3. Go to **Settings -> API**, directly at <https://www.themoviedb.org/settings/api>.
4. Request an API key if you don't have one. Choose **"Developer"**, accept the terms, and fill in the short form. For "Type of Use" you can pick Personal; the application fields can be basic (name it anything, e.g. "Kodi Media Manager", URL can be `http://localhost`). Approval is instant.
5. On the API settings page you'll now see two credentials:
   - **API Key (v3 auth)** — a short 32-character string.
   - **API Read Access Token (v4 auth)** — a long token starting with `eyJ...`.
6. **Copy the API Read Access Token** (the long `eyJ...` one). That's what this app uses.

> **Which one?** Use the **Read Access Token** (the long `eyJ...` value), not the short v3 API key.

7. In the app, open **Settings**, paste the token into the TMDB token field, and save. The app validates it against TMDB immediately and shows a check mark if it works.

**Your token is stored locally** in a config file on your machine and is never displayed back, shared, or committed anywhere. Treat it like a password. If you ever need to revoke it, you can regenerate it from the same TMDB API settings page.

---

## First run

1. Install and launch **Kodi Media Manager**.
2. **Settings ->** paste your TMDB Read Access Token, save (look for the check mark).
3. **Settings ->** add your **movie** source folder(s) and **TV** source folder(s). You can add several of each; local drives and network/UNC paths both work.
4. Go to the **Movies** or **TV Shows** tab and click **Scan sources**.
5. Click **Scrape new items** to fetch metadata for everything new.
6. Resolve anything in the **Review Queue**.

---

## How scanning works

Scanning is **manual** — click *Scan sources* on the Movies or TV tab when you want it. It finds your media and records it; it does not contact TMDB.

- **Existing NFO = done.** If an item already has an NFO (e.g. migrated from tinyMediaManager), it's parsed, imported, marked done, and never re-scraped or overwritten unless you explicitly re-match it.
- **Replaced videos are followed.** If you swap a movie file for another release, the next scan picks up the new file and tells you when it has no NFO yet; **Force re-scrape** writes one.
- **No NFO = New.** Items without metadata are flagged **New** (an orange badge) and wait for scraping.
- Scanning is **idempotent** and incremental — re-scanning only picks up what's changed. For TV, a re-scan also finds **new episode files** added to shows you already have (handy for weekly releases).
- **Deletions are reconciled.** If you delete a movie folder or a show folder from a source, the next scan of that source removes it from the library (a removed show takes its episodes with it). A TV scan also removes single episodes whose file is gone. This only happens for a source that read cleanly — an offline or unreachable network share never removes anything, and neither does a source that suddenly has no folders at all (you get a warning instead) — and it only ever deletes **library entries**, never your files. The scan summary reports how many were removed.
- Junk is skipped: partial downloads, `sample.*` files, and anything outside the video extension whitelist (`.mkv .mp4 .avi .m4v .mov .wmv .ts`).
- Any files it can't make sense of are listed in a **scan-errors** dialog, grouped so you can tell real problems (unreadable filenames) from harmless noise (scene-release `.nfo` text files, which just become New and get fixed on the next scrape).

---

## How scraping works

Scraping is a separate step (**Scrape new items**) so it never runs unexpectedly. Only one job that changes files or the library runs at a time; if you start another, the app tells you which one is still running. Browsing and searching always work.

- Each New item's folder/filename is parsed into a **title + year** guess and searched on TMDB.
- A confident match (title found, year within a year) is **taken automatically** and its NFO + artwork written.
- Anything ambiguous or not found goes to the **Review Queue** instead of guessing wrong.
- For TV, episodes are matched by the `SxxExx` (or `1x01`, or compact `24.401`-style) numbers in the filename. A season can be a year: `S2009E06` or `2009x06`.
- **Multi-episode files** — a single video holding more than one episode (`S01E01E02`, or a range like `S01E01-E03` or `S01E01-03`, read from the filename *or* its folder) is recognised: each episode is fetched from TMDB and written into **one stacked `.nfo`** next to the video (the Kodi file-stacking convention). A number in the title (`S01E02 - 10 Things`) is not mistaken for a range.

---

## Fixing wrong or missing matches

Right-click any movie or show:

- **Open folder** — jump to it in Explorer.
- **Re-scan this show** *(TV)* — re-walk just that show's folder for new episode files, without re-scanning the whole source.
- **Force re-scrape** — rewrite the NFO and standard artwork from the stored TMDB ID (for TV, rewrites every episode NFO too). Existing artwork is only replaced once the new image has downloaded, so a failed download never leaves you with none.
- **Search & re-match...** — manually search TMDB and pick the correct result. This is how you fix a wrong auto-match. Selecting a result rewrites the NFO and artwork.
- **Rename to convention…** — bring files in line with the scrape naming convention. Movies become `Title (Year)` (folder, video and the files that belong to it); a show's episodes become `Show - SxxExx - Episode Title`. You see every old and new name first, and nothing changes until you confirm. Nothing is ever deleted or replaced. **Undo rename** appears in the status bar, and **Settings → Recent renames** can undo the last 20. Kodi may treat renamed files as new and lose their watched status. Rename also numbers episodes that a scan skips because their names have no season (`Show.001.Title`, `01 - Title`). Match the show first, so that the titles can be checked against TMDB.

The details pane also has an **Edit fields...** button (movies and shows). It lets you change the metadata directly — title, year, plot, genres, rating, IDs, and (movies) premiered date or (shows) status. Saving updates only the fields you changed and marks the item done; everything else in the NFO (director, studio, runtime, other IDs, stream details) and the artwork is left as-is. This is metadata-only editing — there's no per-episode editing.

**Match by IMDb ID.** Enter a `tt#######` in the dialog's **IMDb ID** field and click **Use IMDb ID**. This works when the TMDB entry has that IMDb ID recorded. If it doesn't, kmm shows the title results instead.

**One-off documentaries in a TV folder.** TMDB files many of these as films. They appear in the TV search with a **Film** label. Picking one writes `tvshow.nfo`, the artwork and, when the folder has a single episode, that episode's NFO.

You can also **Ctrl+click** (and **Shift+click** for movies) to select several items and force re-scrape them together, or use **Re-scrape all** on a source in Settings.

---

## Finding what needs attention

- **Quick filters:** the list beside the filter box shows only items that are new, in review, or missing an NFO, poster or trailer.
- **Missing episodes…** on the TV tab compares the shows in the list with TMDB: gaps, and episodes aired after your latest one. Filter the list first to check fewer shows, or right-click a single show. Specials are left out, and nothing is changed.

## Checking and repairing the whole library

The **Health** tab checks every video in your sources for a usable NFO, and every NFO for faults. Checking changes nothing.

1. Press **Check library**. A large library can take 10 minutes or more; **Stop** is in the status bar.
2. Untick what you don't want fixed. *Basic NFO* (number and title only, for episodes TMDB doesn't have) is optional and starts unticked.
3. Press **Fix selected**. Every file that changes is backed up in `%APPDATA%\kmm\library-fix-backups` first, and **Undo last fix** puts them back.

**Titles ending in a kind and year** lists NFOs with a title such as `Title (Movie 2010)`. Only the ending is removed.

**Single films in a TV source** lists folders that hold one video without an episode number. Tick them and press **Move to Movies…** to see where each one goes, then move them. A film that Movies may already have is marked with the folder it is in. Undo is in the status bar and under Settings → Recent renames.

What kmm can't fix is listed under **Needs you**, with the reason. Good NFOs are never touched.

### The same from the command line

These do the same without the app. Both tools are in the kmm folder (the one with `build.bat`) and use its packages, so run `setup.bat` once first.

- **`library-check.bat`** only reads. Reports go to `library-check-results`.
- **`library-fix.bat`** works out a plan, saves it as `library-check-results\fix-plan.csv`, and changes nothing until you type YES. Originals go to `library-fix-backups`.
- **`library-fix.bat --undo`** puts the latest run back. Files changed again since then are left alone.

Both tools check the sources set up in kmm. To check other folders instead, give them with `--movies <path>` and `--tv <path>`. They also use the matches, offsets and episode orders saved in kmm, so for a show they can't match: use **Search & re-match** in kmm, then run the fix again. They don't add stream details or episode thumbnails, and skip extras and trailers.

### Numbering Doctor Who (1963) files

`dr-who-rename.bat` turns names like `Doctor Who - 075 - Robot - 3 of 4` into `Doctor Who - S12E03 - Robot - 3 of 4`.

1. Run `dr-who-rename.bat`. It finds the show folder (`Dr Who`, `Doctor Who` or `Doctor Who (1963)`) in kmm's TV sources; for another folder use `dr-who-rename.bat "<path>"`. Check `library-check-results\dr-who-plan.csv`. Nothing is renamed until you type YES.
2. In kmm, scan TV, then **Search & re-match** the show to *Doctor Who (1963)*.
3. Run `library-fix.bat` to write the missing NFOs.

`dr-who-rename.bat --undo` puts the old names back. If NFOs were already written, run `library-fix.bat --undo` first.

## Which version is this?

The version number is at the bottom of the **Settings** tab.

## Shows numbered differently on TMDB

Some shows are split differently on TMDB than in your files. The classic case is **Money Heist**: Netflix files come in **5 parts**, but TMDB's own list has **3 seasons**. Matched to that list, S4 and S5 stay New and S2 and S3 get the wrong titles.

**Episode order (use this first).** TMDB often holds other ways to split a show. When you pick a result in **Search & re-match...**, kmm compares each one with your files:

- If TMDB's own seasons fit your files as well as anything else, the match is applied straight away.
- Otherwise you get a list such as *Parts (edited version) - fits 47 of 47*, with the episode count of each season. Pick the one that looks like your files. For Money Heist from Netflix that is **Parts (edited version)**.
- **Episode order...** beside a result always opens the list, for when the numbers fit but the titles are wrong.
- Your choice is saved with the show and used by every later scrape. The details pane shows it.

**Season offset (rarely needed).** Only for shows whose *whole seasons* carry different numbers, for example your **S02** is TMDB's **S01**: offset **-1** from season **2**. It can't help when episodes are split differently, because it never changes episode numbers. It is saved with the show too; choosing an episode order replaces it.

Matching the show to a different TMDB entry clears both. If no order fits, the episodes that don't match stay New.

---

## Loose movie files

If a video sits **directly in a movie source root** with no folder of its own, scanning flags it. The **Loose files** button opens a dialog that proposes a folder name from the filename (title + year, scene tags stripped), lets you edit it, and then creates the folder and moves the file in. After that it scans as a normal movie. Collisions and missing files are reported and never overwrite anything.

---

## Folder layout it expects

**Movies** — one folder per movie; the largest video in the folder (or its subfolders) is taken as the movie:
```
Movies\
  The Matrix (1999)\
    The.Matrix.1999.1080p.mkv
```

**TV** — `Source\Show\Season N\episodes`. `S01`, `Series 1`, `Season 2009`, `Season 1 (2020)` and release names such as `Show.S01.1080p` work too; other folders with videos in them are listed after the scan. A `Specials` folder is treated as season 0, and episodes may sit one extra folder deeper:
```
TV\
  Breaking Bad\
    Season 1\
      Breaking.Bad.S01E01.mkv
    Specials\
      Breaking.Bad.S00E01.mkv
```

---

## What gets written

**Movies** (next to the video):
- `<moviename>.nfo`
- `poster.jpg`, `fanart.jpg`

**TV** (in the show folder):
- `tvshow.nfo`
- `poster.jpg`, `fanart.jpg`
- `seasonNN-poster.jpg` per season (`season-specials-poster.jpg` for specials)
- one `.nfo` per episode **file** (a multi-episode file gets a single stacked NFO containing one block per episode)

> **Note on banners:** Kodi/TVDB-style `banner.jpg` is **not** downloaded — TMDB has no banner artwork (it's a TheTVDB/fanart.tv concept). Existing banners you already have are kept and shown with a **B** badge; the app just never creates or deletes them.

Movies never get a `<set>`/collection tag written — collection grouping is intentionally not used.

The NFOs also carry the poster and fanart as `<thumb aspect="poster">`/`<fanart>` tags (TV adds per-season poster tags), pointing at the TMDB image — the same way tinyMediaManager does. This is what makes the poster show in Kodi and the mobile apps; the local `.jpg` files are written too, for portability and other tools. The cast (`<actor>` with each actor's TMDB photo) and a YouTube `<trailer>` link are written as well, so the Kodi remote apps show the Cast list and a Trailer button.

---

## Pointing Kodi at your library

1. In Kodi, add your media sources as usual.
2. Set the content scraper for those sources to **"Local information only"** (Movies and TV Shows both have this option).
3. Refresh the library. Kodi reads the metadata and artwork from the NFO files the app wrote. The poster/fanart tags point at the TMDB image, so Kodi caches the artwork over the internet on first read (the same as a tinyMediaManager library); the local `poster.jpg`/`fanart.jpg` files are there as a fallback.

---

## Known limitations

- **TMDB is the scraper.** IMDb is supported only as an **ID lookup through TMDB** (enter a `tt#######` and TMDB resolves it, including titles TMDB files as movies). imdb.com is never read directly — its pages are bot-protected (AWS WAF) and there's no free IMDb API wired in — so a title TMDB has no record of must be filled in with **Edit fields...**. TheTVDB and other providers aren't used.
- **Episode orders** can only be chosen from those TMDB has. You can't define your own.
- **Editing is movie/show level only** — there's no per-episode metadata editing.
- Cast and a YouTube trailer link **are** written to the NFO now (so the Kodi remote shows them), but no cast-image **files** are downloaded (they're referenced by TMDB URL), and there's no per-episode cast/trailer.
- **Multi-part films** (`CD1`/`CD2`): only the largest file gets an NFO, and Rename refuses them so the parts stay together.
- No codec/quality detection, no subtitles, no episode thumbnails, no scheduled/automatic scanning, and no movie sets/collections.

Renaming files to the naming convention and recognising multi-episode files (e.g. `S01E01E02`) **are** supported — see *Fixing wrong or missing matches* and *How scraping works* above. Planned improvements are in [ROADMAP.md](ROADMAP.md).

---

## Building from source

Requirements: Windows, Node.js 22.12 or newer (npm included).

```bat
setup.bat   :: installs the exact package versions in package-lock.json, plus Electron
npm start   :: run the app
npm test    :: run the test suite (no token, internet or real media needed)
build.bat   :: produce a standalone NSIS installer in dist\
```

> No C++ tools or Python are needed. `build.bat` runs setup itself when packages are missing or out of date. If something fails, see `setup.log`, `build.log` and `electron-builder.log`.

The app is not code-signed, so Windows SmartScreen may warn the first time you run the installer.

---

## FAQ / troubleshooting

**"... is still running. Wait for it to finish".** Another scan, scrape, edit or rename is in progress. This also applies to Review Queue picks during a long scrape.

**"STOPPED EARLY".** The token was rejected, or TMDB could not be reached several times in a row. Fix that and run it again; finished items are kept.

**"Source looks empty".** The drive or share opened but has no folders. Nothing was removed from the library. Reconnect it and scan again, or remove the source in Settings if you really emptied it.

**Setup stops with `EPERM` or `EBUSY`.** A file in `node_modules` is in use. Close the app if you started it with `npm start`, and any editor or terminal open in the folder, then run setup again.

**Setup or build stops with `EALLOWGIT`.** npm 12 refuses packages fetched from git, which 2.5.2 and older need. Use 2.5.3 or newer.

**"Token invalid" when I save it.** Make sure you copied the **API Read Access Token** (the long `eyJ...` value), not the short v3 API key. Re-copy from <https://www.themoviedb.org/settings/api>.

**A show won't scrape / all episodes stay New.** Usually a season-number mismatch — see [Shows numbered differently on TMDB](#shows-numbered-differently-on-tmdb). Otherwise use **Search & re-match...** to confirm it's pointed at the right TMDB entry.

**Extra episodes that don't exist** (e.g. one file shown as E02 to E10). Versions before 2.5.2 misread titles starting with a number. Update, then **Scan TV sources**: the extra entries go. If you had scraped that show, **Force re-scrape** it to correct the NFO.

**A scrape message ends in "details: F12".** Press F12 and open the Console tab for the full list. "Artwork could not be downloaded" is usually a network problem; existing artwork is kept, so just try again.

**Wrong match on a common title** (e.g. "Power", "Proof"). Right-click -> **Search & re-match...** and pick the correct result; the NFO and artwork are rewritten.

**Lots of scan errors.** Open the scan-errors dialog. "Non-XML NFO" lines are harmless — those are scene-release `.nfo` text files; the episode is still imported as New and gets proper metadata when you scrape. "Cannot parse" lines are filenames with no readable episode number — those are the ones worth renaming.

**My artwork shows a B badge but no poster.** That B is an existing banner the app preserved. Posters/fanart are the P/F badges. The app writes `poster.jpg`/`fanart.jpg`; if those are missing, scrape or re-scrape the item.

**Kodi shows no poster (or no plot) for a scraped item, but the app shows it fine.** Two fixes landed here: 2.4.1 corrected a malformed NFO attribute that made Kodi reject the file (no plot), and 2.4.2 added the `<thumb>`/`<fanart>` art tags Kodi needs to display the poster. Update to 2.4.2+, **Force re-scrape** the affected items (or **Re-scrape all** for the source in Settings) to rewrite the NFOs, then refresh them in Kodi. tinyMediaManager-imported items were never affected.
