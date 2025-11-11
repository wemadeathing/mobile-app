# Mobile App

A React Native mobile app built with Expo and Expo Router.

## Features

- **Expo SDK 54** with React Native 0.81.5
- **Expo Router** for file-based navigation
- **Bottom Tab Navigation** with two screens:
  - Home Screen
  - Explore Screen
- TypeScript support

## Project Structure

```
mobile-app/
├── app/
│   ├── (tabs)/
│   │   ├── _layout.tsx    # Tab navigation configuration
│   │   ├── index.tsx      # Home screen
│   │   └── explore.tsx    # Explore screen
│   └── _layout.tsx        # Root layout
├── assets/                # Images and static assets
├── app.json              # Expo configuration
├── package.json          # Dependencies
└── tsconfig.json         # TypeScript configuration
```

## Getting Started

### Prerequisites

- Node.js (v18 or later)
- npm or yarn
- Expo Go app on your mobile device (optional)

### Installation

Install dependencies:

```bash
npm install
```

### Running the App

Start the development server:

```bash
npm start
```

Run on specific platforms:

```bash
# Android
npm run android

# iOS (macOS only)
npm run ios

# Web
npm run web
```

## Navigation

This app uses Expo Router with a tab-based navigation pattern:

- **Home Tab**: Landing page with welcome message
- **Explore Tab**: Secondary screen for discovery features

## Technologies Used

- **React Native**: Cross-platform mobile framework
- **Expo**: Development platform and tooling
- **Expo Router**: File-based routing system
- **TypeScript**: Type-safe JavaScript
- **@expo/vector-icons**: Icon library (Ionicons)

## Development

The app uses the new React Native architecture enabled by default in Expo SDK 54.

## License

Private
