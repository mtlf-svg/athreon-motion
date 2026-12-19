# ATHREON Motion Web

**Every Movement. Measured.**

A browser-native video-analysis workspace inspired by the practical workflow of the separate ATHREON Motion desktop project.

## Features

- Import local browser-supported videos. Video files stay in the browser; they are not uploaded.
- Play, pause, restart, seek, mute and change playback speed.
- Step through frames with a configurable frame interval.
- Compare two videos side by side, with optional time synchronization.
- Draw distance lines, angles and freehand annotations.
- Calibrate measurements against a known real-world distance.
- Keep a measurement history with frame and time references.
- Capture annotated still frames as PNG.
- Save session metadata locally and export sessions as JSON.

## Run locally

No build step, package manager, API key or server is required. Open `index.html` in a recent desktop browser. For best compatibility, serve this folder with a static server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## GitHub Pages

This repository includes a GitHub Actions workflow at `.github/workflows/deploy-pages.yml`.

1. Open **Settings → Pages**.
2. Set **Build and deployment → Source** to **GitHub Actions**.
3. Open **Actions** and check the Pages deployment workflow.

The site deploys automatically from `main` after Pages is enabled. GitHub documents this setup in its [Pages publishing guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Browser limits and accuracy

This is a static, local-first web application. Selected videos remain in the browser and are not uploaded. The app does not currently contain AI pose estimation, automatic event recognition, cloud accounts, a server database or the complete native camera integrations of the Windows desktop version.

The FPS setting controls frame-step interval; browsers do not reliably expose the exact source-video frame rate for every format. Distance measurements require a valid in-frame calibration and depend on camera perspective and lens geometry. Treat them as video-plane measurements, not certified biomechanics measurements.

Video decoding depends on browser codec support. MP4 with H.264 and WebM are generally suitable choices in current desktop browsers.

## Project separation

- Existing ATHREON web app: unchanged.
- ATHREON Motion Windows desktop source: unchanged.
- This repository: separate browser-native implementation.

The browser edition does not bundle Kinovea source files, assemblies or binaries. The separate desktop project was consulted only as a workflow reference.
