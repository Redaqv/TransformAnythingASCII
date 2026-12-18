TransformAnythingASCII

<img width="1919" height="944" alt="Capture d&#39;écran 2026-12-18 014732" src="https://github.com/user-attachments/assets/566760c7-1d42-4460-82f8-17f36a8e3ec8" />

A single-file web page that turns any image, animated GIF or video into a full-screen ASCII art wallpaper. Move the cursor over it and the characters get pushed around, then spring back into place.

No build step, no dependencies. Open ascii-wallpaper.html in a browser.

Features
Any image becomes ASCII. JPG, PNG, WebP and more, scaled to cover the whole screen.
Animated GIFs and video. GIF and animated WebP play with their original timing. MP4 and WebM work too.
Cursor interaction. Characters near the pointer are pushed away, pulled in, or swirled, dragged along by fast movement, and settle back with a spring effect. The effect only moves characters and never changes their color. Works with touch too.
Colors. Keep the image's colors or use a monochrome look.
Live settings. Character size, cursor radius, effect type, color on/off, invert brightness, optional character scrambling, pause.
Drag and drop. Drop a file anywhere on the page to convert it.
Quick start
Open transformanytoasciiV1.1.html.
Click Choose image, GIF or video, or drop a file on the page.
Move your cursor over the art.

Press H to hide or show the settings panel.

Use a fixed wallpaper

Set the path at the top of the script:

js
const IMAGE_SRC = "wallpaper.gif";

Browsers block reading pixels from pages opened as file://, so serve the folder locally for this option:

bash
python -m http.server
or
npx serve

Then open http://localhost:8000/transformanytoasciiV1.1.html. The Choose button and drag and drop work without a server.

How it works
The image is drawn into a tiny canvas with one pixel per character cell.
Each pixel's brightness picks a character from a ramp running from light (.) to dense (@). Its color tints the character.
A <canvas> draws the characters. Each one is a small spring-driven particle that the cursor pushes around.
For animations, every new frame is converted to characters again. Contrast is smoothed between frames to avoid flicker.
Customizing

All settings are at the top of the script:

Setting	What it does
IMAGE_SRC	Default image, GIF or video to load
RAMP	Characters used from dark to bright
BG	Background color
MONO_DIM, MONO_BRIGHT	Colors for monochrome mode
state	Default character size, radius, effect, colors

To use it as a site background, delete the settings panel in the HTML and set your preferred values in state.

Browser support
Chrome, Edge and Safari 17+ decode GIF frames directly for accurate timing.
Firefox and older browsers use a slightly less precise fallback, sampled about 25 times per second.
Large GIFs are heavy to convert frame by frame. If playback stutters, increase the character size.
