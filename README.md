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
ambient audio track. The client builds both URLs itself from a single mobile-bff feature flag,
`seasonal-skin-key` (its value is the season key, e.g. `halloween`). This repo is that hosting:
drop the files in, get a stable URL, point the flag at the key.

## Structure

```
seasons/
  <season-key>/
    discover-overlay.png
    discover-ambient.mp3
    discover-category-icon.png   # the season's tile in Discover's category row (264×264, transparent)
    discover-category.json       # the tile's name per app language: {"en": …, "es": …, "pt_BR": …}
```

The tile's page lists the places and worlds tagged `season` (the same tag the seasonal banners use). Without
the icon the tile shows its colour alone; without the JSON it is named with the season key.

One folder per season (`halloween`, `winter-holidays`, ...), named to match the `season_key` used
elsewhere (mobile-bff flags, client logs). Add new seasons as new folders — never overwrite a
past season's files in place, so an old URL stays valid if anything still points at it.

### Current seasons

- **`seasons/halloween/`** — Halloween 2026 Discover reskin assets (background overlay +
  ambient track). See #3025.
- **`seasons/christmas/`** — Christmas 2026 Discover reskin assets (background overlay +
  ambient track).


## Adding a new season's assets

1. `mkdir seasons/<season-key>` and drop the files in with the exact names above
   (`seasons/halloween/discover-category-icon.png` is the reference for the icon).
2. Commit and push to `main` — the sync workflow uploads them to R2 automatically
   (`aws s3 sync seasons/ s3://mobile-ota/seasons/ --delete` against the R2 S3-compatible API).
3. The resulting URLs:
   - `https://mobile-ota.dclregenesislabs.xyz/seasons/<season-key>/discover-overlay.png`
   - `https://mobile-ota.dclregenesislabs.xyz/seasons/<season-key>/discover-ambient.mp3`
4. Paste those into the matching mobile-bff feature flags (mobile-hub → Feature Flags page).

## Serving paths other than `seasons/`

The sync workflow only triggers on pushes touching `seasons/**`, and only syncs that one folder
(`aws s3 sync seasons/ s3://mobile-ota/seasons/`) — a file committed anywhere else in this repo
stays in git only and is never uploaded to R2 or served on the domain, no matter what it is.

To serve a new top-level path (say, `fonts/`), two edits to
`.github/workflows/sync-to-r2.yml` are needed:

1. Add the path to the trigger so a push to it actually runs the job:
   ```yaml
   on:
     push:
       branches: [main]
       paths:
         - "seasons/**"
         - "fonts/**"
   ```
2. Add another sync step for it, same shape as the existing one:
   ```yaml
   - name: Sync fonts/ to R2
     env:
       AWS_ACCESS_KEY_ID: ${{ secrets.MOBILE_OTA_R2_ACCESS_KEY_ID }}
       AWS_SECRET_ACCESS_KEY: ${{ secrets.MOBILE_OTA_R2_SECRET_ACCESS_KEY }}
       AWS_EC2_METADATA_DISABLED: "true"
       AWS_DEFAULT_REGION: auto
     run: |
       aws s3 sync fonts/ "s3://${{ secrets.MOBILE_OTA_R2_BUCKET }}/fonts/" \
         --endpoint-url "${{ secrets.MOBILE_OTA_R2_ENDPOINT }}" \
         --delete
   ```

Then `fonts/whatever.ttf` in this repo becomes
`https://mobile-ota.dclregenesislabs.xyz/fonts/whatever.ttf` after the next push to `main`. There
is no allowlist beyond this — if a path isn't in the workflow's `paths:` trigger and sync step, it
isn't public; if it is, everything under it is, with no per-file content validation.

## Infra notes

- R2 bucket: `mobile-ota`, account "DCL Regenesis Labs". Custom domain
  `mobile-ota.dclregenesislabs.xyz` connected directly to the bucket (R2 custom domains, not
  GitHub Pages — Cloudflare provisions the DNS record and SSL cert on its own).
- CI uploads via a Cloudflare API token scoped to **Object Read & Write on this bucket only**
  (`MOBILE_OTA_R2_ACCESS_KEY_ID` / `MOBILE_OTA_R2_SECRET_ACCESS_KEY` repo secrets, S3-compatible
  endpoint in `MOBILE_OTA_R2_ENDPOINT`).
- `--delete` in the sync means the bucket mirrors `seasons/` exactly — deleting a file from a
  season's folder in git removes it from R2 too.
