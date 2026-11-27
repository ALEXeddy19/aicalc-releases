# Packaged versions

One folder per version, named `v<versionName>` (for example `v1.0.1`). Each folder is created by
the AI packaging step described in `../AGENTS.md`; do not rename or edit a version that has
already been published, because its GitHub tag and download link are permanent.

Only the current version's folder keeps its `AIcalc.apk`. When a newer version is published, the
older folder's APK is deleted and only its `release-notes.md` and `build-info.json` remain as a
record.
