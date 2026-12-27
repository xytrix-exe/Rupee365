# Rupee 365 PWA

## Install from an Android phone
A PWA must be served from an HTTPS website (or localhost) for Chrome to install it. Opening `index.html` directly from Downloads is not enough.

1. Upload the contents of this folder to an HTTPS static host (for example, a GitHub Pages site).
2. Open that HTTPS site in Chrome on Android.
3. Open Chrome's ⋮ menu and choose **Install app** or **Add to Home screen**.
4. Launch Rupee 365 from the home screen.

## Important notification limitation
This build stores savings locally and works offline after the first successful load. Browser-based apps cannot guarantee an exact daily notification at 9 PM while fully closed without a push-notification service/server. The reminder controls request notification permission and store the user's preference, but they do not pretend to provide guaranteed scheduled delivery. For guaranteed closed-app reminders, use a native Android build or add a push service.

Savings data is stored in this browser's localStorage. Export a JSON backup before clearing browser data or changing browsers/devices.
