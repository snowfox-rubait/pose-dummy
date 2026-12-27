# Pose Dummy

**Live demo:** https://pose-dummy.snowfox.live/

Single-file 3D pose dummy (Three.js via CDN). Open index.html in a browser.

Pick a joint from the list or click it, then drag it or use the sliders/bend buttons. Drag bends forward/back/sideways on every joint (including pelvis/torso); Shift+drag twists. Alt+drag or the Move dummy sliders translate the whole dummy; root position is saved/exported with poses.
Locked joints (red) ignore drags, sliders, Reset and Load.
Drag empty space to orbit, right-drag (or Ctrl+drag) to pan the camera, scroll/pinch or use the zoom slider/buttons to zoom. Lock camera freezes orbit/pan/zoom; Unlock camera resumes; Reset camera restores the default view. Poses can be named and saved.
Export poses downloads all saved poses (or the current pose if none are saved) as `pose-dummy-poses.json`; Import poses merges poses from such a file into your saved list. Saved poses include the camera, and loading one restores that camera unless camera lock is on. Older pose JSON files without camera data still import.

## AI reference pack

Choose an image size and framing, then use **Export AI reference pack**. It downloads one ZIP containing four pixel-aligned files:

- `*-reference.png` — clean grey mannequin on a plain background, for hosted image models that accept reference images.
- `*-openpose.png` — COCO-18 OpenPose skeleton on black, for OpenPose ControlNet with its preprocessor disabled.
- `*-depth.png` — depth map with near surfaces white and far surfaces black, for an optional depth ControlNet.
- `*.json` — reloadable pose data plus export camera, dimensions, depth range, and OpenPose keypoints.

Use **Fit whole dummy** for a complete full-body reference with margin, or **Current framing** to preserve the current camera target and distance at the selected aspect ratio. Keep the generated image at the same aspect ratio as the exported maps.

## License

MIT — see [LICENSE](LICENSE).
