# BlindBuddy Mobile

> AI-powered navigation assistant for visually impaired users — React Native (Expo) mobile client.

## Features

- **Real-time Camera Detection** — Live obstacle and hazard detection via device camera
- **Voice-first Navigation** — Hands-free, audio-guided navigation experience
- **Two-tier Vision Architecture** — Fast-lane object detection (300ms) + slow-lane AI reasoning (3s)
- **Haptic Feedback** — Vibration alerts for proximity warnings
- **Location Services** — GPS-based turn-by-turn guidance

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | React Native (Expo SDK 51) |
| Navigation | React Navigation v6 |
| Camera | expo-camera |
| Audio | expo-av |
| Location | expo-location |
| Haptics | expo-haptics |

## Getting Started

### Prerequisites

- Node.js ≥ 18
- Expo CLI (`npm install -g expo-cli`)
- Expo Go app on your device (for testing)

### Installation

```bash
# Install dependencies
npm install

# Start the development server
npx expo start
```

Scan the QR code with Expo Go (Android) or Camera app (iOS) to launch on your device.

### Backend Connection

The app connects to the BlindBuddy FastAPI backend for AI vision processing. Update the server URL in `services/config.js`:

```js
export const API_BASE_URL = 'http://<your-server-ip>:8000';
```

## Project Structure

```
blindbuddy-mobile/
├── App.js                  # Root app with navigation
├── screens/
│   ├── HomeScreen.js       # Landing / start screen
│   └── NavigationScreen.js # Live camera + navigation
├── services/
│   ├── api.js              # Backend API / WebSocket client
│   └── config.js           # App configuration
├── app.json                # Expo configuration
└── package.json            # Dependencies
```

## Related

- [BlindBuddy Web Backend](https://github.com/kripa-code/algogloria-blindbuddy) — FastAPI server with AI vision processing

## License

MIT
