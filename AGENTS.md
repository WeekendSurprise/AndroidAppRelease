# AGENTS.md — Souvenir / WES AndroidAppRelease

## Overview

Public **release-distribution** repository for the Souvenir (WES) Android app. It holds
`VERSION`, `CHANGELOG.md` and the user-facing `README.md`; the APK builds themselves are
**not** committed here — they are built in the sibling source repo `~/dev-communs/wes/AndroidApp/`
and uploaded to GitHub Releases, which the in-app auto-updater polls. There is **no code, no
build, no test, no lint in this repo** — it is a git + changelog target only.

## What lives here

- `VERSION` — current app version, plain `MAJOR.MINOR` (e.g. `2.35`). Source of truth for the version in this repo.
- `CHANGELOG.md` — Keep a Changelog format, headers `## [x.y]`, SemVer `MAJOR.MINOR` (no patch).
- `README.md` — public install/auto-update instructions; rarely changes.
- `.gitignore` — `*.apk`, `*.idsig` are ignored. APKs are uploaded to Releases, never committed.

## Release workflow (this repo)

Each release is a single commit touching **only** `VERSION` and `CHANGELOG.md`:

1. Build the APK in the source repo (`~/dev-communs/wes/AndroidApp/`), not here.
2. Publish the GitHub release (which uploads the gitignored APK). **Never re-upload/overwrite an
   already-published version** — the auto-updater compares versionCode and won't detect a same
   version; bump before republishing.
3. Sync `VERSION` + `CHANGELOG.md` from `AndroidApp/main` into this repo locally (release.py
   leaves them here uncommitted).
4. Commit with the message convention, then push separately (push is NOT automatic):
   ```
   release(2.35): <short description of what changed>
   ```
5. End by checking `git status --short` is clean and `git push`.

Version bump: `MAJOR.MINOR` — notable change → bump major, else minor.

## Conventions

- Commit messages: `release(<version>): <one-line description>` (obs. in git log).
- Changelog entries: titled with the change type (`### Fixed`, `### Added`, `### Changed`), then a
  short French description; the log often includes a brief technical note (cause + fix) after the
  user-facing line.
- Changes described in French (Tom's team language).
- Keep responses and commit descriptions concise.

## Pitfalls

- **Never commit an APK** — gitignored by design; APKs go to GitHub Releases only.
- **Don't edit VERSION/CHANGELOG here and push as the way to do a release** — they are the
  *output* of the release published from `AndroidApp/`. This repo's commits are the synced record,
  not the build trigger.
- **Push requires explicit git push** — creating the release commit here does not push it.
- **Never re-publish an existing version** with `release.py --update-existing`; bump first or the
  auto-updater ignores it.
- **Fetch before acting** — collaborators develop in parallel across the 3 WES repos; `git pull
  --rebase origin main` before pushing or push is refused.
