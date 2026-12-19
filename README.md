# ATHREON Motion

**Every Movement. Measured.**

ATHREON Motion is a browser-based video-analysis workspace. The current version is a self-contained static website: all HTML, styling and browser logic are inside `index.html`.

## Sport-specific movement analysis

ATHREON Motion has 17 dedicated sport profiles: Sprint, Middle / long-distance running, Long jump, High jump, Hurdles, Javelin, Shot put, Discus, Handball, Football / Soccer, Basketball, Volleyball, Tennis, Badminton, Gymnastics, Strength training and General movement.

Each profile defines its own movement focus, relevant measurements, movement-phase checklist, camera guidance and sport-specific review rules. The analysis is no longer based on the same generic list of joint angles for every discipline.

### Pose model and measurements

The browser loads MediaPipe Pose Landmarker. It first tries the Full model with GPU acceleration, then CPU, and falls back to the Lite model if needed. The model estimates 33 body landmarks. When available, ATHREON Motion uses MediaPipe's estimated 3D world landmarks for joint-angle calculations; it falls back to aspect-ratio-corrected 2D image landmarks where necessary.

Reports can include joint-angle averages, range of motion across the clip, variability, left-right knee and elbow differences, pose-detection coverage, and discipline-specific findings. A pose skeleton overlay can be shown on the video. The report can be included in the exported session JSON.

**Important distinction:** the 17 sport profiles are separate analysis and coaching-rule profiles, not 17 independently trained neural networks. They share the same underlying human-pose model. This version does not yet contain separately trained elite technique models or a generative AI coach. It is an improved sport-aware analysis foundation, not a validated world-class coaching system.

### Current limitations

The current pose model does not directly track balls, rackets, shuttlecocks, bars, throwing implements, exact contact points, ground-reaction forces, external loads, official competition results or tactical context. Movement phases are presented as a discipline-specific review structure; they are not yet automatically detected. A single-camera estimate can be affected by occlusion, perspective, lighting and camera placement. Joint-angle estimates and left-right differences are observations to review, not diagnoses, technique grades or universal performance targets.

To reach a genuinely elite standard, each discipline needs its own validated datasets, task-specific object and event tracking, reference measurements and review by qualified coaches and biomechanics specialists. The current output is not a certified biomechanics assessment, medical assessment or safety clearance.

## Privacy and local processing

The selected video is processed locally in the browser and is not uploaded to an ATHREON server. The MediaPipe library and pose model are downloaded from public sources when the analysis is first run. The app does not require a paid AI API or subscription. MediaPipe documents its task output and privacy information in the [official Pose Landmarker documentation](https://developers.google.com/edge/mediapipe/solutions/vision/pose_landmarker).

## Other included tools

- Import local browser-supported videos.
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

## Deployment

The repository is connected to Vercel and deploys from the `main` branch. A GitHub Actions workflow for GitHub Pages is also present, but GitHub Pages must be enabled in repository settings before that workflow can publish a site.

## Project separation

- Existing ATHREON long-jump web app: unchanged.
- ATHREON Motion Windows desktop source: unchanged.
- This repository: separate browser implementation.

The website does not bundle Kinovea source files or binaries. The separate desktop project was used only as a workflow reference.
