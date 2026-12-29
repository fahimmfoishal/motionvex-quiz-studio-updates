# MOTIONVEX Quiz Studio — updates

This repository is the **update server** for MOTIONVEX Quiz Studio.
It contains no app source code — only the update manifest and small patch
packages that the installed app downloads automatically.

- `update.json` — the manifest the app checks on every start:
  `{"version", "url", "sha256", "notes"}` where `notes` is the changelog,
  one change per line, shown in the in-app update popup.
- `motionvex-quiz-studio-<version>-patch.zip.b64` — the patch package
  (base64-encoded zip of the app code: `app.py`, `mvq/`, `ui/`).
  The app decodes it, verifies its SHA-256 against `update.json`,
  and only then installs it.

When a newer version is published here, every installed copy shows a big
cartoon update popup in the center of the screen on next start and updates
before opening. Settings, Quiz Data and user videos are never touched.

> Repo name note: the app currently checks
> `raw.githubusercontent.com/fahimmfoishal/motionvex-quiz-studio-updates/main/update.json`.
> If this staging folder is pushed to a differently-named repo, update the
> `url` in `update.json` and the manifest-URL constants in the app/launcher
> to match before publishing.
