# mobile-ota

Static asset host for the Decentraland mobile client (godot-explorer). Served at
**https://mobile-ota.dclregenesislabs.xyz** via GitHub Pages — push to `main`, it's live.

No build step: whatever's committed under a season's folder is served as-is at the matching
URL. Public repo, public site — don't commit anything that shouldn't be world-readable.

## Why this exists

godot-explorer's seasonal Discover skin (issue [#3025](https://github.com/decentraland/godot-explorer/issues/3025))
needs a public URL for two small assets per season — a Discover background overlay image and an
ambient audio track — that the client reads from two mobile-bff feature flags
(`seasonal-skin-discover-overlay-url`, `seasonal-skin-discover-audio-url`). This repo is that
hosting: drop the files in, get a stable URL, paste it into the flag's value.

## Structure

```
seasons/
  <season-key>/
    discover-overlay.png
    discover-ambient.mp3
```

One folder per season (`halloween`, `winter-holidays`, ...), named to match the `season_key` used
elsewhere (mobile-bff flags, client logs). Add new seasons as new folders — never overwrite a
past season's files in place, so an old URL stays valid if anything still points at it.

### Current seasons

- **`seasons/halloween/`** — Halloween 2026 Discover reskin assets (background overlay +
  ambient track). Files land here once design hands them off; see #3025.

## Adding a new season's assets

1. `mkdir seasons/<season-key>` and drop the two files in with the exact names above.
2. Commit and push to `main` — GitHub Pages redeploys automatically, usually within a minute.
3. The resulting URLs:
   - `https://mobile-ota.dclregenesislabs.xyz/seasons/<season-key>/discover-overlay.png`
   - `https://mobile-ota.dclregenesislabs.xyz/seasons/<season-key>/discover-ambient.mp3`
4. Paste those into the matching mobile-bff feature flags (mobile-hub → Feature Flags page).
