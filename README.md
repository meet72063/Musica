# Musica

A full-stack music streaming application built with React and Node.js, featuring a Spotify-inspired user interface.

## Features

- **User Authentication**: Sign up, login, and profile management
- **Music Playback**: Stream songs with a built-in music player
- **Playlists**: Create and manage custom playlists
- **Favorites**: Save your favorite tracks
- **Artists**: Browse and explore artists and their tracks
- **Categories**: Discover music by category
- **Responsive Design**: Modern UI built with Tailwind CSS and Material UI

## Tech Stack

### Frontend
- React 18
- Vite
- Redux Toolkit (state management)
- React Router DOM
- Tailwind CSS
- Material UI
- Firebase
- Axios

### Backend
- Node.js
- Express.js
- MongoDB with Mongoose
- JWT Authentication
- Bcrypt for password hashing

## Prerequisites

- Node.js (v16 or higher)
- MongoDB instance (local or cloud)
- npm or yarn

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd musica
   ```

2. **Install dependencies**
   ```bash
   # Install root dependencies
   npm install

   # Install server dependencies
   npm run install-server

   # Install client dependencies
   npm run install-client
   ```

3. **Environment Setup**

   Create a `.env` file in the `BackEnd` directory with the following variables:
   ```env
   MONGO_URL=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret_key
   PORT=5000
   NODE_ENV=development
   ```

## Running the Application

### Development Mode

**Start the backend server:**
```bash
npm run start-server
```

**Start the frontend development server:**
```bash
npm run start-client
```

The frontend will be available at `http://localhost:5173` and the backend API at `http://localhost:5000`.

### Production Build

```bash
npm run build-client
```

## Project Structure

```
musica/
├── BackEnd/
│   ├── Controllers/      # Route controllers
│   ├── DB/               # Database connection
│   ├── Errors/           # Error handling
│   ├── middleware/       # Authentication middleware
│   ├── models/           # Mongoose models
│   ├── routes/           # API routes
│   └── server.js         # Express server entry point
├── Client/
│   ├── public/           # Static assets
│   └── src/
│       ├── Components/   # React components
│       ├── Pages/        # Page components
│       ├── App.jsx       # Main app component
│       ├── store.js      # Redux store
│       └── main.jsx      # Entry point
└── package.json          # Root package.json with scripts
```

## API Routes

### User Routes
- `POST /signup` - Register a new user
- `POST /login` - User login
- User playlist and favorites management

### Admin Routes
- `/admin/*` - Admin-specific operations

## License

ISC
