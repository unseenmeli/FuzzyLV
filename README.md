<div align="center">

<img src="assets/icon.png" alt="Fuzzy logo: the word Fuzzy in white brush lettering over concentric pink, purple and teal rings" width="160">

<h1>Fuzzy</h1>

<h3>Stay close, wherever you are.</h3>

<p>
A mobile app for the people you care about: real-time chat, moods and notes,<br>
the distance between you, and a touch canvas, for friends and partners.
</p>

<p>
<a href="#what-makes-fuzzy-good">Why it's good</a> &nbsp;·&nbsp;
<a href="#features">Features</a> &nbsp;·&nbsp;
<a href="#technical-choices-that-matter">Technical choices</a> &nbsp;·&nbsp;
<a href="#getting-started">Getting started</a> &nbsp;·&nbsp;
<a href="#push-notification-server">Push server</a>
</p>

<img alt="Expo" src="https://img.shields.io/badge/Expo_54-111111?style=flat-square&logo=expo&logoColor=white">
<img alt="React Native" src="https://img.shields.io/badge/React_Native-111111?style=flat-square&logo=react&logoColor=white">
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-111111?style=flat-square&logo=typescript&logoColor=white">
<img alt="InstantDB" src="https://img.shields.io/badge/InstantDB-111111?style=flat-square">
<img alt="NativeWind" src="https://img.shields.io/badge/NativeWind-111111?style=flat-square">

</div>

<br>

<img src="docs/images/hero.svg" alt="Conceptual illustration: two people shown as avatars linked by a dashed line labeled distance, next to an abstract phone with chat bubbles and a mood row. Not a screenshot." width="100%">

---

## Meet Fuzzy

Fuzzy is an Expo / React Native app (iOS-first) for keeping a small circle of people close. You connect with friends or a partner using a short friend code, then share small, low-pressure moments with them instead of a noisy feed: a message, a mood, a note, how far apart you are.

<br>

## What makes Fuzzy good

<table>
<tr>
<td width="50%" valign="top">

<h3>Real-time without a chat backend</h3>
<p>Messages, read ticks, reactions and replies are records in <a href="https://www.instantdb.com">InstantDB</a>, and every screen is a live query. There is no custom chat server to run; the only server in the repo handles push notifications.</p>

</td>
<td width="50%" valign="top">

<h3>One chat engine, three kinds of bond</h3>
<p>Partners, friends and friend-code connections share the same screens. A synced <code>choice</code> record says which chat is active, and the theme is picked from its type.</p>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<h3>Rooms that need no coordination</h3>
<p>A chat's room id comes from the two usernames sorted alphabetically, so both phones derive the same id on their own, with no lookup or handshake.</p>

</td>
<td width="50%" valign="top">

<h3>Privacy-minded age gate</h3>
<p>A birth date picks a <code>teen</code> or <code>adult</code> group. Only the group is saved to the profile; the birth date itself stays on the device. Adult-only chat needs a further 18+ confirmation.</p>

</td>
</tr>
</table>

<br>

## Features

| Screen | What it does |
|:---|:---|
| **Chats** (`chats`, `message`, `add-chat`) | Conversations with partners and friends, including image messages, reactions, replies and read ticks |
| **Spicy messages** (`spicy-message`) | A separate chat space for adults, kept apart from normal chats (see *Age groups*) |
| **Notes & moods** (`notes`) | Pick a mood emoji and leave a note that your friend or partner can see |
| **Distance** (`distance`) | Shows the distance between you and a friend on an SVG globe, using location permission |
| **Finger tap** (`finger-tap`) | A touch canvas where your finger leaves a trail that fades after about three seconds |
| **Profile** (`profile`) | Username, friend code, emoji or photo, and the notification preference |

Other details visible in the code:

- Sign-in and data sync run through InstantDB (`@instantdb/react-native`).
- On first launch the user sets a username (`UsernameSetup`), which generates a unique friend code, and confirms an age group (`AgeVerification`).
- Friend requests and invitations are `connections` and `invitations` records.
- Push notifications use `expo-notifications`; the token is stored on the user's profile and respected through a `notificationsEnabled` flag.

<br>

## Technical choices that matter

<img src="docs/images/architecture.svg" alt="Architecture diagram: the Fuzzy app syncs with InstantDB in real time, and sends push requests to a small Express server on Fly.io that uses the Expo push service to notify the other person's phone." width="100%">

### InstantDB instead of a bespoke backend

Reads are live queries (`db.useQuery`) and writes are transactions (`db.transact`), so a new message appears on the other phone without polling code or a socket layer. The schema in `src/instant.schema.ts` is the whole data model, and the client is the only thing that talks to it.

**Why it matters:** a small project gets real-time sync, auth and storage while keeping the codebase focused on the product. The trade-off is that logic such as sending a push after a message runs on the sender's device.

### A single model for relationships, friendships and connections

<img src="docs/images/chat-model.svg" alt="Diagram: relationship, friendship and connection records feed a synced choice record, which drives the shared screens for messages, notes, distance, finger tap and the age-gated chat. The room id is made from both usernames, sorted." width="100%">

Rather than three copies of the chat UI, the screens read the active `choice` and look up the matching record. Themes are keyed by type (`themes[choice.activeType]`).

**Why it matters:** adding or changing a feature (notes, distance, finger tap) lands in every kind of relationship at once.

### Deterministic room ids and friend codes

`getChatId` and the room ids used by the messaging screens sort the two usernames before joining them, so the id is the same from either side. Friend codes are generated at username setup and checked against existing profiles before use, then shown as `XXX-XXX`. Connecting is a lookup by code.

**Why it matters:** two clients agree on a shared identifier with no server round-trip, and joining someone is as simple as typing six characters.

### Distance computed on the device

Each person's coordinates are written to their own record, and the other client reads them and applies the haversine formula (`calculateDistance` in `src/app/distance.tsx`, Earth radius 6371 km). The app asks only for foreground location permission.

**Why it matters:** no location server or geocoding service is needed. Note that coordinates are stored in the shared database record so the other person can read them, so treat this as location sharing between two consenting people.

### Age groups

`AgeVerification` turns a birth date into `teen` (under 18) or `adult`. The group is saved on the profile and cached locally; the birth date is kept in on-device storage only. Teens see an explanation and have access to everything except adult content, while adults must confirm they are 18 or older to enter the adult chat. Those messages use the same `messages` entity, separated by `chatType: "spicy"` and their own room id.

**Why it matters:** one message pipeline serves both audiences, and the separation is by data, not by a second system.

### A deliberately tiny push server

`push-server/notifications-server/` is an Express app around `expo-server-sdk` with a Dockerfile and `fly.toml`. The app posts to it after writing a message, and it forwards to the Expo push service.

**Why it matters:** the only custom server is a small stateless relay. Registered tokens are held in memory, so a restart clears them; the profile record remains the durable source of each user's token.

<br>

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

It ships with a `Dockerfile` and a `fly.toml` for [Fly.io](https://fly.io) (app `fuzzy-notifications-server`, region `sjc`).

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
docs/images/      Conceptual illustration and diagrams used in this README
assets/           App icon and splash images
```

## Current limitations

- **Finger tap is local for now.** In the current code the touch trail is drawn on your own screen; the presence publishing that would show it to the other person is stubbed out, and the `fingerTaps` entity exists in the schema for it.
- **Push tokens in the relay are in memory**, as noted above.
- Images in this README are conceptual illustrations, not screenshots.

## Permissions

The app requests photo library, camera, location, notification and microphone access (see `app.json`). The microphone is declared for future voice features.

## Built with

Expo SDK 54 · Expo Router 6 · React 19 · React Native 0.81 · NativeWind 4 / Tailwind CSS 3 · Reanimated 4 · react-native-svg · InstantDB

## License

No license file is included in this repository.
