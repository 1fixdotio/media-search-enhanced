# Playground Demo

A one-click, browser-only demo of Media Search Enhanced powered by [WordPress Playground](https://wordpress.github.io/wordpress-playground/).

## Try it

<!-- markdownlint-disable-next-line MD034 -->
https://playground.wordpress.net/?blueprint-url=https://raw.githubusercontent.com/1fixdotio/media-search-enhanced/master/blueprint/playground.blueprint.json

Clicking the link boots WordPress in your browser with the plugin pre-installed and a seeded Media Library.

## What the demo shows

The library is seeded with 8 attachments. Seven relate to mountains — but `mountain` appears in a different field per file. Landing on the Media Library with `?s=mountain` pre-filled, you see:

| Match lives in | Core WP search finds it? | MSE finds it? |
|---|---|---|
| Title | Yes | Yes |
| Description (`post_content`) | Yes | Yes |
| Caption (`post_excerpt`) | Yes | Yes |
| **Filename** (`_wp_attached_file` meta) | **No** | **Yes** |
| **Alt text** (`_wp_attachment_image_alt` meta) | **No** | **Yes** |
| **Exact numeric ID** | **No** | **Yes** |

Core WP returns 3 hits. MSE returns 6. The three extra hits — filename-only, alt-only, and filename+alt — are the headline difference. Hover any row to grab its ID, then search that number to see the exact-ID match.

### Photo keywords (MSE 1.1.0+)

Two photos carry IPTC keywords (`2#025`) embedded in the JPEG itself. WordPress reads them into the attachment metadata on upload, and MSE indexes them for search:

| File | Embedded keywords |
|---|---|
| `photo-05.jpg` | autumn, valley, hikers, fall colors |
| `photo-08.jpg` | valley, lake, backpacker, golden hour |

No title, filename, alt text, caption or description mentions `valley`, so searching it shows matches that come from the keywords alone: MSE finds both photos, core WP finds neither. No keyword contains `mountain`, so the counts in the table above don't change.

The admin notice only suggests `valley` when the installed plugin has keyword search (`class_exists( 'Media_Search_Enhanced_Photo_Keywords' )`), so the demo stays accurate while `pluginData` is pinned to an older release.

## Files

- `playground.blueprint.json` — the Blueprint; fetch URL above points at this.
- `seed/seed-media.php` — runs inside Playground's PHP. Downloads the placeholder images and creates 8 attachments with crafted metadata.
- `seed/mu-demo-notice.php` — mu-plugin that prints the explanatory admin notice on `upload.php`. Only loaded inside the demo.
- `seed/images/*.jpg` — 8 CC0 photos (7 mountain landscapes + 1 forest scene) sourced via the Openverse API, resized to fit within 800px. `photo-05.jpg` and `photo-08.jpg` also carry the IPTC keywords listed above, written with PHP's `iptcembed()` (which replaces the file's APP13 segment). Check them with `exiftool -IPTC:Keywords <file>`, or in PHP with `getimagesize( $file, $info )` and `iptcparse( $info['APP13'] )`.

## How it works

Boot sequence when someone opens the Playground link:

1. Playground boots PHP + WordPress in the browser (WASM).
2. `installPlugin` downloads the pinned plugin zip from the GitHub release asset and activates the plugin.
3. `writeFile` drops `mu-demo-notice.php` into `wp-content/mu-plugins/`.
4. `writeFile` drops `seed-media.php` into `/tmp/`.
5. `runPHP` loads WordPress and runs the seed script — fetches the 8 CC0 photos from `raw.githubusercontent.com` and creates attachment posts with the crafted metadata. Generating the attachment metadata reads the embedded IPTC keywords, and the plugin's meta hooks index them right away, so the keyword search works without waiting for the WP-Cron backfill.
6. Browser opens on `/wp-admin/upload.php?mode=list&s=mountain`; the mu-plugin notice explains the demo.

Because the seed script and mu-plugin are fetched from the repo's raw URLs, the Blueprint only works after the files are on `master`. Local edits to these files don't take effect until pushed.

## Testing on a branch

`playground.blueprint.json` and `seed-media.php` hardcode `master` in their raw URLs, so you can't test changes by pushing to a feature branch alone — Playground would fetch the old `master` copies. Use `retarget.sh` to swap the refs:

```bash
git checkout -b my-demo-change
# ...edit blueprint/ files...
./blueprint/retarget.sh my-demo-change
git commit -am "test: retarget Blueprint to my-demo-change" && git push
# The script prints the Playground URL — open it, verify the demo.

# Before opening the PR:
./blueprint/retarget.sh master
git commit -am "test: retarget Blueprint back to master" && git push
```

The script rewrites the `raw.githubusercontent.com/.../<ref>/blueprint/...` URLs in both files. Don't forget the swap-back — if a PR lands on `master` still pointing at a branch name, the live demo will break.

**Scope of branch testing.** `retarget.sh` covers the demo scaffolding only: the seed script, the mu-plugin notice, and the seed images. It does **not** swap `pluginData` — the Playground always installs the pinned release zip. If you need to test plugin code changes in Playground, cut a pre-release (e.g. `1.1.0-rc1`), update the pin URL on a branch, and test that. Day-to-day plugin development uses `composer test` rather than Playground.

## Bumping the pinned release

`pluginData` points at the release zip built by `.github/workflows/deploy.yml` (via `10up/action-wordpress-plugin-deploy`). Current pin: `v1.1.0`. When you publish a new release, update the version segment in `playground.blueprint.json`:

```json
"pluginData": {
  "resource": "url",
  "url": "https://github.com/1fixdotio/media-search-enhanced/releases/download/<NEW_VERSION>/media-search-enhanced.zip"
}
```

Replace `<NEW_VERSION>` with the release tag exactly as GitHub shows it, including any `v` prefix (tags so far: `1.0.0`, `v1.0.1`, `v1.1.0`). Only the version segment changes — the zip is always named `media-search-enhanced.zip` and is attached to the release automatically by the deploy workflow.
