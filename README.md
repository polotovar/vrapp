# Warehouse Ready — WebXR training

A medium-level warehouse pick-and-sort drill built with A-Frame for WebXR. Every round randomizes the pick-list order and carton locations. Match the SKU and color on the in-world pick list, pick cartons in sequence, and sort each into its matching bin. Incorrect picks and bins are counted; there is no timer, so trainees can learn at a comfortable pace.

## Run it

Serve the repository over HTTPS (or use `localhost`) and open `index.html` in a WebXR-capable browser. On a Meta Quest 3, open the secure page in Meta Quest Browser and choose **Enter VR**. The browser's immersive session supplies the fullscreen VR experience; allow motion and VR permissions when prompted.

## Controls

- **Quest controllers:** Aim either laser at the carton, matching bin, or in-world **RESET DRILL** control and press the trigger.
- **Desktop:** Click the highlighted carton, then the matching bin. Click **Reset drill** to reshuffle the pick list and carton positions.
- **Enter VR:** Starts the browser's immersive WebXR session.

The scene uses simple primitive geometry, no real-time shadows, and a small number of untextured meshes to keep rendering lightweight for standalone headsets. A-Frame is loaded from its public CDN.
