# Liquid Player

A small Spotify player with a liquid-glass look, synced lyrics, queue, search and artist pages.
It runs entirely in the browser (GitHub Pages) and plays music itself, so the Spotify app does not need to be open.

**Requires Spotify Premium.** Playback is not supported on iOS browsers.

## Features

- Playback inside the page (Spotify Web Playback SDK)
- Synced lyrics (LRCLIB) with a fade on the lines that go by
- Smooth cover and background transitions between songs
- Playlists, Liked Songs, queue (with your own removable queue), history
- Search for songs, artists and albums, with recent searches and suggested artists
- Artist and album pages
- Layouts for a compact window, a widescreen window and a vertical monitor
- Installable as an app (PWA), keyboard shortcuts (press `?`)

## Setup

1. Create an app at <https://developer.spotify.com/dashboard> and enable **Web API** and **Web Playback SDK**.
2. In the app's **Redirect URIs**, add the exact URL of your page, with a trailing slash, for example
   `https://YOUR-USER.github.io/YOUR-REPO/`
3. In **User Management**, add the email of your Spotify account (apps in development mode only allow listed users).
4. Put your **Client ID** in `config.js`:

   ```js
   const CLIENT_ID = "your-client-id";
   ```

   The Client ID is not a secret. Never publish a Client Secret (this app does not use one).
5. Enable GitHub Pages for the repository and open the page.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| Space | Play / pause |
| ← → | Seek 5 seconds |
| ↑ ↓ | Volume |
| N / P | Next / previous (P restarts the song after 3 seconds) |
| M | Mute |
| S / R | Shuffle / repeat |
| L | Lyrics / cover only |
| / | Search |
| 1–4 | Switch tab |
| ? | Show shortcuts |

## Notes

- Spotify does not let apps remove songs from its queue. Songs you add with **+** go to "Your queue", which lives in the app and is handed to Spotify just before the current song ends, so you can remove them. Songs coming from the playlist can be removed too, but they are skipped when their turn comes.
- Artist suggestions use your top artists. If the permission is missing, the Search tab shows a button to enable it.
- Your queue and history are stored in this browser only.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `INVALID_CLIENT: Invalid redirect URI` | The URL in the dashboard must match the page URL exactly, including the final `/`. |
| Error 403 or "session expired" | Add your email under **User Management** and reconnect. |
| Nothing happens when pressing play | Premium is required. Open the page once and press play to allow audio. |
| Old version after an update | Close the app and open it again, or clear the site data. |
