# Warehouse Ready — WebXR training

A small beginner-friendly warehouse pick-and-sort drill built with A-Frame. Point at the glowing carton, pick it up, and place it in the matching color-coded bin. Complete the four-step route and restart for another round.

## Run it

Serve the repository over HTTPS (or use `localhost`) and open `index.html` in a WebXR-capable browser. On a Meta Quest 3, open the secure page in Meta Quest Browser and choose **Enter VR**. The browser's immersive session supplies the fullscreen VR experience; allow motion and VR permissions when prompted.

## Controls

- **Quest controllers:** Aim either laser at the highlighted carton or matching bin and press the trigger.
- **Desktop:** Click the highlighted carton, then the matching bin. WASD moves and mouse-drag/look controls rotate the view.
- **Enter VR:** Starts the browser's immersive WebXR session.
- **Restart drill:** Resets the route at any time.

The scene uses simple primitive geometry, no real-time shadows, and a small number of untextured meshes to keep rendering lightweight for standalone headsets. A-Frame and the display font are loaded from their public CDNs.
