# Vector Aim

Vector Aim is an original browser-based 3D aim trainer. It uses WebGL for rendering and has no third-party dependencies.

## Run
Open index.html in a desktop browser with WebGL support. Click Start training to capture the mouse. If pointer lock is unavailable, it automatically switches to cursor aiming.

- Mouse: look around / aim
- Left mouse button: shoot
- Escape: pause / release the mouse

Choose Flick, Motion, or Burst, then adjust target size, sensitivity, vertical FOV, and round length. Local high scores are stored per drill, target size, and round duration when browser storage is available.

## Develop
All HTML, CSS, JavaScript, and WebGL shaders are in index.html. No build step is required. To host it, put index.html in a static website's root directory.

The renderer requires hardware-accelerated WebGL support. The game's logic has been tested with a simulated DOM and WebGL context; full browser rendering and mouse capture have not been verified in the embedded ChatGPT browser.
