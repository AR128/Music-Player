<!-- @format -->

# 🎵 EchoBR Music Player

A sleek, modern music player application built with React and Vite. This project features a full-featured playback system, playlist management, and persistent storage.

## ✨ Features

- **Audio Playback**: Full control over music playback including play, pause, next, and previous tracks.
- **Progress Tracking**: Real-time progress bar with seeking capabilities and time display.
- **Volume Control**: Adjustable volume slider for the perfect listening experience.
- **Playlist Management**:
  - Create custom playlists.
  - Add songs to specific playlists.
  - Delete playlists.
  - Persistence via Browser Local Storage.
- **Navigation**: seamless routing between "All Songs" and "Playlists" views using React Router.
- **Responsive Design**: Modern and responsive UI layout.

## 🛠️ Tech Stack

- **Framework**: [React 19](https://react.dev/)
- **Bundler**: [Vite](https://vitejs.dev/)
- **Routing**: [React Router 7](https://reactrouter.com/)
- **State Management**: React Context API
- **Styling**: Modern Vanilla CSS
- **Storage**: Browser LocalStorage

## 📂 Project Structure

```text
src/
├── components/
│   ├── AllSongs.jsx      # List of all available tracks
│   ├── MusicPlayer.jsx   # Core playback controls and audio logic
│   ├── Navbar.jsx        # Top navigation component
│   └── Playlists.jsx     # Playlist management interface
├── contexts/
│   └── MusicContext.jsx  # Global state for music, playback, and playlists
├── App.jsx               # Root component with routing setup
├── index.css             # Main stylesheet
└── main.jsx              # Application entry point
```

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (latest LTS recommended)
- npm or yarn

### Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```

### Development

Start the development server:

```bash
npm run dev
```

### Build

Build for production:

```bash
npm run build
```

## 🎵 Included Tracks

The player comes pre-loaded with tracks by **EchoBR**:

- Keep You Away
- Breaching
- Forgotten Memories
- Nothing You Really Want
- Glacier Blue
- In Love
- Lemon Balm
- Momentary Bliss

---

_Enjoy the music!_
