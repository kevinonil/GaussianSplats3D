# GitHub Pages deployment

The `Deploy Gaussian Splats 3D demo` workflow builds the original Three.js viewer, downloads the official sample scenes, and publishes the demo directory to GitHub Pages. The viewer disables SharedArrayBuffer-based sorting so it can run on static hosting without custom response headers.
