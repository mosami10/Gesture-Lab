# PRISM · Gesture-Lab

**[Kinetic Room](https://github.com/mosami10/Playlab)** is the maintained version. Open **More experiments → PRISM** there for the camera studio, or use the new Orbit, Air ink, Gravity, Echo and Pulse tools with a mouse or touchscreen.

This repository preserves the original eight-mode camera experiment. It uses MediaPipe Holistic landmarks and Canvas 2D to turn body motion into visual effects.

| Mode | What it does |
| --- | --- |
| Debug Scan | Inspect detected landmarks. |
| Air Draw | Paint with a pinch. |
| Hand Connect | Link the two hands with animated lines. |
| Particle Text | Disturb words made of particles. |
| Night Vision | Apply a live camera filter. |
| Neon Ripple | Create waves at the fingertips. |
| Clone Trail | Layer earlier silhouettes behind the current frame. |
| Gravity Sandbox | Repel, attract and swirl particles. |

## Run the original

Run `python3 -m http.server 8080 --bind 127.0.0.1` from this folder and visit [localhost:8080](http://localhost:8080/). Allow camera access when ready. The original needs a webcam, internet access and a browser with Canvas support. Close the tab to release the webcam.

For the shared tracker with a stop button, see [Kinetic Room’s camera code](https://github.com/mosami10/Playlab/blob/main/prism/js/core/tracker.js).
