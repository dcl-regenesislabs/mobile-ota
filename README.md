# mobile-ota

Static asset host for the Decentraland mobile client (godot-explorer). Served at
**https://mobile-ota.dclregenesislabs.xyz** from a Cloudflare R2 bucket (`mobile-ota`, custom
domain connected directly to the bucket — Cloudflare handles DNS/SSL for it).

Push to `main` and a GitHub Action (`.github/workflows/sync-to-r2.yml`) syncs `seasons/` to the
bucket within a minute or two. No build step: whatever's committed under a season's folder is
served as-is at the matching URL. Public repo, public site — don't commit anything that
shouldn't be world-readable.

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
  ambient track). See #3025.

## Adding a new season's assets

1. `mkdir seasons/<season-key>` and drop the two files in with the exact names above.
2. Commit and push to `main` — the sync workflow uploads them to R2 automatically
   (`aws s3 sync seasons/ s3://mobile-ota/seasons/ --delete` against the R2 S3-compatible API).
3. The resulting URLs:
   - `https://mobile-ota.dclregenesislabs.xyz/seasons/<season-key>/discover-overlay.png`
   - `https://mobile-ota.dclregenesislabs.xyz/seasons/<season-key>/discover-ambient.mp3`
4. Paste those into the matching mobile-bff feature flags (mobile-hub → Feature Flags page).

## Infra notes

- R2 bucket: `mobile-ota`, account "DCL Regenesis Labs". Custom domain
  `mobile-ota.dclregenesislabs.xyz` connected directly to the bucket (R2 custom domains, not
  GitHub Pages — Cloudflare provisions the DNS record and SSL cert on its own).
- CI uploads via a Cloudflare API token scoped to **Object Read & Write on this bucket only**
  (`MOBILE_OTA_R2_ACCESS_KEY_ID` / `MOBILE_OTA_R2_SECRET_ACCESS_KEY` repo secrets, S3-compatible
  endpoint in `MOBILE_OTA_R2_ENDPOINT`).
- `--delete` in the sync means the bucket mirrors `seasons/` exactly — deleting a file from a
  season's folder in git removes it from R2 too.
