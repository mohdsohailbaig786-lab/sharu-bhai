# Sharu Bhai — Sohail Studio

Animated 3D web companion. [Open the demo](https://mohdsohailbaig786-lab.github.io/sharu-bhai/).

- Walk, Idle, and a 15-second Open arms pose. Drag to rotate; scroll or use zoom buttons. Reset restores the view. Save PNG exports the canvas with a transparent background.
- The standing body, costume, jewelry and joint animation are procedural. The textured lion head is cropped from [Mint African Lion](https://mint.gg/free-3d-models/african-lion), licensed [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). Source checked January 1, 2027. The original GLB is a static quadruped; it is fetched at runtime.
- The canvas checks foreground pixels with WebGL readPixels. The stage exposes data-pixel-samples and marks a loaded Mint crop with data-head="mint". A procedural placeholder is shown if the external GLB fails.
- Requires WebGL and internet access for Three.js and the Mint model. This is a webpage, not a cross-tab browser extension.
