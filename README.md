# Motion Blob Tool

A self-contained motion-tracking visualizer. Drop in an image or video, and it isolates
movement, reduces it to blobs and feature points, then redraws that data as a wireframe
mesh, a constellation, and an analysis HUD — the TouchDesigner blob-track look, in a browser.

**[▶ Open the live tool](https://nathantorres-00.github.io/MotionBlob/)** — or download the repo and
double-click **motion-blob-tool.html**. No install, no server, no dependencies, nothing uploaded.
Your media never leaves your machine.

![status](https://img.shields.io/badge/dependencies-none-4ef08a?style=flat-square)
![status](https://img.shields.io/badge/export-MP4%20%2B%20PNG-39d3ff?style=flat-square)
![status](https://img.shields.io/badge/license-MIT-6b7684?style=flat-square)

---

## Quick start

1. Drag a video or image onto the window.
2. Pick a preset from the top of the right panel to get in the neighborhood.
3. Dial in **Sensitivity** first — it's the single most important slider. Too high and nothing
   shows; too low and the whole frame lights up.
4. Hit **Record** (or **Record full clip**) to export.

**Shortcuts:** `Space` play/pause · `H` hide panel · `R` record · `S` save PNG ·
drag the canvas to pan · scroll to zoom.

---

## The controls that matter most

### Detection — this is where the effect lives

| Control | What it does |
|---|---|
| **Motion Source** | How movement is found. `Frame difference` = classic, reacts only to what's changing right now. `Background subtract` = learns a static background and isolates anything that doesn't belong (best for locked-off shots). `Optical flow` = block-matching that measures direction and speed, not just change. `Edges / contrast` = no motion at all, tracks detail — **this is the mode for still images**. |
| **Sensitivity** | The threshold. Lower = more of the frame counts as motion. |
| **Pre-blur** | Softens the frame before analysis. Raise it to kill video noise and grain false-positives. |
| **Motion Persist** | How long detected motion decays. 0 = crisp and twitchy, 0.9 = smeared and ghostly. |
| **Min Blob Size** | Discards small specks. Raise it if you're getting confetti. |
| **Point Spacing** | Grid size for feature points. Small = dense mesh (slower), large = sparse. |
| **Temporal Smooth** | Damps point jitter frame to frame. High values make the mesh glide instead of snap. |
| **Analysis Res** | Detection resolution. Drop to 128–192 if your framerate tanks; raise to 384–512 for fine detail. |

### Wireframe Mesh (your first reference)

`Delaunay triangulation` is the one that matches the ballet image. **Max Edge Length** is the
key control — it culls long stringy edges so the mesh hugs the subject instead of spanning
the whole frame. `Nearest neighbours` gives a looser, more organic web. `Chained polyline`
draws one continuous path through every point. `Blob hulls only` outlines each moving region.

### Constellation (your second reference)

Points plus proximity links. **Link Radius** controls how far apart two points can be and
still connect; **Links / Point** caps the density so it doesn't turn into a solid sheet.
**Drift Lag** makes the constellation trail slightly behind the real motion — that's what
gives it the floating, weightless feel.

### Analysis HUD

Bounding boxes with labels. **Label Style** switches between coordinate readouts, fake
detection labels with confidence percentages, code fragments, and velocity vectors. You can
also type your own comma-separated labels in the custom field.

---

## Export

- **Save PNG** — the current frame at full render resolution.
- **Record** — starts and stops manually. Records exactly what's on the canvas.
- **Record full clip** — rewinds the video to 0, plays it through once, stops automatically.

Set **Render Height** and **Aspect** in the Output group before recording — 9:16 for vertical,
2.39:1 for scope, and so on. The panel header tells you whether your browser is writing
**MP4** or falling back to **WEBM**.

> **MP4 note:** Chrome 130+ and Safari 17+ encode H.264 MP4 directly from the canvas. Firefox
> only writes WEBM. If you end up with a WEBM, convert it losslessly-ish with:
> `ffmpeg -i input.webm -c:v libx264 -pix_fmt yuv420p -crf 18 output.mp4`

Recording captures in real time, so a 30-second clip takes 30 seconds. If the framerate drops
below your target, lower **Analysis Res**, **Max Points**, or **Render Height** first —
those three account for most of the cost.

---

## Presets

| Preset | Look |
|---|---|
| **Ballet Wireframe** | Green Delaunay mesh + cyan coordinate boxes — your first reference |
| **Constellation Dancer** | White point cloud with detection labels — your second reference |
| **Ghost Trails** | Long echo, cyan web, heavy bloom |
| **Still Life Scan** | Edge-based, for photographs |
| **Surveillance** | Many small boxes, velocity vectors, scanlines and grain |
| **Heat Bloom** | Orange filled facets, optical flow, chromatic split |

**Export .json** saves your current settings; **Import .json** loads them back. **Randomise**
scrambles everything except source framing and output settings — good for finding accidents.

---

## Troubleshooting

**Nothing appears.** Sensitivity is probably too high, or you loaded a still image while in a
motion mode — switch Motion Source to `Edges / contrast`. (The tool does this automatically
when you drop an image.)

**The whole frame lights up.** Sensitivity too low, or the camera is moving. On handheld
footage, use `Frame difference` rather than `Background subtract` and raise Pre-blur.

**Mesh edges span the entire frame.** Lower Max Edge Length.

**It's slow.** Analysis Res → 192, Max Points → 150, Bloom → 0, Render Height → 720.

**Video won't load.** Browsers only decode what they support natively — H.264 MP4 and WEBM are
safe. ProRes and HEVC MOV files often won't play.
