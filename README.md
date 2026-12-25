# CineBox

CineBox is a React + Vite app packaged for Android with Capacitor.

## Local development

Requirements: Node.js 20 and npm.

```bash
npm install
npm run dev
```

## Build Android APK with GitHub Actions

1. Push this project to the `main` branch of your GitHub repository.
2. Open **Actions → Build CineBox Android APK**. You can also run it manually with **Run workflow**.
3. When the workflow succeeds, download the `cinebox-debug-apk` artifact.

The workflow creates a debug APK, not a Play Store-signed release.

## TMDB

Open the app's TMDB settings and enter a TMDB v3 API key. The previously embedded key has been removed because it was exposed in source code. Rotate that key in your TMDB account before using a replacement. Keys entered in the app are stored in this device's local storage; they are not a secure server-side secret.

## Playback status

TMDB and Jikan provide catalogue metadata, not playable video streams. Catalogue results therefore no longer point to unrelated sample videos. To test playback, add a video URL that you own or are authorized to use in **Add Media**. Real provider/extension-based playback has not yet been integrated.
