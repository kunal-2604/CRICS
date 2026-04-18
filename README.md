# CRICS

CRICS is a Flutter cricket event and player management app with Firebase authentication and a backend-powered analytics dashboard.

## App Overview

CRICS provides:

- Email/password authentication using Firebase Auth
- Player registration with role selection (Batsman, Bowler, All-Rounder, Wicket-Keeper)
- Persistent login using `shared_preferences`
- Dashboard access to:
  - Player statistics and performance summary
  - Upcoming matches
  - All matches
  - Leaderboard for top batsmen and bowlers
  - Player team details
  - Cricket events

## Key Screens

- `LoginScreen` — User login
- `RegisterScreen` — New player registration
- `DashboardScreen` — Navigation hub for app features
- `PlayerStatsScreen` — Player performance and recent matches
- `UpmatchesScreen` — Upcoming matches list
- `MatchesScreen` — All matches list
- `LeaderboardScreen` — Top batsmen and bowlers
- `MyTeamScreen` — Player team roster and team stats
- `EventsScreen` — Upcoming event listings

## Architecture

- `lib/main.dart` initializes Firebase and handles first launch/login flow
- `lib/services/api_service.dart` consumes backend APIs at `https://crics-backend.onrender.com/api`
- `lib/screens/` contains the main UI screens
- `lib/firebase_options.dart` contains platform-specific Firebase configuration

## Backend API Endpoints

The app expects the following backend routes:

- `GET /matches/upcoming`
- `GET /matches`
- `POST /register`
- `GET /players/{playerId}`
- `GET /players/{playerId}/stats`
- `GET /players/{playerId}/recent-matches`
- `GET /players/{playerId}/win-contribution`
- `GET /players/{playerId}/summary`
- `GET /players/{playerId}/team`
- `GET /players/{playerId}/match-contributions`
- `GET /players/id-by-email/{email}`
- `GET /top-batsmen`
- `GET /top-bowlers`
- `GET /events`
- `GET /team/my-team/{playerId}`

## Setup

1. Ensure Flutter is installed and configured.
2. Run `flutter pub get`.
3. Verify `lib/firebase_options.dart` is configured for your Firebase project.
4. Run the app:

```bash
flutter run
```

## Notes

- The app uses `firebase_auth` and `firebase_core` for authentication.
- API calls are implemented in `lib/services/api_service.dart`.
- The dashboard automatically redirects authenticated users to their `DashboardScreen`.
- Current app title is `CRICS`.

## Dependencies

The app depends on:

- `firebase_core`
- `firebase_auth`
- `shared_preferences`
- `http`
- `google_fonts`
- `intl`
- `fl_chart`
- `fluttertoast`

---

This README now reflects the current CRICS app structure and features based on the `lib/` source code.