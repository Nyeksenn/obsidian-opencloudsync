# Changelog — OpenCloud Sync

Release history of this fork. Upstream's history (Nextcloud Sync, whose sync engine this fork uses unchanged) is in the [upstream changelog](https://github.com/siosig/obsidian-nextcloudsync/blob/main/CHANGELOG.md).
Stable releases need an entry here (checked by `.githooks/pre-push`); pre-releases are folded into the next stable entry.

## [0.1.1] - 2026-12-10

Sync engine updated to Nextcloud Sync 1.0.19.

### Fixed

- **An edit saved while a file is being transferred is no longer lost.** If you saved a note while the plugin was
  uploading or downloading it, the edit could be left behind or replaced: after an upload a later sync could skip the
  newer content, and during a download the fetched content could overwrite the note you had just saved. The plugin
  now checks the local file again right before it writes remote content; if the note changed in the meantime, it
  writes nothing and compares both sides again at the next sync, so your edit is kept or merged as a normal conflict.
  No new setting, no notice.

## [0.1.0] - 2026-11-22

First release of the OpenCloud fork, based on Nextcloud Sync 1.0.18.

### Added

- OpenCloud backend: `OpenCloudClient` for one space (Depth-1 listing walk, SHA-1 checksums, TUS uploads, versions
  under `/dav/meta`, restore by file id), built by `OpenCloudFactory`.
- Settings: server URL, username, app token, *Connect*, space picker (personal and project spaces), optional folder
  inside the space. Changing the target confirms and resets this device's tracking first.
- Safety: a missing space, a space chosen on another server, and an href outside the space never reach the engine as
  an empty or foreign listing.
- Live test layer against a local OpenCloud (`pnpm test:oc`, `compose.yml`).
- `THIRD_PARTY_NOTICES.md` with the license texts of all code bundled into `main.js`; the build embeds it, together
  with `LICENSE`, at the top of `main.js` (earlier builds shipped without these notices).

### Changed

- All user-visible text says OpenCloud: ribbon, status bar, notices, debug-log file (`opencloud-debug_<device>.txt`),
  mass-delete reports, and the default Secret Storage name of the token (`opencloud-sync-app-token`).
- README and CHANGELOG are the fork's own; the Japanese translations were removed.
- Plugin id `opencloud-sync`, name "OpenCloud Sync". The engine's content digest is SHA-1 (OpenCloud has no SHA-256).

[0.1.1]: https://github.com/Nyeksenn/obsidian-opencloudsync/releases/tag/0.1.1
[0.1.0]: https://github.com/Nyeksenn/obsidian-opencloudsync/releases/tag/0.1.0
