# Spotify Liked Songs Importer

Transfer all songs from any Spotify playlist to your Liked Songs library while preserving custom track order.

## Features

- Import tracks from any public or accessible Spotify playlist into Liked Songs
- Preserve original playlist order using unique timestamps per track
- Batch processing (50 tracks per batch) with rate limit handling
- Automatic retry on transient errors
- Real-time progress bar with success/error counters
- Manual Track ID input mode
- No external dependencies — runs entirely in the browser

## How it works

1. Authorize with Spotify via OAuth 2.0 (PKCE flow)
2. Paste a playlist link — all tracks are loaded automatically
3. Click "Add to Liked Songs" — tracks are imported in batches with safe delays

The app assigns each track a unique timestamp (1-day intervals) and adds them in reverse order, which guarantees the correct track order in your Liked Songs library.

## Usage

Open `spotify-migrator-v3-final.html` in any modern browser (Chrome, Firefox, Safari, Edge). No installation or build step required.

### Requirements

- A modern browser with Web Crypto API support
- A Spotify account

## Tech stack

- Vanilla JavaScript (ES2020+)
- Spotify Web API
- OAuth 2.0 with PKCE (Web Crypto API for SHA-256)
- CSS3 with responsive design

## Safety

- Batches of 50 tracks with 4-second delays between batches
- Automatic rate limit (429) detection and waiting
- Token expiration handling with re-authorization prompt
- Up to 2 automatic retries for transient errors
- Cancel button to stop import at any time (already added tracks are kept)

## Screenshots
<img width="750" height="600" alt="Снимок экрана 2026-02-06 в 12 55 49" src="https://github.com/user-attachments/assets/a0498fa9-21c8-49dc-a5c9-4ecc09557a9f" />
<img width="750" height="600" alt="Снимок экрана 2026-02-06 в 12 55 30" src="https://github.com/user-attachments/assets/22a7c556-7cd0-4309-94e4-16bcd8772b68" />



## License

[MIT](LICENSE)
