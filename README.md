# PinkRunner

A tiny, static pink-themed endless runner. No build step, external packages, or backend required.

## Play locally

Open `index.html` in a modern browser. Press **Space** or **Up Arrow** to jump; on a phone or tablet, tap the game or use the **Jump** button. The sound button toggles the generated sound effects. Your best score is saved in this browser.

## Embed on Wix

1. Publish this folder to any static web host that serves HTTPS (for example, GitHub Pages or a static site host).
2. In the Wix editor, choose **Add Elements > Embed Code > Embed a Site**.
3. Paste the published HTTPS URL, then resize the embed to fit. A wide 2:1 frame works well; the game adapts to narrower screens.

The game stores the best score in the browser's local storage for its own origin. Wix's embed may isolate that storage depending on browser privacy settings.
