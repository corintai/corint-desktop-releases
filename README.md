# Corint Desktop Releases

Corint Desktop for macOS and Windows. Public distribution repository; no application source or signing credentials belong here.

## Build and copy

Run from the sibling `corint-cognition` checkout:

```bash
# Interactive: version, platform, output directory
./scripts/package-desktop.sh

# Signed/notarized production build; signing environment must already be configured
./scripts/package-desktop.sh --version 0.1.1 --platform macos --release --notes /path/release-notes.md
```

Enter a version when prompted, or provide `--version x.y.z` / `CORINT_DESKTOP_VERSION` to skip it; the CLI value takes precedence. Invalid interactive versions are retried; EOF without a version fails. It sets the app version, updater signature identity, installer filenames and manifest together. No source/package.json/Cargo version edits are needed.

The output prompt defaults to the sibling `../corint-desktop-releases`; press Enter to keep it or type another directory. `--output DIR` skips that prompt. Custom relative paths resolve from the invocation directory; spaces and `~` are supported. Supply version, platform and output flags for unattended builds.
`--build-id yyyyMMddHHmm` sets a shared ID when building macOS and Windows separately; otherwise the ID is generated once at build start in Asia/Shanghai time. Do not reuse an ID for another build of the same platform.

```text
lastest.json                         # single feed, generated after any successful build
lastest.example.json                 # schema example only, never upload as an update feed
releases/
  v0.1.0-202612011800/
    corint-desktop-0.1.0-202612011800-darwin-aarch64.app.tar.gz
    corint-desktop-0.1.0-202612011800-darwin-aarch64.app.tar.gz.sig
    corint-desktop-0.1.0-202612011800-darwin-aarch64-installer.dmg
    lastest.json
```

All builds update the same `lastest.json`. Automatic installation still requires a valid updater signature for the selected platform; unsigned entries for other platforms do not block signed updates. Interrupted/failed copies preserve the previous root feed. Existing packages are immutable; duplicate or older IDs are rejected. Building one platform preserves the other platform's previous release metadata.

## Manifest

- `version`: product version, e.g. `0.1.0`.
- `build_id`: Beijing-time build identity, e.g. `202612011800`; clients compare the platform's value to their embedded ID.
- `app_version`: `version+build_id`, embedded in the app and bound by the updater signature.
- `pub_date`: ISO 8601 update timestamp.
- `notes`: release notes.
- `platforms`: independent version/build/date/notes and download information for each OS/architecture.
- `download_base`: fixed GitHub Release download prefix. Relative `url` values are `tag/filename`, not repository file paths.
- `signature`: updater `.sig` contents. `sha256` and `size` record copied bytes; package authentication uses the updater signature.
- `installers`: optional first-install packages; macOS updates use `.app.tar.gz`, not DMG.

A same-version build with a newer ID is an update. Equal/older IDs and product-version downgrades are not. Changing only the manifest ID cannot convert an old signed package into a new build.

## Publish

Installers and build manifests under `releases/` are committed to this repository and can be downloaded directly after pushing.

Current macOS Apple Silicon installer: [Download Corint Desktop 0.1.0](https://github.com/corintai/corint-desktop-releases/raw/refs/heads/main/releases/v0.1.0-202612011854/corint-desktop-0.1.0-202612011854-darwin-aarch64.dmg).

Pushing these files does not create GitHub Release assets. The app's configured update feed and the manifest's `download_base` still use GitHub Releases. To publish to those endpoints after checking the built packages:

1. Create a draft GitHub Release with the exact directory tag `v<version>-<build_id>`.
2. Upload the new build's updater artifacts, `.sig` files, installers, and its `lastest.json`.
3. Verify every URL in the manifest, including older tags retained for other platforms.
4. Publish that release and mark it Latest. Never replace an existing package with different bytes.

The app reads:
`https://github.com/corintai/corint-desktop-releases/releases/latest/download/lastest.json`

The canonical filename is **lastest.json**, as specified by the product. No release is published by the build scripts. `lastest.example.json` is only an example, not a feed.

## Revision History

- 2026-12-01: Added build-aware manifests, automatic local staging, platform preservation and the GitHub Release publication workflow.

- 2026-12-01: Product versions are explicit build inputs (`--version`), independent of npm/Cargo package versions.

- 2026-12-01: Added interactive version/output prompts and unified all builds under `lastest.json`; updater signatures remain required for automatic installation.
