# AI calc releases

Releases of **AI calc**, the exact, high-precision scientific calculator for Android by Ajirix
Technologies.

**Only the newest version is supported.** When an update is published, installed copies are
told to update, and older versions can be blocked from use (see *Retiring old versions* below).
Older releases stay here only as a record; the website never offers them.

**Download the newest version:**
<https://github.com/ALEXeddy19/aicalc-releases/releases/latest/download/AIcalc.apk>

This repository holds release notes and build details only. The APK files themselves are attached
to each [GitHub release](https://github.com/ALEXeddy19/aicalc-releases/releases). The website's
Download button always serves the newest one, and the website shows no list of older versions.

Publishing a release runs `.github/workflows/rebuild-website.yml`, which rebuilds the website
through a Netlify build hook; the site copies the newest `AIcalc.apk` during that build and
serves it from its own address. The workflow needs the repository secret `NETLIFY_BUILD_HOOK`
(setup steps are at the top of the workflow file).

## Versions

| Version | Status | Date | Notes |
|---|---|---|---|
| 1.2 | Prepared | 24 Dec 2026 | [Release notes](releases/v1.2/release-notes.md) |
| 1.1 | Published | 20 Dec 2026 | [Release notes](releases/v1.1/release-notes.md) |
| 1.0.2 | Retired | 5 Dec 2026 | [Release notes](releases/v1.0.2/release-notes.md) |
| 1.0.1 | Retired | 27 Nov 2026 | [Release notes](releases/v1.0.1/release-notes.md) |

Status values: **Prepared** (packaged, not yet on GitHub), **Published** (the current version),
**Retired** (replaced by a newer version and no longer supported).

## Retiring old versions

Publishing a new version retires the previous one:

1. Its README row changes from **Published** to **Retired**.
2. Its local `AIcalc.apk` is deleted from `releases/v<old>/` (the release notes and
   `build-info.json` stay as a record; the GitHub release and tag are never deleted).
3. An `update` message in Supabase tells installed copies to update. Use mode `prompt` for a
   normal update, or `blocking` to make every older version unusable until it is updated
   (see `AIcalc/docs/REMOTE_MESSAGES.md`).

## Folder layout

```
releases/
  README.md             what the version folders are
  v<version>/
    AIcalc.apk          the signed APK (not committed; uploaded to the GitHub release)
    release-notes.md    the text shown on the GitHub release
    build-info.json     version, size, SHA-256 fingerprint and date of the packaged APK
```

Only the current version folder holds an `AIcalc.apk`. The AI asks before packaging a new build
and asks again before publishing it.

## Working copy

The local copy lives at `C:\Flutter\FlutterProjects\aicalc-releases`; the app's release
process (`AIcalc/docs/RELEASING.md`) and `AGENTS.md` both expect it there.

On a new computer:

```
cd C:\Flutter\FlutterProjects
git clone https://github.com/ALEXeddy19/aicalc-releases.git
```

Then install the GitHub CLI (<https://cli.github.com>) and sign in once with `gh auth login`.

If the `NETLIFY_BUILD_HOOK` secret is not set, the workflow fails with a message; rebuild the
website by hand after publishing (Netlify → Deploys → Trigger deploy) or run the workflow again
once the secret is set (Actions → Rebuild website → Run workflow).

---

© 2026 Ajirix Technologies · successajir@gmail.com
