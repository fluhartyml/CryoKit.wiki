# Developer Notes — CryoKit

> Synced from MusicPlaybackManager.swift header + package public API — this page mirrors the in-project developer notes.

---

## Diamond Rule

You can only ADD to CryoKit. You are NOT allowed to subtract code or features. No removals without express written consent.

Claude may not remove, subtract, or modify code within CryoKit.
Claude may, however, add to it with express written consent from human.

---

## tvOS Font Override

CryoStationPicker accepts a `fontSize` parameter (default 18pt) that scales all text proportionally.
tvOS apps should pass a larger value (e.g. 28) for TV-distance readability:

```swift
CryoStationPicker(
    player: playerManager,
    tint: tint,
    accent: accentTint,
    border: tint.opacity(0.3),
    fontSize: 28
)
```

All font sizes in the picker scale relative to this base value. The system focus highlight adapts naturally — no `.scaleEffect()` needed.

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
