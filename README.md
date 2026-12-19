# ATHREON Motion

**Every Movement. Measured.**

ATHREON Motion is a browser-based video-analysis workspace. The current version is a self-contained static website: all HTML, styling and browser logic are inside `index.html`.

## Included in this version

- Import local browser-supported videos. Video files stay in the browser and are not uploaded.
- Video playback, seeking, slow motion and frame stepping.
- Side-by-side comparison of two videos.
- On-video annotations and drawing tools.
- Distance and angle measurements.
- Scale calibration using a known real-world distance.
- Local session metadata and measurement history.
- Export of session data as JSON and annotated frame captures as PNG.

## Run locally

Open `index.html` in a recent desktop browser, or serve this folder with a static server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish with GitHub Pages

A GitHub Actions workflow is included at `.github/workflows/deploy-pages.yml`. It enables/configures Pages and deploys the repository root when changes are pushed to `main`.

The public website will be available at:

`https://mtlf-svg.github.io/athreon-motion/`

The first workflow run can take a little time to complete. Check the **Actions** tab for its result and **Settings → Pages** for the published URL.

## Browser limits

This is a local-first static app. It does not currently contain AI pose estimation, automatic event recognition, cloud accounts, a server database or a complete native camera integration. Video decoding depends on browser codec support. Frame-step timing uses the FPS setting and should not be treated as verified source-video frame-rate metadata. Distance measurements depend on a valid calibration and camera perspective and are not certified biomechanics measurements.

## Project separation

- Existing ATHREON long-jump web app: unchanged.
- ATHREON Motion Windows desktop source: unchanged.
- This repository: separate browser implementation.

The website does not bundle Kinovea source files or binaries. The separate desktop project was used only as a workflow reference.
