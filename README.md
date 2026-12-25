<div align="center">

<h1>Fuzzy</h1>

<h3>A little space for the people you care about.</h3>

<p>
A mobile app for staying close to friends and partners — chat, share moods and notes,<br>
see how far apart you are, and tap on a shared screen.
</p>

<img alt="Expo" src="https://img.shields.io/badge/Expo-111111?style=flat-square&logo=expo&logoColor=white">
<img alt="React Native" src="https://img.shields.io/badge/React_Native-111111?style=flat-square&logo=react&logoColor=white">
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-111111?style=flat-square&logo=typescript&logoColor=white">
<img alt="InstantDB" src="https://img.shields.io/badge/InstantDB-111111?style=flat-square">
<img alt="NativeWind" src="https://img.shields.io/badge/NativeWind-111111?style=flat-square">

</div>

---

## Meet Fuzzy

Fuzzy is an Expo / React Native app (iOS-first) for keeping a small circle of people close. You add friends or a partner with a friend code, then share small, low-pressure moments with them instead of a noisy feed.

## Features

| Screen | What it does |
|:---|:---|
| **Chats** (`chats`, `message`, `add-chat`) | Direct and group conversations, with image messages, reactions, replies and read state |
| **Spicy messages** (`spicy-message`) | A separate, age-gated message space (see *Age groups* below) |
| **Notes & moods** (`notes`) | Pick a mood emoji and leave a note that your friend or partner can see |
| **Distance** (`distance`) | Uses location permission to show the distance between you and a friend on an SVG globe |
| **Finger tap** (`finger-tap`) | Draw with your finger on a shared canvas; the strokes sync between both people |
| **Profile** (`profile`) | Username, friend code, emoji or photo, and notification preference |

Other details visible in the code:

- Sign-in and data sync run through [InstantDB](https://www.instantdb.com) (`@instantdb/react-native`).
- Friend requests and invitations use `connections` and `invitations` records.
- On first launch the user sets a username (`UsernameSetup`) and confirms an age group (`AgeVerification`: `teen` or `adult`).
- Push notifications use `expo-notifications`; the token is stored on the user's profile.

## Getting started

**Requirements:** Node.js and npm, an Expo-compatible simulator or device. The app uses `expo-dev-client`, so native features such as push notifications need a development build rather than Expo Go.

```sh
npm install
npx expo start        # start the dev server
npm run ios           # expo run:ios (native build)
npm run android       # expo run:android
npm run web           # expo start --web
```

`ios/` and `android/` are git-ignored; Expo generates them on `expo run:*`.

### Configuration

- **InstantDB app ID** is set as the `APP_ID` constant in `src/utils/db.ts`. To run against your own backend, create an app at [instantdb.com](https://www.instantdb.com) and replace it with `<YOUR_INSTANT_APP_ID>`. Push your schema from `src/instant.schema.ts` with the Instant CLI.
- **Push server URL** is set in `src/config/environment.ts`. In its current form every environment, including `__DEV__`, resolves to the `prod` entry (`https://fuzzy-notifications-server.fly.dev`). Edit this file to point at `http://localhost:3000` or your own deployment.
- **EAS builds** are configured in `eas.json` (`development`, `preview`, `production` profiles). Before building under your own account, update the bundle identifier and EAS project ID in `app.json`, plus the `submit` block in `eas.json`.

## Data model

Defined in `src/instant.schema.ts`: `profiles`, `connections`, `invitations`, `relationships`, `friendships`, `groups`, `choice` (the currently selected chat), `messages` and `fingerTaps`, all linked to InstantDB's built-in `$users`.

## Push notification server

`push-server/notifications-server/` is a small Express service that wraps `expo-server-sdk`.

| Endpoint | Purpose |
|:---|:---|
| `POST /register-token` | Validate and store an Expo push token (in memory only) |
| `POST /send-notification` | Send a notification to one token |
| `POST /broadcast` | Send to multiple tokens |
| `GET /test` | Health check |

```sh
cd push-server/notifications-server
npm install
npm run dev     # nodemon server.js, listens on PORT (3000 in fly.toml)
```

It ships with a `Dockerfile` and a `fly.toml` for [Fly.io](https://fly.io) (app `fuzzy-notifications-server`, region `sjc`). Registered tokens are kept in memory, so they are lost when the server restarts.

## Project structure

```
src/
  app/            Expo Router screens (index, chats, message, notes, distance, ...)
  components/     Login, UsernameSetup, AgeVerification, ChatsPanel, notifications, ...
  config/         Push server URL
  hooks/          usePushNotifications
  services/       pushNotificationService
  utils/          db (InstantDB client), navigation, chat helpers, shared themes
  instant.schema.ts
push-server/      Express push notification service (Fly.io)
```

## Permissions

The app requests photo library, camera, location, notification and microphone access (see `app.json`). The microphone is declared for future voice features.

## Built with

Expo SDK 54 · Expo Router 6 · React 19 · React Native 0.81 · NativeWind 4 / Tailwind CSS 3 · Reanimated 4 · react-native-svg · InstantDB

## License

No license file is included in this repository.
