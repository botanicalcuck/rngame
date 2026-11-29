# Ransom Notes

A word-tile party game with pass-the-phone play and online rooms. It runs as a
static site and can be installed to a phone's home screen.

## Publish with GitHub Pages

1. Create a GitHub repository and push this project to its `main` branch.
2. In the repository, open **Settings → Pages** and set the source to **GitHub Actions**.
3. The included workflow deploys the game after each push to `main`. Find its URL
   under **Settings → Pages** or in the completed workflow run.

The deployment includes only the game files, not editor settings or other
repository files. Keep the repository public if you want the published game to
be accessible without signing in; GitHub Pages availability for private
repositories depends on the account plan.

## Play online

1. Open the published game and choose **Play online**.
2. One player creates a room and shares the displayed room code.
3. Friends enter that code to join. The host can start once at least two
   players are in the lobby; rooms support up to eight players.
4. Everyone builds an answer from the same word bank. After a short reveal
   countdown, the host shows each named answer in turn, then opens anonymous
   voting for another player's answer (you can't vote for your own). Scores
   carry over as the host starts each next round; the room stays open until
   players leave.

Online rooms use PeerJS for signaling and WebRTC for peer-to-peer connections.
Players need an internet connection, and the host must stay in the room for the
game to continue. Active local games and online rooms are saved in the browser;
if a page reloads, choose **Resume saved game** from the main menu. Rejoining an
online room requires the host's room to still be available.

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
