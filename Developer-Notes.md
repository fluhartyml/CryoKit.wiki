# Developer Notes — CryoKit

> Synced from MusicPlaybackManager.swift header + package public API — this page mirrors the in-project developer notes.

---

## Diamond Rule

You can only ADD to CryoKit. You are NOT allowed to subtract code or features. No removals without express written consent.

Claude may not remove, subtract, or modify code within CryoKit.
Claude may, however, add to it with express written consent from human.

---

## Data Layer Only

CryoKit is a data and information relay. It provides playback, station catalog, library access, and weather data. It must NEVER contain font modifiers, text styles, or presentation logic. All aesthetic decisions belong to the consuming app (CryoTunes, Tally Matrix, etc.).

CryoKit views accept `tint`, `accent`, and `border` color parameters — the app provides these for foreground color use. All other presentation (fonts, sizes, button styles, spacing) is the consuming app's responsibility.

This principle applies to CryoKit and all future shared packages.

---

## Public API Summary

### Classes

- **MusicPlaybackManager** — Observable class managing MusicKit playback, station selection, shuffle/repeat, sleep timer, Now Playing metadata, and authorization.
- **CryoWeatherManager** — Observable class providing WeatherKit current conditions and CoreLocation integration.

### Views

- **CryoStationPicker** — SwiftUI view for browsing and selecting music stations (categories, decades, genres). Accepts `fontSize` parameter for platform-specific scaling (default 18pt).
- **CryoTransportControls** — SwiftUI view providing play/pause/skip/stop transport buttons.
- **CryoSleepTimerPicker** — SwiftUI view for selecting a sleep timer duration.

### Enums

- **MusicStationOption** — 80+ curated Apple Music stations (genres, decades, nature, focus).
- **StationCategory** — Top-level station groupings: Music, Popular Hits, Sound Machine, Focus.
- **BillboardDecade** — Decade picker values from 1950s through 2020s.
- **StationSearchType** — Search type variants for station catalog queries.
- **SleepTimerOption** — Timer durations (30m, 1h, 2h, 4h).
- **CryoRepeatMode** — Repeat modes: none, all, one.

### Files

| File | Purpose |
|------|---------|
| MusicPlaybackManager.swift | Playback engine, Now Playing, shuffle/repeat, sleep timer |
| MusicStationCatalog.swift | Station definitions, categories, decade picker, enums |
| WeatherManager.swift | WeatherKit + CoreLocation |
| Views/CryoStationPicker.swift | Station browsing UI |
| Views/CryoTransportControls.swift | Transport button bar |
| Views/CryoSleepTimerPicker.swift | Sleep timer selection UI |
