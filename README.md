# Pose Dummy

**Live demo:** https://pose-dummy.snowfox.live/

Single-file 3D pose dummy (Three.js via CDN). Open index.html in a browser.

Pick a joint from the list or click it, then drag it or use the sliders/bend buttons. Drag bends forward/back/sideways on every joint (including pelvis/torso); Shift+drag twists. Alt+drag or the Move dummy sliders translate the whole dummy; root position is saved/exported with poses.
Locked joints (red) ignore drags, sliders, Reset and Load.
Drag empty space to orbit, right-drag (or Ctrl+drag) to pan the camera, scroll/pinch or use the zoom slider/buttons to zoom. Lock camera freezes orbit/pan/zoom; Unlock camera resumes; Reset camera restores the default view. Poses can be named and saved.
Export downloads all saved poses (or the current pose if none are saved) as `pose-dummy-poses.json`; Import merges poses from such a file into your saved list.

## License

MIT — see [LICENSE](LICENSE).
