# Violin Practice Pal: project notes

Plain HTML/CSS/JavaScript (ES modules) with no build step. Hosted on GitHub Pages from `main` (root folder).

## Run it
```bash
python3 -m http.server 8000
```
Open http://localhost:8000. Opening `index.html` directly from disk won't load `songs.json` or the sounds.

## Testing changes
- No test framework or CI yet. Test in a real browser (Playwright + Chromium) against the local server,
  and check the console has no errors.
- Check every song in `songs.json` still parses: import `parseTune` from `js/notation.js`, then run it
  on each song's `notes` (with the song's `key` and `beatsPerBar`). Expect no `errors`, and every bar
  except the first and last should have `beatsPerBar` beats.
- Check layouts at tablet portrait 768×1024, tablet landscape 1180×820 and phone 390×844, with no
  horizontal scrolling. The main use is a tablet on a music stand, read from about 1 metre away.
- Audio: headless tests can confirm notes are scheduled and recordings load, not how they sound.
  List "how it sounds" under *Not tested automatically*.
- Songs show in two views, letters (`#notation`) and sheet music (`#sheet`, drawn by `js/sheet.js`
  with abcjs). Sheet music follows the music with a band (default) or a conductor's baton.
  A change to playback, highlighting or looping must be tested in both views and both styles. Every
  note in `songs.json` must appear on the staff: `renderSheet(...).count` equals the number of parsed notes.
- Saved data lives in `localStorage` under `violinPractice.progress.v1` (practice),
  `violinPractice.customSongs.v1` (custom songs) and `violinPractice.view.v1` (letters/sheet, finger numbers, band/baton).
  Uploaded PDFs and photos live in IndexedDB, database `violinPractice.sheets`, store `sheets`, each with a
  content fingerprint `hash` (added on demand to sheets saved without one). Custom songs made from an upload
  carry the file's fingerprint as `sourceHash`, used to spot the same file uploaded again under another name. When the file holds several pieces or
  movements, the song also carries `sourcePart` (1, 2, …) and `sourceParts` (how many), so the parts not saved
  yet can be offered (older songs without them still load). If a change alters their shape, old saved data
  must still load. To reset while testing: F12 → Application → Local storage → Clear.

- Uploads (`js/import.js`): test with a MusicXML file, an `.mxl` (zipped) copy, an ABC file, a PDF and a photo.
  An imported score must fill the Add Song form with no `errors`, and play in both views.
- Reading PDFs and photos (`js/omr.js`): run the tests in `tests/omr/` (steps in its README) before and after
  a change, and compare the ✓ count. Run them in WebKit as well (`BROWSER=webkit`): iPads only have WebKit, and
  scans and photos must read the same in both. Pictures are scaled by the app (`resampleRGBA`), not the browser. Don't commit other people's sheet music as test files.

## Conventions
- Songs use the letter/finger format documented in the README (`A0 E1:2 | ...`), in first position.
- Third-party assets need a licence that allows reuse, and a credit (see `sounds/violin/CREDITS.md`).
- Pull request descriptions follow `.github/pull_request_template.md`: what changed, how to test it, and what was tested.

## Modern Web Guidance skill
`.claude/skills/modern-web-guidance` (Google Chrome's skill, pinned in `skills-lock.json`) gives current
HTML/CSS/JS practice for web UI work. This file wins where they differ:
- iPad Safari (WebKit) is the main device. Use a feature only if Safari supports it, or keep a working
  fallback; check the guide's browser-support notes and test in WebKit (`BROWSER=webkit`).
- Keep plain HTML/CSS/JS with no build step, and add no new library just because a guide suggests one.
- Modernise code that a task already touches; don't rewrite working code only to match a guide.
- Update it with `npx skills update` (or `npx modern-web-guidance@latest install`), not by hand.
