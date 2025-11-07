AR Measurement Tool (WebXR)

A practical proof-of-concept application built using WebXR and Three.js to demonstrate augmented reality hit-testing for real-world distance measurement. This tool allows users to place virtual points on detected real-world surfaces and calculate the distance between them.

Features
Immersive AR: Uses the WebXR Device API for high-quality, pass-through augmented reality.

Surface Detection: Implements WebXR Hit Testing to detect horizontal surfaces (floors, tables, walls).

Measurement: Calculates and displays the real-world distance (in meters and centimeters) between two placed points.

Visual Feedback: Uses Three.js to render a tracking reticle, measurement points, and a persistent measurement line.

UI Overlay: HTML/CSS based UI overlay using the WebXR DOM Overlay feature for interactive controls.

Setup and Running Locally
Prerequisites
You only need a modern web browser and a local server environment.

A WebXR-enabled Device: An Android device with Google Chrome installed and Google Play Services for AR (ARCore) updated.

HTTPS Server: Since WebXR requires a secure context, you must serve this file over https://.

Method A: Quick Deployment (Recommended)
The easiest way to test this project is by hosting the single index.html file on a free static hosting service that provides HTTPS:

GitHub Pages: Upload your code (renamed to index.html) to a new public GitHub repository and enable GitHub Pages on the main branch.

Resulting URL example: https://[username].github.io/project-name/

Netlify/Vercel: Drag and drop the single HTML file for instant, secure hosting.

Method B: Local HTTPS Server
If you prefer to run it locally, you must generate local SSL certificates:

Install Node.js and npm.

Install a local HTTPS server package (e.g., http-server with SSL configuration).

Access the https://localhost:[port] address on your local network (or try https://[Your-Local-IP]:[port]).

Troubleshooting WebXR Support
If you see the error "WebXR not supported on this device" even though your device supports ARCore, it is almost certainly a security context issue.


How to Use
Open the HTTPS URL on your AR-enabled phone's browser.

Tap the "Start AR" button. (The browser will ask for camera permission).

Slowly move the phone around to allow the AR session to detect and track a surface.

A green reticle will appear when a surface is found.

Tap the screen to place the first red measurement point.

Move the phone to the next location and tap the screen again to place the second red measurement point.

The distance will be displayed in the center of the screen, and a cyan line will connect the points.

Technology Stack
Three.js (r128): 3D Rendering Engine.

WebXR Device API: For Augmented Reality session management and Hit Testing.

HTML5 / CSS3: For the UI overlay and controls.








