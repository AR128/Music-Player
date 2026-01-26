<!-- @format -->

# Music Player ![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB) ![Vite](https://img.shields.io/badge/vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white)

## 🎯 Overview

This project is a modern, responsive web-based music player application built with React and Vite. It allows users to browse a predefined library of songs, control playback (play, pause, next, previous), adjust volume, and create customized playlists. The application maintains state globally and persists user playlists using browser storage.

## ⚙️ Way of Working

The application utilizes a centralized state management approach to ensure playback consistency across the interface.

**1. Data Flow & State Management**

- **Context API (`MusicContext`)**: Acts as the single source of truth for the application state. It manages:
  - `currentTrack`: The currently playing song.
  - `isPlaying`: Validation state for the audio engine.
  - `playlists`: User-created collections.
  - `volume` & `progress`: Playback metrics.
- **Persistence**: The `useEffect` hooks in `MusicContext` automatically sync the `playlists` state with the browser's `localStorage` (`musicPlayerPlaylists` key), ensuring data survives page reloads.

**2. Audio Engine**

- The `MusicPlayer` component abstracts the native HTML5 `<audio>` element.
- It uses `refs` to directly control audio properties (play/pause) based on the context's state changes.
- Event listeners (`timeupdate`, `ended`) are attached to the audio element to feed real-time progress back to the global context.

## 📂 Folder Structure

```text
music-player/
├── public/              # Static assets (images, icons)
├── src/                 # Source code
│   ├── components/      # UI Components
│   │   ├── AllSongs.jsx    # Song list view
│   │   ├── MusicPlayer.jsx # Audio control logic
│   │   ├── Navbar.jsx      # Navigation bar
│   │   └── Playlists.jsx   # Playlist management view
│   ├── contexts/        # Global State
│   │   └── MusicContext.jsx # Logic core & data store
│   ├── App.jsx          # Root component & Routing
│   ├── main.jsx         # Entry point
│   └── index.css        # Global styles
├── .gitignore           # Git ignore rules
├── package.json         # Dependencies & scripts
└── vite.config.js       # Vite configuration
```

### File Responsibility Table

| File Name                        | Exhaustive Responsibility                                                                                                                      |
| :------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------- |
| `src/main.jsx`                   | Application entry point; mounts React to DOM.                                                                                                  |
| `src/App.jsx`                    | Defines application routes (`/`, `/playlists`) and layout structure.                                                                           |
| `src/contexts/MusicContext.jsx`  | Contains all business logic: song data, playback state (`isPlaying`, `currentTrack`), and playlist CRUD operations. Handles LocalStorage sync. |
| `src/components/MusicPlayer.jsx` | Renders the bottom player bar. Interacts with the hidden `<audio>` tag to enforce context state.                                               |
| `src/components/AllSongs.jsx`    | Displays the feed of available songs and allows triggering playback.                                                                           |
| `src/components/Playlists.jsx`   | Views for creating new playlists and adding songs to them.                                                                                     |

## 🔌 Integration & Dependencies

### Internal Integrations

- **Routing**: `App.jsx` uses `react-router` to switch user views without reloading the page.
- **Context**: All components (`AllSongs`, `MusicPlayer`, `Playlists`) are consumers of `MusicProvider`.

### External Dependencies

- **[React](https://react.dev/)**: UI Library.
- **[React Router](https://reactrouter.com/)**: Handling navigation.
- **[Vite](https://vitejs.dev/)**: Build tool and dev server.
- **[ESLint](https://eslint.org/)**: Code quality and linting.

## 🚀 Setup & Usage

### Prerequisites

- Node.js (v14+ recommended)

### Installation

1. Navigate to the project directory:
   ```bash
   cd projects/music-player
   ```
2. Install dependencies:
   ```bash
   npm install
   ```

### Running the App

Start the development server:

```bash
npm run dev
```

The application will typically be available at `http://localhost:5173`.

### Building for Production

To create a strictly typed production build:

```bash
npm run build
```

## 🧪 Testing

Currently, this project utilizes static analysis for testing.

**Run Linting:**
Checks code for potential errors and style updates.

```bash
npm run lint
```
