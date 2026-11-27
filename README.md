# AI calc releases

Every published version of **AI calc**, the exact, high-precision scientific calculator for
Android by Ajirix Technologies.

**Download the newest version:**
<https://github.com/ALEXeddy19/aicalc-releases/releases/latest/download/AIcalc.apk>

This repository holds release notes and build details only. The APK files themselves are attached
to each [GitHub release](https://github.com/ALEXeddy19/aicalc-releases/releases). The website's
Download button always serves the newest one.

## Versions

| Version | Status | Date | Notes |
|---|---|---|---|
| 1.0.1 | Prepared | 27 Nov 2026 | [Release notes](releases/v1.0.1/release-notes.md) |

## Folder layout

```
releases/
  v1.0.1/
    AIcalc.apk          the signed APK (not committed; uploaded to the GitHub release)
    release-notes.md    the text shown on the GitHub release
    build-info.json     version, size, SHA-256 fingerprint and date of the packaged APK

The AI asks before packaging a new build and asks again before publishing it.
```

## One-time setup on a new computer

1. On GitHub create the **public** repository `ALEXeddy19/aicalc-releases` **without** a README.
2. In this folder run:
   ```
   git init -b main
   git remote add origin https://github.com/ALEXeddy19/aicalc-releases.git
   git add .
   git commit -m "Set up the releases repository"
   git push -u origin main
   ```
3. Install the GitHub CLI (<https://cli.github.com>) and sign in once with `gh auth login`.

---

© 2026 Ajirix Technologies · successajir@gmail.com
