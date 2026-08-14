# lakshmanaprabhu.github.io

Personal GitHub Pages site — a landing page listing published Flutter/Dart packages.

This repo is named to match the GitHub Pages "user site" convention, so once Pages is enabled it serves directly at `https://lakshmanaprabhu.github.io/` (no subpath, no build step — it's plain HTML/CSS).

## Enabling Pages

After this repo exists on GitHub (must be **public** for Pages on the free plan):

1. Repo **Settings → Pages**
2. Source: **Deploy from a branch**
3. Branch: `main`, folder `/ (root)`
4. Save — the site goes live at `https://lakshmanaprabhu.github.io/` within a minute or two.

## pub.dev Publisher domain verification

This repo's root is also where a Google domain-verification file would need to live, if verifying `lakshmanaprabhu.github.io` as a pub.dev Publisher domain (see https://pub.dev/publishers). When Google/pub.dev issues a verification HTML file (something like `google1234567890abcdef.html`), drop it in this repo's root alongside `index.html` and push — it becomes reachable at `https://lakshmanaprabhu.github.io/google1234567890abcdef.html`, which is exactly what the verification step checks for.

## Local development

No build step. Open `index.html` directly in a browser, or serve the folder with any static server, e.g.:

```
python3 -m http.server 8000
```
