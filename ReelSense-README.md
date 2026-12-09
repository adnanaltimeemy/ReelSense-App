# ReelSense — movies that fit your life

ReelSense is a SwiftUI app for iPhone and iPad (iOS 17+). It recommends films by combining what's trending with your hobbies, lifestyle and mood, and it explains each pick ("#3 trending this week", "Short enough to finish on your commute").

| | |
|---|---|
| Developer | Adnan Altimeemy, Manchester, UK |
| Bundle ID | `com.adnanaltimeemy.reelsense` |
| Version | 1.0 (build 1) |
| Platforms | iPhone and iPad, iOS 17.0 or later |
| Category | Entertainment |
| Dependencies | None (SwiftUI, Observation, Security; no third-party packages) |
| Documents | **User Guide** and **Privacy Policy** (shared docs — link the privacy policy in App Store Connect) |

## Quick start
1. Open `ReelSense.xcodeproj` in **Xcode 16 or later**.
2. Select the **ReelSense** target, go to *Signing & Capabilities*, and choose your Team.
3. Pick an iPhone or iPad simulator (or a device) and press **Run** (⌘R).

The project uses Xcode 16 synchronised folders. Any file you add under `ReelSense/` is compiled automatically, so there's no need to edit the project file.

## Features
| Screen | What it does |
|---|---|
| Onboarding | Name, hobbies (18), lifestyle (10), usual moods (9), watch time, "Keep it gentle" |
| For You | Tonight's Pick, *Ready to stream* (on your services), *Trending & made for you*, *Because you love…* rows, lifestyle rows, Hidden gems |
| Trending | Ranked chart, switchable between "Everyone" and "For me" |
| Discover | Filter by vibe, runtime (80–200 min), hobby and **Only on my services**, plus *Surprise me* |
| Film page | Match %, reasons, **Where to watch** (stream / rent / buy in your country), watchlist, watched, thumbs up/down, share, *More like this* |
| Watchlist | To watch and watched lists, with swipe actions |
| Profile | Card-based settings: profile header, hobby and mood tile grids, lifestyle list, viewing habits, my streaming services + country, TMDB connection, feedback stats, reset |

On iPhone the app uses a tab bar. On iPad it uses a sidebar (`NavigationSplitView`) with wider, side-by-side layouts. The app always runs in dark mode with an amber accent.

## Live trends (optional)
With no setup, the app works offline from a built-in catalogue of about 70 films and an editorial trend snapshot. To get live data:

1. Create a free account at themoviedb.org, then go to Settings → API.
2. Copy the **API Read Access Token** (the v3 API key also works).
3. In the app, go to **Profile → Live Trends**, paste it and tap **Connect**.

ReelSense then calls `GET /3/trending/movie/week` and `GET /3/movie/{id}` (for runtimes, top 20 only), and loads posters from `image.tmdb.org`. Trends refresh every 6 hours, or when the user pulls to refresh. The token is stored in the Keychain.

Curated films that are trending keep their detailed tags but take the live rank. New trending films are tagged automatically from their TMDB genres and from keywords in their synopsis.

## Where to watch (needs the TMDB token)
- `Services/WatchService.swift` resolves each curated film to a TMDB id (`GET /3/search/movie` by title + year, cached in `PersistedState.tmdbIDs`) and fetches `GET /3/movie/{id}/watch/providers`.
- Results for the chosen country (`profile.watchRegion`, defaulting to the device region) are split into Stream (subscription, free and ad-supported), Rent and Buy, and cached for 24 hours in `PersistedState.availability`.
- Users pick their services in Profile (`StreamingService` in `Models/Streaming.swift`). Provider names are matched by keyword, so variants like "Netflix Standard with Ads" still count.
- `AppModel.prefetchAvailability` checks many films at once, with at most 6 requests in flight. It powers For You → *Ready to stream* and Discover → *Only on my services*.
- **Attribution:** TMDB requires watch-provider data to be credited to **JustWatch**. The film page shows "Availability data from JustWatch, via TMDB". Keep it.

## How a film is scored
The weights live in `Engine/RecommendationEngine.swift`.

| Signal | Weight | Notes |
|---|---|---|
| Hobby overlap | 35% | Adjusted by thumbs up/down history |
| Mood match | 20% | Uses Discover's mood filter when one is set |
| Lifestyle fit | 20% | Commuter → ≤105 min, Parent → family-friendly, Night Owl → thrillers/horror, and so on |
| Trend | 15% | Live TMDB rank, or the snapshot score |
| Runtime fit | 10% | Compared against the user's time budget |

Acclaimed films get a +0.03 bonus. With "Keep it gentle" on, films at intensity 4–5 get −0.25. Watched and thumbs-down films are excluded.

## Project structure
```
ReelSense/
  ReelSenseApp.swift                 App entry, injects AppModel
  Models/      Taste.swift           Hobby, Lifestyle, Mood, Trait, TimeBudget
               Movie.swift           Movie model (curated + live)
               UserProfile.swift     UserProfile, PersistedState
  Data/        MovieCatalog.swift    Curated catalogue with tags and trend snapshot
  Engine/      RecommendationEngine.swift  Scoring, reasons, "more like this"
  Models/      Streaming.swift       WatchProvider, WatchAvailability, StreamingService, regions
  Services/    TrendService.swift    TMDB client and auto-tagging
               WatchService.swift    TMDB search + watch providers (JustWatch data)
               KeychainStore.swift   Token storage
  Store/       AppModel.swift        @Observable state, persistence, trend refresh
  Views/       RootView (tabs / sidebar), Onboarding, ForYou, Trending,
               Discover, MovieDetail, Watchlist, Profile
  Views/Components/  Theme, PosterView, Chips (FlowLayout), MovieCards,
                     InterestTitles (section titles, summaries),
                     WhereToWatch (film-page card, provider chips)
  Assets.xcassets    AppIcon (default / dark / tinted), AccentColor
```

## Data and privacy
- All user data lives on the device, in `UserDefaults` (JSON-encoded `PersistedState`), plus the Keychain for the token. Decoding is tolerant: new fields fall back to defaults, so app updates never wipe a profile.
- There are no accounts, analytics, ads or tracking. The only network calls go to TMDB, and only after the user adds a token. Film titles and IDs are sent; the user's profile and chosen services never are.
- The App Store privacy label is **Data Not Collected**. See the Privacy Policy document for the full text.

## Catalogue accuracy
Years and runtimes for every 2024–2025 film were checked against public listings (Box Office Mojo, The Numbers, BBFC/IFCO) in December 2026, along with a spot check of older titles. Two runtimes were corrected: *KPop Demon Hunters* (95 min) and *Jurassic World Rebirth* (134 min). The trend scores and tags remain editorial judgement.

## Customising
- **Add films:** append entries to `MovieCatalog.swift` using the compact initialiser.
- **Tune scoring:** change the weights at the top of `RecommendationEngine.swift`.
- **Add a hobby, lifestyle or mood:** add a case to the enum in `Taste.swift` with its title and symbol. For a new lifestyle, also add a rule in `lifestyleFit`.
- **Change the theme colours:** edit `Views/Components/Theme.swift`.

## App Store checklist
- [ ] Set your Team and confirm the bundle ID is available.
- [ ] Confirm "ReelSense" is available as an app name in App Store Connect.
- [x] Support email added to the Privacy Policy (adnanaltimeemy@outlook.com). Publish its link.
- [ ] Set the privacy label to **Data Not Collected**.
- [ ] Keep the TMDB attribution (already shown in Profile, Trending and the film page) and review TMDB's API terms for commercial use.
- [ ] Take iPhone 6.9" and iPad 13" screenshots.
