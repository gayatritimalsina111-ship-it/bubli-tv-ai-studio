# Bubli TV AI Studio — free starter

## Run it
1. Extract the ZIP.
2. Open `index.html` in Chrome, Edge, Firefox or Safari.
3. Use Video studio to create a scene plan; use Characters & voices to edit the library and test device voices.
4. Export JSON/TXT backups from Projects & export.

## Publish free
Use GitHub Pages:
1. Create a GitHub account and a new public repository named `bubli-tv-ai-studio`.
2. Upload `index.html` to the repository root.
3. Open Settings → Pages.
4. Under Build and deployment, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
5. Wait for the published URL shown in Pages.

## Important limitations
This is a working front-end prototype, not yet an AI video renderer. It creates/edit storyboards, stores character descriptions and uploaded reference images in the current browser, previews voices available on that device, and exports project files. Browser voice playback is not a persistent voice identity and may vary by device. The browser stores image data locally, so avoid very large images and export backups.

To add actual generated video, lip-sync, music and consistent cloud voices, connect a video-generation model, a TTS provider and a lip-sync/audio-video pipeline through a secure backend. Keep API keys on the server; never put secret keys in browser JavaScript. Check each provider's current free limits, commercial-use terms and age/parent/guardian requirements before signing up or publishing.
