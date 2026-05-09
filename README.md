# StrideMirror — site

Public-facing web pages for the **StrideMirror** iOS app.

This repository contains:

- `index.html` — landing page
- `privacy.html` — privacy policy (English)
- `privacy.zh.html` — 隐私政策（简体中文）
- `style.css` — shared styles

## Hosting

Served via **GitHub Pages** at `https://<owner>.github.io/<repo>/`.

The privacy policy URL filed in App Store Connect is the absolute URL of
`privacy.html` (and the Chinese variant for the zh-Hans App Store listing).

## Deploying

GitHub Pages auto-deploys from the `main` branch's repo root on every push.
After enabling Pages in repo Settings → Pages → "Deploy from branch: main /
(root)", changes go live within a minute or two.

## What this repo intentionally does NOT contain

- App source code
- Algorithms
- User data
- Build artefacts

The app's source is kept in a separate **private** repository.
