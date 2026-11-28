# Ransom Notes

A two-player word-tile party game. It runs as a static site and can be installed
to a phone's home screen.

## Publish with GitHub Pages

1. Create a GitHub repository and push this project to its `main` branch.
2. In the repository, open **Settings → Pages** and set the source to **GitHub Actions**.
3. The included workflow deploys the game after each push to `main`. Find its URL
   under **Settings → Pages** or in the completed workflow run.

The deployment includes only the game files, not editor settings or other
repository files. Keep the repository public if you want the published game to
be accessible without signing in; GitHub Pages availability for private
repositories depends on the account plan.

## Install on a phone

- **iPhone/iPad:** Open the published URL in Safari, tap **Share**, then
  **Add to Home Screen**.
- **Android:** Open the published URL in Chrome, then choose **Install app** or
  **Add to Home screen** from the browser menu.

The game shell and its word/prompt files are cached for offline use after the
site has been opened once while online. Game data such as settings and scores
is stored on that device and browser.

To run locally, serve this folder from a local web server. The service worker
and data-file loading do not work from a `file://` URL.
