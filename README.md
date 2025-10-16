# Movie Flex 🎬

A modern React Native movie discovery app that allows users to search, browse, and explore movies with real-time trending analytics.

## Features

- **Movie Discovery**: Browse popular movies and discover new releases
- **Real-time Search**: Search for movies with instant results using TMDB API
- **Trending Analytics**: View trending movies based on user search patterns
- **Detailed Movie Info**: Comprehensive movie details including ratings, genres, cast, and production information
- **Cross-platform**: Runs seamlessly on both iOS and Android
- **Modern UI/UX**: Beautiful interface with smooth animations and responsive design

## Screenshots

*Add screenshots of your app here*

## Tech Stack

- **React Native** - Cross-platform mobile development
- **Expo** - Development platform and tools
- **TypeScript** - Type-safe JavaScript
- **NativeWind** - Tailwind CSS for React Native
- **Expo Router** - File-based navigation
- **Appwrite** - Backend-as-a-Service for data management
- **TMDB API** - The Movie Database API for movie data

## Prerequisites

Before running this project, make sure you have:

- Node.js (v16 or higher)
- npm or yarn
- Expo CLI (`npm install -g @expo/cli`)
- iOS Simulator (for iOS development) or Android Studio (for Android development)

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/movie-app.git
   cd movie-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   Create a `.env` file in the root directory and add your API keys:
   ```env
   EXPO_PUBLIC_TMDB_API_KEY=your_tmdb_api_key
   EXPO_PUBLIC_APPWRITE_ENDPOINT=your_appwrite_endpoint
   EXPO_PUBLIC_APPWRITE_PROJECT_ID=your_appwrite_project_id
   EXPO_PUBLIC_APPWRITE_DATABASE_ID=your_appwrite_database_id
   EXPO_PUBLIC_APPWRITE_COLLECTION_ID=your_appwrite_collection_id
   ```

4. **Start the development server**
   ```bash
   npx expo start
   ```

5. **Run on device/simulator**
   - Press `i` for iOS simulator
   - Press `a` for Android emulator
   - Scan QR code with Expo Go app on your physical device

## Project Structure

```
movie-app/
├── app/                    # App screens and navigation
│   ├── (tabs)/            # Tab-based navigation screens
│   │   ├── index.tsx      # Home screen
│   │   ├── search.tsx     # Search screen
│   │   ├── saved.tsx      # Saved movies screen
│   │   └── profile.tsx    # Profile screen
│   ├── movies/            # Movie detail screens
│   │   └── [id].tsx       # Dynamic movie detail page
│   └── _layout.tsx        # Root layout
├── components/            # Reusable UI components
│   ├── MovieCard.tsx      # Movie card component
│   ├── SearchBar.tsx      # Search input component
│   └── TrendingCard.tsx   # Trending movie card
├── services/              # API and data services
│   ├── api.ts            # TMDB API integration
│   ├── appwrite.ts       # Appwrite backend services
│   └── useFetch.ts       # Custom data fetching hook
├── constants/             # App constants
│   ├── icons.ts          # Icon definitions
│   └── images.ts         # Image asset definitions
├── interfaces/            # TypeScript type definitions
│   └── interfaces.d.ts   # Movie and app interfaces
└── assets/               # Static assets
    ├── icons/            # App icons
    └── images/           # App images
```

## Key Features Explained

### Movie Search
- Real-time search with debouncing for optimal performance
- Integration with TMDB API for comprehensive movie database
- Search analytics tracking for trending movies

### Trending Movies
- Dynamic trending list based on user search patterns
- Stored in Appwrite database for persistence
- Updated in real-time as users search

### Movie Details
- Comprehensive movie information including:
  - Overview and plot summary
  - Ratings and vote counts
  - Genre classifications
  - Production companies and budget information
  - Release dates and runtime

### Navigation
- Tab-based navigation for easy app exploration
- File-based routing with Expo Router
- Smooth transitions between screens

## API Integration

### TMDB API
- Used for fetching movie data, search results, and movie details
- Handles image URLs and movie metadata
- Rate-limited and optimized for mobile usage

### Appwrite
- Backend service for storing search analytics
- Tracks trending movies based on user behavior
- Provides real-time data synchronization

## Custom Hooks

### useFetch
A custom hook for data fetching that provides:
- Loading states
- Error handling
- Automatic refetching
- Caching capabilities

## Styling

The app uses NativeWind (Tailwind CSS for React Native) for:
- Consistent design system
- Responsive layouts
- Dark theme support
- Utility-first CSS approach

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [The Movie Database (TMDB)](https://www.themoviedb.org/) for providing the movie API
- [Appwrite](https://appwrite.io/) for backend services
- [Expo](https://expo.dev/) for the development platform
- [React Native](https://reactnative.dev/) community for excellent documentation

## Contact

Your Name - [@yourusername](https://github.com/yourusername)

Project Link: [https://github.com/yourusername/movie-app](https://github.com/yourusername/movie-app)