# Privacy Policy — Xperience Music Player (Windows)

**Last updated:** November 2026

Xperience Music Player is a free, open-source desktop application licensed under the GNU General Public License v3.0. We respect your privacy and do **not** operate any analytics, telemetry, advertising, or user-tracking servers.

## 1. Data Stored Locally on Your Device

All application data stays on your device inside your local Windows user profile (`%LOCALAPPDATA%\XperienceMusicPlayer` or the MSIX package local folder):

- **Library & Playback State**: Scanned local music metadata, user playlists, favorites, playback history, recently played items, and data usage statistics.
- **Preferences**: Theme, language, audio DSP, visualizer, and update preferences.
- **Media Cache**: Cached album artwork and downloaded audio files stored locally for playback performance and offline use.

None of this local data is uploaded to or collected by the developer.

## 2. Optional YouTube Music Sign-In

Signing in to YouTube Music is completely optional:

- Sign-in uses an isolated **InPrivate WebView2** session directly against Google / YouTube Music (`music.youtube.com`).
- Your session credentials/cookies are stored **only locally** and encrypted using the Windows **Data Protection API (DPAPI)** (`CurrentUser` scope).
- Signing out from Settings immediately deletes the encrypted session from your device.

## 3. Third-Party Network Requests

When using online features, the application connects directly from your device to third-party services solely to fulfill your requests:

- **YouTube / YouTube Music** (`music.youtube.com`, `youtube.com`, `googlevideo.com`): Search, catalog metadata, audio/video streams, and optional signed-in library/playlist sync.
- **Lyrics Providers** (e.g., `lrclib.net`, `lyricsplus.binimum.org`, `api-lyrics.simpmusic.org`, `lyrics.paxsenix.org`, `lyrics-api.boidu.dev`, `krcs.kugou.com`): Track title, artist, album, and duration queries to fetch synchronized lyrics.
- **Artwork & Canvas Metadata** (e.g., `itunes.apple.com`, `music.apple.com`, `canvas.echomusic.fun`, `vivimusicanvas.mkmdevilmi.workers.dev`): Artist/track metadata queries to retrieve canvas artwork and wordmarks.
- **Track Download Resolvers**: Metadata/stream resolution when you explicitly initiate an offline download.
- **GitHub Releases API** (`api.github.com`, `github.com`): Optional update checks to verify whether a newer release and SHA-256 checksum are available.

Please refer to the privacy policies of those respective third-party services regarding how they handle incoming API requests (such as your IP address and standard HTTP request headers).

## 4. Data Removal

You can remove all locally stored application data at any time by:

1. Signing out of YouTube Music in **Settings** (to clear encrypted session tokens).
2. Uninstalling the application or deleting `%LOCALAPPDATA%\XperienceMusicPlayer`.

## 5. Contact

If you have questions about privacy or security in this project, please open an issue at:
https://github.com/AithonML/Xperience-Player-Windows-/issues
