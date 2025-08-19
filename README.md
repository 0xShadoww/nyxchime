NyxChime is a Progressive Web App (PWA) for ad-free music streaming from YouTube Music, inspired by ViMusic. Built with a sleek, fixed dark theme, it offers a privacy-focused experience with features like search, playlists, offline caching, synced lyrics, persistent queue, and settings for silence skipping and audio normalization. The name "NyxChime" evokes the nocturnal melodies of Nyx, the Greek goddess of night, paired with the resonant chime of music.

# Features

**Ad-Free Streaming**: Stream music from YouTube Music without ads, using ytdl-core for reliable audio extraction.

**Search**: Find songs, albums, artists, and playlists with a responsive search interface.

**Playlists**: Create, edit, and delete playlists, with support for importing YouTube playlists.

**Offline Caching**: Cache audio tracks for offline playback using IndexedDB (frontend) and filesystem (backend).

**Lyrics**: Display synced lyrics for tracks (mocked; extensible with external APIs like Genius).

**Persistent Queue**: Manage a drag-and-drop queue for seamless playback control.

**Settings**: Toggle silence skipping, audio normalization, and set a sleep timer, saved locally for privacy.

**Dark Theme**: Fixed dark theme with a moody aesthetic (#121212 background, teal #26A69A, coral #FF6E40 accents).

**PWA**: Installable app with offline support via Workbox, mimicking ViMusic’s app-like experience.

# **Tech Stack**

## Frontend

**React (TypeScript)**: Component-based UI for responsive, declarative rendering.

**Tailwind CSS**: Utility-first styling for a consistent dark theme.

**Howler.js**: Audio playback with support for normalization and silence skipping.

**Chart.js**: Visualizes playback progress in the Player.

**React DnD**: Drag-and-drop for queue management.

**Vibrant.js**: Extracts colors from album art for UI accents.

**IndexedDB (idb)**: Client-side caching for offline tracks.

**Workbox**: Service worker for PWA offline support and caching.

**Vite**: Fast build tool for development and production.

## Backend

**Node.js/Express (TypeScript)**: RESTful API for streaming, search, and playlist management.

**MongoDB (Mongoose)**: Stores playlists and bookmarks.

**ytdl-core**: Fetches ad-free audio streams from YouTube Music.

**Filesystem**: Caches audio chunks (extensible to Redis for scalability).

**CORS**: Enables frontend access to API.

# Setup Instructions

!**Prerequisites**

**Node.js (v20+)**

**MongoDB (local or MongoDB Atlas)**

**Optional: Redis for enhanced caching**

**npm for package management**

# Usage

**Home**: Browse trending songs and recent plays.

**Search**: Find music by song, artist, album, or YouTube link.

**Player**: Play tracks with controls, progress bar, and lyrics toggle.

**Playlists**: Create and manage playlists; import from YouTube URLs.

**Settings**: Enable silence skipping, audio normalization, or set a sleep timer.

**Offline**: Cached tracks play without internet (browser storage limits apply).

# **Legal Disclaimer**

NyxChime is not affiliated with YouTube, YouTube Music, or Google. It uses unofficial APIs to stream music, which carries legal risks. Use responsibly and ensure compliance with YouTube’s terms of service. This project is for educational purposes only.

# Contributing

Contributions are welcome! Fork the repo, create a branch, and submit a pull request. Focus areas:
Real lyrics integration (e.g., Genius API).
Silence skipping with Web Audio API.
Redis caching for backend.
Enhanced queue management with global state (Zustand).

