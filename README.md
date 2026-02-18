# Musica

A full-stack music streaming application built with React and Node.js, featuring user authentication, playlist management, and a rich music library.

## Features

- **User Authentication**: Secure sign-up and login with JWT-based authentication
- **Music Library**: Browse and play songs from a curated collection
- **Playlist Management**: Create, edit, and delete custom playlists
- **Favorites**: Like and save your favorite songs
- **Artist Discovery**: Explore music by artist
- **Category Playlists**: Browse music organized by categories
- **Music Player**: Built-in audio player with playback controls
- **User Profile**: Manage your account settings
- **Admin Panel**: Administrative controls for managing users, songs, and artists

## Tech Stack

### Frontend
- **React 18** - UI library
- **Vite** - Build tool and dev server
- **Redux Toolkit** - State management
- **React Router v6** - Client-side routing
- **Tailwind CSS** - Utility-first CSS framework
- **Material UI** - Component library
- **Material Tailwind** - Tailwind-based components
- **Axios** - HTTP client
- **Firebase** - Additional services integration

### Backend
- **Node.js** - Runtime environment
- **Express** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM for MongoDB
- **JWT** - Authentication tokens
- **bcrypt** - Password hashing
- **Joi** - Request validation

## Project Structure

```
musica/
├── Client/                 # Frontend application
│   ├── public/             # Static assets
│   ├── src/
│   │   ├── api/            # API configuration
│   │   ├── assets/         # Images and media
│   │   ├── Components/     # Reusable components
│   │   │   ├── Allartists/
│   │   │   ├── AllSongs/
│   │   │   ├── Home/
│   │   │   ├── Layout/
│   │   │   ├── MusicPlayer/
│   │   │   ├── Playlist/
│   │   │   ├── Profile/
│   │   │   ├── SignIn/
│   │   │   └── SignUp/
│   │   ├── Features/       # Redux slices
│   │   ├── hooks/          # Custom hooks
│   │   ├── Modals/         # Modal components
│   │   ├── Pages/          # Page components
│   │   └── store.js        # Redux store
│   ├── tailwind.config.js
│   └── vite.config.js
│
├── BackEnd/                # Backend application
│   ├── Controllers/        # Route controllers
│   ├── DB/                 # Database connection
│   ├── Errors/             # Error handlers
│   ├── middleware/         # Auth middleware
│   ├── models/             # Mongoose models
│   │   ├── Artist.js
│   │   ├── playlist.js
│   │   ├── song.js
│   │   └── user.js
│   ├── routes/             # API routes
│   └── server.js           # Entry point
│
└── package.json            # Root package file
```

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- MongoDB instance (local or cloud)

### Environment Variables

Create a `.env` file in the `BackEnd` directory:

```env
MONGO_URL=your_mongodb_connection_string
PORT=5000
JWT_SECRET=your_jwt_secret_key
NODE_ENV=development
```

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd musica
   ```

2. Install server dependencies:
   ```bash
   npm run install-server
   ```

3. Install client dependencies:
   ```bash
   npm run install-client
   ```

### Running the Application

**Development Mode:**

Start the backend server:
```bash
npm run start-server
```

In a separate terminal, start the frontend:
```bash
npm run start-client
```

The frontend will be available at `http://localhost:5173` and the backend API at `http://localhost:5000`.

**Production Build:**

Build the client:
```bash
npm run build-client
```

## API Endpoints

### User Routes

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/signUp` | Register a new user |
| POST | `/login` | User login |
| GET | `/getUser` | Get current user profile |
| PATCH | `/update` | Update user profile |
| DELETE | `/delete` | Delete user account |
| GET | `/getAllSongs` | Get all songs |
| GET | `/getAllArtists` | Get all artists |
| PATCH | `/likedSong/:songId` | Toggle song like status |
| PATCH | `/favouriteSongs` | Update favorite songs |
| POST | `/newplaylist` | Create a new playlist |
| GET | `/getallplaylists` | Get all user playlists |
| GET | `/getplaylist/:playlistId` | Get specific playlist |
| PATCH | `/editplaylist/:playlistId` | Edit a playlist |
| DELETE | `/deleteplaylist/:playlistId` | Delete a playlist |
| PATCH | `/addSongToPlaylist/:playlistId` | Add song to playlist |
| PATCH | `/delteSongFromPlaylist/:playlistId` | Remove song from playlist |
| GET | `/getCatogories` | Get category playlists |
| GET | `/getDownloadUrl/:audioUrl` | Get song download URL |

### Admin Routes

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/admin/getAllusers` | Get all users |
| GET | `/admin/:id` | Get user by ID |
| PATCH | `/admin/:id` | Edit user by ID |
| DELETE | `/admin/:id` | Delete user by ID |
| POST | `/admin/songs/addSong` | Add a new song |
| DELETE | `/admin/songs/delete/:songId` | Remove a song |
| GET | `/admin/playlist/getAllPlaylists` | Get all playlists |
| POST | `/admin/artist` | Add a new artist |
| PATCH | `/admin/artist/:id` | Update artist |
| DELETE | `/admin/artist/:id` | Remove artist |
| POST | `/admin/catogoryPlaylist` | Create category playlist |

## License

ISC
