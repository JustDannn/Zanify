<p align="center">
  <img src="public/favicon.svg" width="80" alt="Zanify Logo">
</p>

<h1 align="center">🎵 Zanify</h1>

<p align="center">
  <strong>A modern music streaming platform built with the TALL Stack</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Laravel-12.x-FF2D20?style=flat-square&logo=laravel" alt="Laravel">
  <img src="https://img.shields.io/badge/Livewire-3.x-FB70A9?style=flat-square&logo=livewire" alt="Livewire">
  <img src="https://img.shields.io/badge/Alpine.js-3.x-8BC0D0?style=flat-square&logo=alpine.js" alt="Alpine.js">
  <img src="https://img.shields.io/badge/Tailwind_CSS-4.x-38B2AC?style=flat-square&logo=tailwind-css" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/PHP-8.2+-777BB4?style=flat-square&logo=php" alt="PHP">
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License">
</p>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Database Schema](#-database-schema)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Usage Guide](#-usage-guide)
- [API & Events](#-api--events)
- [Admin Dashboard](#-admin-dashboard)
- [Project Structure](#-project-structure)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎯 Overview

**Zanify** is a full-featured music streaming web application inspired by Spotify, built using the **TALL Stack** (Tailwind CSS, Alpine.js, Livewire, and Laravel). It provides a seamless, SPA-like experience for users to discover, play, and manage their music library.

The application features real-time music playback, playlist management, user libraries, song liking, recently played history, and a comprehensive admin dashboard for content management.

---

## ✨ Features

### For Users 👥
- **🎧 Music Playback** - Full-featured audio player with play/pause, next/previous, volume control, and progress seeking
- **🔀 Shuffle Mode** - Smart shuffle using fuzzy matching to find similar songs by artist
- **🔁 Repeat Modes** - Three modes: off, repeat all (circular queue), and repeat one
- **❤️ Liked Songs** - Save and organize your favorite tracks
- **📚 Playlists** - Create, edit, and manage custom playlists
- **🕐 Recently Played** - Track your listening history (last 7 days)
- **🔍 Search** - Search songs, albums, and artists with instant results
- **📱 Responsive Design** - Beautiful dark theme UI that works on all devices
- **🎨 Daily Mixes** - Personalized playlists based on your listening habits
- **🎵 Queue Management** - Add songs to queue, reorder, and manage playback

### For Admins 👨‍💼
- **📤 Song Upload** - Upload MP3/WAV files with automatic metadata extraction
- **🎤 Artist Management** - Create, edit, and delete artists with photos and bios
- **💿 Album Management** - Manage albums with cover art and song assignments
- **📊 Analytics View** - Track streams, listeners, and saves for each song
- **✏️ Content Editing** - Edit song details, covers, and artist associations

---

## 🛠 Tech Stack

### TALL Stack
| Technology | Version | Purpose |
|------------|---------|---------|
| **Tailwind CSS** | 4.x | Utility-first CSS framework for styling |
| **Alpine.js** | 3.x | Lightweight JavaScript framework for interactivity |
| **Livewire** | 3.x (Volt) | Full-stack framework for dynamic components |
| **Laravel** | 12.x | PHP framework for backend logic |

### Additional Technologies
| Technology | Purpose |
|------------|---------|
| **Vite** | Modern frontend build tool |
| **MySQL** | Primary database (supports Azure MySQL) |
| **Azure Blob Storage** | Cloud storage for audio files and images |
| **Pest PHP** | Testing framework |

### Key Dependencies
```json
{
  "php": "^8.2",
  "laravel/framework": "^12.0",
  "livewire/volt": "^1.7.0",
  "league/flysystem-azure-blob-storage": "*",
  "microsoft/azure-storage-blob": "*",
  "wapmorgan/mp3info": "*"
}
```

---

## 🏗 Architecture

### Application Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           CLIENT BROWSER                                 │
├─────────────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                   │
│  │  Alpine.js   │  │   Tailwind   │  │ Audio Player │                   │
│  │ (Reactivity) │  │    (CSS)     │  │ (JavaScript) │                   │
│  └──────────────┘  └──────────────┘  └──────────────┘                   │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                          HTTP / WebSocket
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                          LIVEWIRE LAYER                                  │
├─────────────────────────────────────────────────────────────────────────┤
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                    Livewire Components                            │   │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────────┐ │   │
│  │  │ Player  │ │  Queue  │ │ Library │ │ Search  │ │ HomeSections│ │   │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────────┘ │   │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────────┐ │   │
│  │  │ Navbar  │ │CardGroup│ │AlbumDtl │ │ArtistDtl│ │PlaylistDtl  │ │   │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────────┘ │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                    Traits & Shared Logic                          │   │
│  │  ┌─────────────────────────────────────────────────────────────┐ │   │
│  │  │                WithPlaylistActions Trait                     │ │   │
│  │  └─────────────────────────────────────────────────────────────┘ │   │
│  └──────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                          LARAVEL CORE                                    │
├─────────────────────────────────────────────────────────────────────────┤
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐       │
│  │      Models      │  │    Middleware    │  │   Eloquent ORM   │       │
│  │  ┌──────┐ ┌────┐ │  │  ┌────────────┐  │  │                  │       │
│  │  │ User │ │Song│ │  │  │AdminMiddle │  │  │   Relationships  │       │
│  │  └──────┘ └────┘ │  │  │   ware     │  │  │   & Caching      │       │
│  │  ┌──────┐ ┌────┐ │  │  └────────────┘  │  │                  │       │
│  │  │Album │ │Art.│ │  │                  │  │                  │       │
│  │  └──────┘ └────┘ │  │                  │  │                  │       │
│  │  ┌──────────┐    │  │                  │  │                  │       │
│  │  │ Playlist │    │  │                  │  │                  │       │
│  │  └──────────┘    │  │                  │  │                  │       │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘       │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                          DATA LAYER                                      │
├─────────────────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────┐        ┌─────────────────────────┐         │
│  │       MySQL / Azure     │        │   Azure Blob Storage    │         │
│  │       MySQL Database    │        │   (Audio & Images)      │         │
│  └─────────────────────────┘        └─────────────────────────┘         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Event-Driven Communication

The application uses Livewire's event system for component communication:

```
┌─────────────────────────────────────────────────────────────────┐
│                    EVENT FLOW DIAGRAM                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   User Action (Click Play)                                       │
│           │                                                      │
│           ▼                                                      │
│   ┌──────────────┐    play-song-data     ┌──────────────┐       │
│   │ AlbumDetail  │ ─────────────────────►│    Player    │       │
│   │ ArtistDetail │                        └──────────────┘       │
│   │ SearchResult │    set-play-source            │               │
│   │ LikedSongs   │ ─────────────────────►┌──────────────┐       │
│   └──────────────┘                        │    Queue     │       │
│                                           └──────────────┘       │
│                                                  │               │
│                                                  ▼               │
│   ┌──────────────┐    songLikeToggled    ┌──────────────┐       │
│   │   Library    │ ◄─────────────────────│    Player    │       │
│   │ LikedSongs   │                        │  (toggleLike)│       │
│   └──────────────┘                        └──────────────┘       │
│                                                                  │
│   ┌──────────────┐    request-next-song  ┌──────────────┐       │
│   │    Player    │ ─────────────────────►│    Queue     │       │
│   │ (song ended) │                        │(Doubly LL)   │       │
│   └──────────────┘◄─────────────────────│              │       │
│                      play-song            └──────────────┘       │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📊 Database Schema

### Entity Relationship Diagram

```
┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐
│     users       │       │    playlists    │       │  playlist_song  │
├─────────────────┤       ├─────────────────┤       ├─────────────────┤
│ id (PK)         │◄──────│ user_id (FK)    │       │ playlist_id(FK) │
│ name            │       │ id (PK)         │◄──────│ song_id (FK)    │
│ email (unique)  │       │ name            │       │ order           │
│ password        │       │ description     │       │ timestamps      │
│ timestamps      │       │ cover_image     │       └────────┬────────┘
└────────┬────────┘       │ timestamps      │                │
         │                └─────────────────┘                │
         │                                                   │
         │    ┌─────────────────┐                           │
         │    │   liked_songs   │                           │
         │    ├─────────────────┤                           │
         └───►│ user_id (FK)    │                           │
              │ song_id (FK)    │◄──────────────────────────┤
              │ timestamps      │                           │
              │ unique(user,song)│                          │
              └─────────────────┘                           │
                                                            │
         ┌─────────────────┐                                │
         │ recently_played │                                │
         ├─────────────────┤                                │
         │ user_id (FK)    │                                │
         │ song_id (FK)    │◄───────────────────────────────┤
         │ played_at       │                                │
         └─────────────────┘                                │
                                                            │
┌─────────────────┐       ┌─────────────────┐              │
│    artists      │       │     albums      │              │
├─────────────────┤       ├─────────────────┤              │
│ id (PK)         │◄──────│ artist_id (FK)  │              │
│ name            │       │ id (PK)         │              │
│ photo           │       │ title           │              │
│ bio             │       │ cover           │              │
│ monthly_listeners│       │ year            │              │
│ timestamps      │       │ release_date    │              │
└────────┬────────┘       │ timestamps      │              │
         │                └────────┬────────┘              │
         │                         │                       │
         │    ┌─────────────────┐  │                       │
         │    │   song_artist   │  │    ┌─────────────────┐
         │    ├─────────────────┤  │    │      songs      │
         └───►│ artist_id (FK)  │  │    ├─────────────────┤
              │ song_id (FK)    │◄─┼───►│ id (PK)         │
              └─────────────────┘  │    │ title           │
                                   │    │ artist_name     │
                                   └───►│ album_id (FK)   │
                                        │ cover           │
                                        │ audio_path      │
                                        │ duration        │
                                        │ play_count      │
                                        │ listeners       │
                                        │ save_count      │
                                        │ release_date    │
                                        │ timestamps      │
                                        └─────────────────┘
```

### Model Relationships

| Model | Relationships |
|-------|---------------|
| **User** | `hasMany` Playlists, `belongsToMany` Songs (likedSongs, recentlyPlayed) |
| **Song** | `belongsTo` Album, `belongsToMany` Artists, `belongsToMany` Playlists |
| **Album** | `belongsTo` Artist, `hasMany` Songs |
| **Artist** | `hasMany` Albums, `belongsToMany` Songs |
| **Playlist** | `belongsTo` User, `belongsToMany` Songs (with pivot: order) |

---

## 🚀 Installation

### Prerequisites

- PHP 8.2 or higher
- Composer
- Node.js 18+ and npm
- MySQL 8.0+ or Azure MySQL
- Azure Storage Account (optional, for cloud storage)

### Step-by-Step Installation

#### 1. Clone the Repository
```bash
git clone https://github.com/JustDannn/Zanify.git
cd Zanify
```

#### 2. Install Dependencies
```bash
# Install PHP dependencies
composer install

# Install Node.js dependencies
npm install
```

#### 3. Environment Configuration
```bash
# Copy environment file
cp .env.example .env

# Generate application key
php artisan key:generate
```

#### 4. Configure Database
Edit `.env` file with your database credentials:

```env
# Local MySQL
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=zanify
DB_USERNAME=root
DB_PASSWORD=your_password

# OR Azure MySQL
DB_CONNECTION=mysql
DB_HOST=your-server.mysql.database.azure.com
DB_PORT=3306
DB_DATABASE=zanify
DB_USERNAME=your-username
DB_PASSWORD=your-password
DB_SSLMODE=require
```

#### 5. Run Migrations
```bash
php artisan migrate
```

#### 6. Configure Azure Storage (Optional)
```env
AZURE_CONNECTION_STRING="your-azure-connection-string"
AZURE_STORAGE_CONTAINER=music
AZURE_STORAGE_ENDPOINT=https://your-account.blob.core.windows.net/
```

#### 7. Build Frontend Assets
```bash
npm run build
```

#### 8. Start the Development Server
```bash
# Option 1: Using composer dev script (recommended)
composer dev

# Option 2: Manual start
php artisan serve
```

### Quick Setup (One Command)
```bash
composer setup
```

This will run:
- `composer install`
- Create `.env` from `.env.example`
- Generate app key
- Run migrations
- `npm install`
- `npm run build`

---

## ⚙️ Configuration

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `APP_NAME` | Application name | Zanify |
| `APP_ENV` | Environment (local/production) | local |
| `APP_DEBUG` | Enable debug mode | true |
| `DB_CONNECTION` | Database driver | mysql |
| `ADMIN_EMAIL` | Admin login email | admin@zanify.com |
| `ADMIN_PASSWORD` | Admin login password | supersecret123 |
| `FILESYSTEM_DISK` | Default storage disk | public |
| `AZURE_CONNECTION_STRING` | Azure storage connection | - |
| `AZURE_STORAGE_CONTAINER` | Azure container name | music |

### Admin Access

The admin uses session-based authentication (no database record):

```env
ADMIN_EMAIL=admin@zanify.com
ADMIN_PASSWORD=supersecret123
```

Login at `/login` with these credentials to access the admin dashboard at `/admin/dashboard`.

---

## 📖 Usage Guide

### For Users

#### Home Page
- View personalized greeting based on time of day
- Access quick cards for Liked Songs, Recently Played, and Popular Albums
- Explore Daily Mixes personalized to your taste
- Browse Featured Artists and New Releases

#### Playing Music
1. Click on any song, album, or artist
2. Use the player controls at the bottom:
   - ▶️ Play/Pause
   - ⏮️ Previous (restart if > 3 seconds played, else go back)
   - ⏭️ Next
   - 🔀 Shuffle (finds similar songs)
   - 🔁 Repeat (off → all → one)
3. Adjust volume with the slider
4. Click the queue icon to manage upcoming songs

#### Managing Library
- **Liked Songs**: Click the heart ❤️ on any song to save it
- **Create Playlist**: Click "+ Create Playlist" in the sidebar
- **Add to Playlist**: Right-click or use the menu on any song
- **View History**: Go to Recently Played to see your last 7 days

#### Search
1. Type in the search bar in the navbar
2. View results organized by Songs, Albums, and Artists
3. See a "Top Result" highlighted based on best match

### For Admins

#### Accessing Dashboard
1. Login with admin credentials
2. Navigate to `/admin/dashboard`

#### Managing Songs
- View all songs with stats (streams, listeners, saves)
- Edit song details (title, artists, album, cover)
- Delete songs with file cleanup
- Upload new songs with batch support

#### Managing Albums
- Create albums with cover art
- Assign songs to albums
- Edit album details and artist associations
- Delete albums (songs are preserved)

#### Managing Artists
- Create artists with photo and bio
- Edit artist information
- View song and album counts
- Delete artists

---

## 🔌 API & Events

### Livewire Events

#### Player Events
| Event | Payload | Description |
|-------|---------|-------------|
| `play-song` | `{ songId: int }` | Play a song by ID (fetches from DB) |
| `play-song-data` | `{ songData: {...} }` | Play with preloaded data (faster) |
| `song-loaded` | `{ id, title, artist, cover, audioUrl, duration }` | Song ready for playback |

#### Queue Events
| Event | Payload | Description |
|-------|---------|-------------|
| `add-to-queue` | `{ songId: int }` | Add song to manual queue |
| `set-play-source` | `{ sourceName, songIds[], startFromSongId }` | Set autoplay source |
| `request-next-song` | - | Request next song from queue |
| `request-previous-song` | - | Go to previous song |
| `toggle-queue` | - | Show/hide queue panel |
| `toggle-repeat` | - | Cycle repeat mode |
| `toggle-shuffle` | - | Toggle shuffle on/off |

#### Library Events
| Event | Payload | Description |
|-------|---------|-------------|
| `songLikeToggled` | `{ songId, liked }` | Song like status changed |
| `playlistUpdated` | - | Playlist was modified |
| `recently-played-updated` | - | Play history updated |

### Queue Algorithm (Doubly Linked List)

The Queue component implements a **Doubly Linked List** concept for navigation:

```
History ◄──► Current Song ◄──► Queue/Source Songs
  (prev)                          (next)
```

**Shuffle Algorithm**: Uses fuzzy matching with Levenshtein distance:
1. Priority 1: Songs by same artist (score: 100+)
2. Priority 2: Songs from same album (score: 80+)
3. Priority 3: Similar titles using Levenshtein distance (score: 0-50)

---

## 👨‍💼 Admin Dashboard

### Dashboard Layout

```
┌─────────────────────────────────────────────────────────────────┐
│  ┌─────────┐                                                    │
│  │ SIDEBAR │                        MAIN CONTENT                │
│  ├─────────┤  ┌───────────────────────────────────────────────┐ │
│  │         │  │                   My Library                   │ │
│  │ My      │  │  [Search...]                    [+ Add Songs]  │ │
│  │ Library │  ├───────────────────────────────────────────────┤ │
│  │         │  │  [Songs] [Albums] [Artists]  ← Tabs            │ │
│  │ Samples │  ├───────────────────────────────────────────────┤ │
│  │         │  │                                                │ │
│  │ Stats   │  │  ┌───┬──────────┬────────┬─────────┬────────┐ │ │
│  │         │  │  │   │  Name    │Streams │Listeners│ Actions│ │ │
│  │         │  │  ├───┼──────────┼────────┼─────────┼────────┤ │ │
│  │         │  │  │ 🎵│ Song 1   │ 1,234  │   567   │ ✏️ 🗑️ │ │ │
│  │         │  │  │ 🎵│ Song 2   │   890  │   234   │ ✏️ 🗑️ │ │ │
│  │         │  │  └───┴──────────┴────────┴─────────┴────────┘ │ │
│  │         │  │                                                │ │
│  └─────────┘  └───────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### Features by Tab

#### Songs Tab
- Table view with cover, title, artist
- Statistics: streams, listeners, saves, duration
- Release date with relative formatting
- Actions: Edit, Delete
- Pagination

#### Albums Tab
- Grid/List of albums with cover art
- Song count per album
- Create new albums
- Assign/unassign songs
- Edit album details

#### Artists Tab
- Artist cards with photos
- Song and album counts
- Bio editing
- Photo upload

---

## 📁 Project Structure

```
zanify/
├── app/
│   ├── Http/
│   │   ├── Controllers/         # Laravel controllers
│   │   └── Middleware/
│   │       └── AdminMiddleware.php  # Admin auth check
│   ├── Livewire/
│   │   ├── Admin/               # Admin components
│   │   │   ├── AdminDashboard.php
│   │   │   ├── AlbumManager.php
│   │   │   ├── ArtistManager.php
│   │   │   └── Post.php         # Song upload
│   │   ├── Auth/                # Authentication
│   │   │   ├── Login.php
│   │   │   └── Register.php
│   │   ├── Cards/               # Card components
│   │   │   ├── Card.php
│   │   │   └── MiniCard.php
│   │   ├── Components/          # Main components
│   │   │   ├── AlbumDetail.php
│   │   │   ├── ArtistDetail.php
│   │   │   ├── HomeSections.php
│   │   │   ├── Library.php
│   │   │   ├── LikedSongs.php
│   │   │   ├── MixSection.php
│   │   │   ├── Navbar.php
│   │   │   ├── Player.php       # Audio player
│   │   │   ├── PlaylistDetail.php
│   │   │   ├── Queue.php        # Doubly linked list queue
│   │   │   ├── RecentlyPlayed.php
│   │   │   └── SearchResults.php
│   │   ├── Traits/
│   │   │   └── WithPlaylistActions.php  # Shared playlist logic
│   │   └── CardGroup.php        # Homepage cards
│   ├── Models/
│   │   ├── Album.php
│   │   ├── Artist.php
│   │   ├── Playlist.php
│   │   ├── Song.php
│   │   └── User.php
│   └── Providers/
├── config/
│   ├── app.php
│   ├── database.php
│   ├── filesystems.php          # Azure/local storage config
│   └── livewire.php             # Livewire settings
├── database/
│   ├── factories/
│   ├── migrations/              # Database schema
│   └── seeders/
├── public/
│   ├── css/                     # Compiled CSS
│   ├── js/                      # Compiled JS
│   └── favicon.svg
├── resources/
│   ├── css/
│   │   └── app.css              # Tailwind imports
│   ├── js/
│   │   └── app.js               # Entry point
│   └── views/
│       ├── components/
│       │   └── layouts/
│       │       ├── app.blade.php   # Main layout
│       │       └── auth.blade.php  # Auth layout
│       ├── livewire/            # Livewire views
│       │   ├── admin/
│       │   ├── auth/
│       │   ├── cards/
│       │   ├── components/
│       │   └── partials/
│       └── index.blade.php      # Homepage
├── routes/
│   ├── console.php
│   └── web.php                  # Web routes
├── storage/
├── tests/
│   ├── Feature/
│   └── Unit/
├── .env.example
├── composer.json
├── package.json
├── tailwind.config.js
├── vite.config.js
└── README.md
```

---

## 🧪 Testing

```bash
# Run all tests
composer test

# Or using artisan
php artisan test

# Run specific test file
php artisan test --filter=ExampleTest
```

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines
- Follow PSR-12 coding standards
- Use Laravel Pint for code formatting: `./vendor/bin/pint`
- Write tests for new features
- Update documentation as needed

---

## 📄 License

This project is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).

---

## 🙏 Acknowledgments

- [Laravel](https://laravel.com) - The PHP framework
- [Livewire](https://livewire.laravel.com) - Full-stack framework
- [Tailwind CSS](https://tailwindcss.com) - CSS framework
- [Alpine.js](https://alpinejs.dev) - JavaScript framework

---

<p align="center">
  Made with ❤️ by <a href="https://github.com/JustDannn">JustDann</a>
</p>
