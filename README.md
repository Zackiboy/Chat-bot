# Chat Bot — Personal Assistant Interface

A JARVIS-inspired, dark interface with a glowing blue / purple orb.

## Included in this first version

- Responsive single-page website. No package installation or build step.
- Browser speech input where supported, plus optional spoken replies.
- Camera preview with an explicit browser permission prompt. The camera is off by default; this app does not record or upload video.
- Local memory vault. Notes are saved in this browser using `localStorage`, and can be reviewed or deleted.
- Local chat history, quick commands, date/time, web search shortcuts, and website launch links.
- Privacy and connection settings.

## Important limitations

This is a free, static browser app. It does **not** include a hosted language model, so it is not yet a full open-ended AI assistant. It handles the commands listed in the interface. A real AI model needs a server-side integration with an API key stored securely on the server; never put a private API key in `index.html` or another public frontend file.

The website shortcuts open services in a new tab. They do not sign in to accounts or grant this app access to them.

Memory and chat history stay in the current browser profile. They do not sync between devices. Browser speech recognition may be processed by the browser or its speech provider.

## Run locally

Open `index.html` in a modern browser. For microphone and camera permissions, use HTTPS or localhost (GitHub Pages provides HTTPS).

## GitHub Pages

After the repository is public, enable GitHub Pages in **Settings → Pages** and select **Deploy from a branch**, branch **main**, folder **/(root)**. The site will be served from `index.html`.

## Privacy

- Camera is off on page load and starts only after the user presses **Enable camera** and grants browser permission.
- The preview is not recorded, stored, or uploaded by this app.
- Saved memory and chat history can be removed in Settings.
