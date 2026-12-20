# AI calc releases: rules for AI assistants

This folder is the local copy of `ALEXeddy19/aicalc-releases`. It only packages and publishes
builds of the app in `C:\Flutter\FlutterProjects\AIcalc`. It contains no source code.

## 1. Packaging a new build (always ask first)

Whenever you work in this folder or in the AIcalc project, or the user says a build is ready,
check for a new build:

1. Read `C:\Flutter\FlutterProjects\AIcalc\app\release\output-metadata.json`. Take `versionName`
   and `versionCode` from its first element; the APK is `app-release.apk` in the same folder.
2. The build is new when `releases/v<versionName>/build-info.json` does not exist, or exists with a
   different SHA-256 and the version has **not** been published yet (see the README table).
3. Before packaging, verify all of the following and stop with a clear explanation if any fails:
   - `versionName` and `versionCode` match `app/build.gradle.kts` (a mismatch means the APK is
     stale: ask the user to rebuild).
   - `C:\Flutter\FlutterProjects\AIcalc\docs\release-notes\v<versionName>.md` exists.
   - The version is not already **Published** in the README table. A published version can never
     be replaced; the version must be raised in the app first.
4. Tell the user a new build was found (version, versionCode, APK size and build date) and ask:
   **"Package AI calc <versionName> for release?"** Do nothing more until the user clearly agrees.
   If they decline, do not ask again for the same APK in this conversation.
5. After approval, package it:
   - copy `app-release.apk` to `releases/v<versionName>/AIcalc.apk`;
   - copy the release notes to `releases/v<versionName>/release-notes.md`. GitHub shows the
     release title above the notes, so the notes must not start with a `#` title line; if the
     source file has one, leave it out of the copy and use its text as the release title;
   - write `releases/v<versionName>/build-info.json` with `versionName`, `versionCode`,
     `applicationId`, `apkBytes`, `sha256` (of the APK, lowercase hex) and `packagedAt`
     (ISO 8601 with the Africa/Lagos offset);
   - add or update the version's README table row with status **Prepared**, the date, and a link
     to `releases/v<versionName>/release-notes.md`.
   These steps change only files in this folder.

## 2. Publishing (always ask first)

Packaging approval does not cover publishing. Never commit, push, tag or create a GitHub release
without a separate, explicit approval in the current conversation. After packaging, show the
user:

- the version and tag (`v<versionName>`; a tag without the `v` also works), the APK size and SHA-256;
- the first lines of the release notes;
- exactly what will happen: a commit and push to `ALEXeddy19/aicalc-releases`, then a public
  GitHub release with `AIcalc.apk` attached. Publishing triggers `.github/workflows/rebuild-website.yml`,
  which rebuilds the website; the site serves the new APK from its own address a few minutes later.

Then ask: **"Publish AI calc <versionName> now?"** Only after a clear yes, run from this folder:

```
git add .
git commit -m "Release v<versionName>"
git push
gh release create v<versionName> releases/v<versionName>/AIcalc.apk --repo ALEXeddy19/aicalc-releases --title "AI calc <versionName> — <one-line summary>" --notes-file releases/v<versionName>/release-notes.md --latest
```

Afterwards:

1. Change the new version's README row to **Published** with the date.
2. Retire the previous version: change its row from **Published** to **Retired** and delete its
   local `releases/v<old>/AIcalc.apk` (keep its `release-notes.md` and `build-info.json`). Never
   delete or edit its GitHub release or tag.
3. Commit and push those changes.
4. Ask the user whether the update should be optional (`prompt`) or required for everyone on an
   older version (`blocking`), and give them the matching Supabase `update` message from
   `AIcalc/docs/REMOTE_MESSAGES.md` with the new versionCode filled in.

Then remind the user to update "What's new" in the website (`lib/content/home.ts` in the Next.js
project at `C:\Users\AJIR S. SUCCESS\Visual Studio Projects\AI-calc website`) if they have not added the Supabase message yet.

If `git` or `gh` is missing or not signed in, do not improvise another upload route: give the user
the manual steps from `AIcalc/docs/RELEASING.md`, using the files already packaged here.

## 3. General

- Never commit APK files (they are ignored by `.gitignore`).
- Only the newest version is supported. Never offer or link to an older version anywhere.
- Never delete or rewrite a GitHub release or tag, or the notes and build info of any version.
  The only file removed from an old version folder is its local `AIcalc.apk`, when it is retired.
- Keep this folder clean: only `README.md`, `AGENTS.md`, `.gitignore`, `.github/workflows/` and
  `releases/`.
