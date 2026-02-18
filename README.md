# Musica

A full-stack music streaming application built with React and Node.js/Express.

## Features

- **User Authentication**: Sign up, login, and profile management with JWT-based authentication
- **Music Library**: Browse all songs and artists
- **Playlist Management**: Create, edit, and delete custom playlists
- **Favorites**: Save your favorite tracks for quick access
- **Categories**: Browse music by different categories
- **Responsive UI**: Modern interface built with Material UI and Tailwind CSS

## Tech Stack

### Frontend (Client)
- **React 18** with Vite
- **Redux Toolkit** for state management
- **React Router** for navigation
- **Material UI** and **Tailwind CSS** for styling
- **Firebase** integration
- **Axios** for API requests

### Backend
- **Node.js** with **Express**
- **MongoDB** with **Mongoose** ODM
- **JWT** for authentication
- **bcrypt** for password hashing
- **Joi** for validation

## Project Structure

```
├── BackEnd/
│   ├── Controllers/     # Route controllers
│   ├── DB/              # Database connection
│   ├── Errors/          # Error handling
│   ├── middleware/      # Express middleware
│   ├── models/          # Mongoose models (User, Song, Artist, Playlist)
│   ├── routes/          # API routes
│   └── server.js        # Entry point
├── Client/
│   ├── public/          # Static assets
│   └── src/
│       ├── api/         # API configuration
│       ├── Components/  # Reusable components
│       ├── Features/    # Redux slices
│       ├── hooks/       # Custom React hooks
│       ├── Modals/      # Modal components
│       ├── Pages/       # Page components
│       └── store.js     # Redux store configuration
└── package.json         # Root package.json with scripts
```

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- MongoDB database

### Environment Variables

Create a `.env` file in the `BackEnd` directory with the following variables:

```env
PORT=5000
MONGO_URL=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
NODE_ENV=development
```

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd musica
   ```

2. **Install dependencies**

   Install all dependencies using the root package.json scripts:
   ```bash
   # Install server dependencies
   npm run install-server

   # Install client dependencies
   npm run install-client
   ```

   Or install manually:
   ```bash
   cd BackEnd && npm install
   cd ../Client && npm install
   ```

### Running the Application

**Development Mode:**

```bash
# Start the backend server
npm run start-server

# In a separate terminal, start the client
npm run start-client
```

The backend will run on `http://localhost:5000` and the client on `http://localhost:5173`.

**Production Build:**

```bash
# Build the client
npm run build-client
```

## API Endpoints

### User Routes
- `POST /register` - Register a new user
- `POST /login` - User login
- `GET /profile` - Get user profile
- `PUT /profile` - Update user profile

### Admin Routes
- `POST /admin/songs` - Add a new song
- `POST /admin/artists` - Add a new artist
- `GET /admin/songs` - Get all songs
- `DELETE /admin/songs/:id` - Delete a song

## License

ISC
