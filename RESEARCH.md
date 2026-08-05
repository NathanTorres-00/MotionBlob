# Research notes — how the "motion blob" interaction actually works

Background for the tool. This is the reasoning behind which techniques got built and why.

---

## 1. What TouchDesigner is actually doing

The look in your reference images comes from a small chain of operators, not one magic node.
The canonical TouchDesigner recipe is:

**Video In TOP → Difference TOP → Threshold TOP → Blob Track TOP → CHOP → geometry/shader**

Each step throws away information, and that reduction *is* the aesthetic:

1. **Difference** — subtract a reference frame from the live frame. What's left is only what changed.
2. **Threshold** — crush that to pure black and white. Now you have a binary motion mask.
3. **Blob Track** — find connected white regions, return position, size, and ID per region.
4. **Route to CHOPs** — those numbers drive particles, lines, text, lighting, anything.

Two important details from the Derivative docs:

- **Blob Track TOP has two modes.** With one input it uses OpenCV's `SimpleBlobDetector`,
  which needs no reference frame but only returns *position and radius* — no shape. With a
  second input connected it switches to **background subtraction**, which is dramatically
  faster and gives real blob extents. That's why the tool exposes both: `Frame difference`
  (no reference needed, reacts to change) and `Background subtract` (learns a reference,
  isolates the subject).
- **Optical Flow TOP is a different thing entirely.** It doesn't identify objects — it
  reports *that* something moved and in which direction, encoding X-motion in the red channel
  and Y-motion in green. Blob tracking answers "where is it"; optical flow answers "which way
  is it going." The tool implements a coarse block-matching version of this as a third mode,
  which is what drives the velocity vectors and the more turbulent-looking output.

## 2. Why the two reference images look different

They're the same pipeline with different renderers hung off the end.

**The green wireframe (ballet).** The mesh isn't tracking the body — it's tracking a *point
set* derived from the motion mask, then triangulating it. Delaunay triangulation is the
standard choice because it maximizes the minimum angle, which avoids the ugly slivers you
get from naive edge-joining. The characteristic look — mesh that clings to the dancer but
also throws long spans across the staircase — comes from *not* culling long edges. Culling
them (the Max Edge Length control) tightens the mesh onto the subject; leaving them creates
that architectural web across the whole frame. The cyan boxes with float coordinates are the
blob bounding boxes rendered raw, the way a debug view would.

**The white constellation (dancer in the garage).** Same points, no triangulation — just
proximity links (connect any two points closer than *r*) and dots. This is a force-graph
render, not a mesh. The detection labels and confidence percentages ("tennis racket 99.98%")
are the visual vocabulary of an object-detection debug overlay — YOLO/COCO output. Notably
the label is *wrong* for the subject, which is part of the appeal: it reads as a machine
mis-seeing a human. That's why the tool generates labels from a COCO-style class list with
plausible-but-arbitrary confidence values, seeded per blob so they don't flicker.

## 3. Design decisions this drove

| Problem | Decision |
|---|---|
| Still images have no motion to difference | Added a **Sobel edge/contrast** mode so the same pipeline runs on photographs — energy comes from detail instead of change |
| Raw frame differencing is extremely twitchy | Added a **decay accumulator**: `field = max(field × decay, energy)`. Motion fades rather than vanishing, which is what makes trails and ghosting possible |
| Points jump between frames, mesh strobes | **Nearest-neighbour temporal matching** between frames, then lerp toward the new position. Also yields per-point velocity for free |
| Detection labels flickered every frame | Blobs carry a persistent **tag** across frames (matched by centroid proximity); labels are hashed from the tag, so they stay put |
| Full-res analysis is far too slow at 1080p | Analysis runs on a **separate low-res buffer** (128–512px wide) and coordinates are scaled up at draw time. Detection quality and render quality are decoupled |
| Delaunay is O(n²)-ish in the naive form | **Bowyer–Watson** incremental insertion with a hard point cap. At ~300 points this is well under a millisecond per frame |
| Bloom on a 4K canvas every frame | Bloom renders at **quarter resolution** and scales up — visually identical, ~16× cheaper |

## 4. Browser MP4 export

`MediaRecorder` historically only wrote WEBM. Chrome shipped **MP4 container support**
(H.264 video / AAC audio) for `MediaRecorder`, and Safari has supported MP4 recording since
17. So `canvas.captureStream()` → `MediaRecorder` with `video/mp4;codecs=avc1` produces a real
MP4 with no WASM transcoder in the bundle.

The tool probes a codec list in order of preference and falls back to WEBM on Firefox, telling
you which one you got and printing the one-line ffmpeg command if you need to convert. Render
width is forced to an even number, because H.264 encoders reject odd dimensions with 4:2:0
chroma subsampling.

---

## Sources

- [Blob Track TOP — TouchDesigner Documentation](https://docs.derivative.ca/Blob_Track_TOP)
- [Optical Flow TOP — TouchDesigner Documentation](https://docs.derivative.ca/Optical_Flow_TOP)
- [Blob Tracking Tricks in TouchDesigner — The Interactive & Immersive HQ](https://interactiveimmersive.io/blog/touchdesigner-resources/blob-tracking-tricks-in-touchdesigner/)
- [Understanding Blob Tracking in TouchDesigner — Medium](https://medium.com/@roselyn.ae3/the-art-of-digital-flow-understanding-blob-tracking-in-touchdesigner-0ec1c445e998)
- [Understanding Optical Flow in TouchDesigner — Medium](https://medium.com/@roselyn.ae3/the-invisible-currents-understanding-optical-flow-in-touchdesigner-47e12df509e3)
- [Trace and Blob Tracking Effect with TouchDesigner — AllTouchDesigner](https://alltd.org/trace-and-blob-tracking-effect-with-touchdesigner/)
- [Intent to ship: MP4 container support for MediaRecorder — Chromium blink-dev](https://groups.google.com/a/chromium.org/g/blink-dev/c/p1OMVj1FrMI)
- [MP4 container support for MediaRecorder — Chrome Platform Status](https://chromestatus.com/feature/5163469011943424)
- [MediaRecorder() constructor — MDN](https://developer.mozilla.org/en-US/docs/Web/API/MediaRecorder/MediaRecorder)
