# CryoKit

![CryoKit](cryokit-icon.png)

**Shared Swift Package** | MusicKit Playback, Station Catalog, Weather, Sleep Timer

The engine behind CryoTunes Player and Tally Matrix Clock — extracted into a reusable Swift package so both apps stay in sync.

## Overview

CryoKit is a shared Swift package that powers the music playback, station catalog, weather display, and sleep timer functionality across multiple apps. Instead of maintaining duplicate code in CryoTunes Player (iPhone) and Tally Matrix Clock (tvOS), CryoKit provides a single source of truth. New features land in both apps with one update.

## Modules

### MusicPlaybackManager

The core music engine. Wraps Apple's MusicKit `ApplicationMusicPlayer` with station search, library browsing, playback controls, and state persistence.

```swift
import CryoKit

let player = MusicPlaybackManager()

// Play a station
await player.play(station: .jazz)

// Transport controls
player.togglePlayPause()
player.skipForward()
player.skipBack()

// Shuffle & repeat
player.toggleShuffle()
player.cycleRepeatMode()  // off → all → one → off

// Sleep timer
player.startSleepTimer(minutes: 60)

// Browse user's Apple Music library
await player.loadLibrary()
await player.playPlaylist(player.libraryPlaylists.first!)
```

**Properties** (all `@Observable`):
- `currentStation` — active station enum
- `isPlaying` — playback state
- `nowPlayingTitle` — station or track name
- `currentSongTitle`, `currentArtistName`, `currentArtworkURL` — now playing metadata
- `isShuffleEnabled` — shuffle on/off (persisted)
- `repeatMode` — `.none`, `.all`, `.one` (persisted)
- `sleepTimerEnd`, `sleepTimerRemaining` — active timer state
- `libraryPlaylists`, `libraryAlbums`, `libraryArtists`, `librarySongs` — user library

### MusicStationCatalog

100+ stations organized by category with optimized Apple Music search terms.

```swift
import CryoKit

// Browse categories
let jazzStations = MusicStationOption.stations(for: .music)
let eighties = MusicStationOption.stations(for: .d1980s)
let asmr = MusicStationOption.asmrStations

// Station properties
let station = MusicStationOption.billboard1985
station.searchTerm    // "pop hits 1985"
station.searchType    // .playlistFirst
station.category      // .billboard
station.decade        // .d1980s
station.shouldRepeat  // false
```

**Categories:**
- **Music** — Ambient, Jazz, Country, Electronic, Big Band, Ragtime, and more
- **Popular Hits** — Billboard year-by-year from 1958 to 2025
- **Sound Machine** — Rain, forest, ocean, thunder, Tibetan bowls, ASMR (fan, vacuum, dryer)
- **Focus** — Pure Focus, binaural beats, 432 Hz frequencies

### CryoWeatherManager

WeatherKit + CoreLocation wrapper. Requests location, fetches current weather, reverse geocodes city name.

```swift
import CryoKit

let weather = CryoWeatherManager()
weather.requestWeather()

// Observable properties update automatically
weather.temperature  // "78°F"
weather.condition    // "Mostly Clear"
weather.locationName // "Surfside Beach"
```

### CryoRepeatMode

Repeat mode enum with UI helpers for building transport controls.

```swift
import CryoKit

let mode = CryoRepeatMode.all
mode.displayName  // "All"
mode.systemImage  // "repeat"
mode.isActive     // true
```

### SleepTimerOption

Sleep timer duration options for building timer UI.

```swift
import CryoKit

for option in SleepTimerOption.allCases {
    print(option.displayName)  // "Off", "30m", "1h", "2h", "4h"
    print(option.rawValue)     // 0, 30, 60, 120, 240
}
```

## Shared Views

CryoKit includes ready-made SwiftUI views that work across iOS and tvOS. Pass your app's tint colors — CryoKit handles layout, logic, and state. Add a new station or button to CryoKit, and every app gets it on next build.

### CryoTransportControls

Full transport bar with play/pause, skip, stop, shuffle, and repeat buttons.

```swift
import CryoKit

CryoTransportControls(
    player: playerManager,
    tint: .blue,       // primary text/icon color
    accent: .cyan,     // secondary highlight
    dark: .black,      // button background
    border: .gray,     // button border
    glow: .blue        // active glow effect
)
```

### CryoStationPicker

Complete station navigation — categories, Billboard decades, ASMR, and My Music library browser (playlists, albums, artists).

```swift
import CryoKit

CryoStationPicker(
    player: playerManager,
    tint: .blue,
    accent: .cyan,
    border: .gray
)
```

### CryoSleepTimerPicker

Sleep timer button row with Off, 30m, 1h, 2h, 4h options.

```swift
import CryoKit

CryoSleepTimerPicker(
    player: playerManager,
    tint: .blue,
    accent: .cyan,
    dark: .black,
    border: .gray
)
```

## Compliance & Attribution

### WeatherKit — Required Apple Weather Attribution

Apps using `CryoWeatherManager` (or any WeatherKit data) **must** display a visible attribution to Apple Weather. This is an Apple requirement — failure to comply can result in App Store rejection.

**What you need:**
- Display **" Weather"** (with Apple logo) or **"Apple Weather"** as the data source
- The attribution must be visible wherever weather data appears in your UI
- Link to [Apple Weather](https://weather.apple.com) when the attribution is tapped

**SwiftUI example:**

```swift
Link(destination: URL(string: "https://weather.apple.com")!) {
    Label("Apple Weather", systemImage: "apple.logo")
        .font(.caption2)
        .foregroundStyle(.secondary)
}
```

**Why this exists:** Apple acquired Dark Sky on March 31, 2020 and folded its technology into WeatherKit. [^1] The Dark Sky API was shut down on March 31, 2023, forcing developers to migrate to WeatherKit or third-party alternatives. [^2] Apple's official documentation requires the Apple Weather trademark to be clearly displayed wherever weather data appears. [^3] Developers have reported App Store rejections for missing or improperly placed attribution. [^4] In practice, this means every app using WeatherKit becomes a distribution point for the Apple Weather brand across the App Store.

In February 2026, the original Dark Sky co-founders left Apple and launched Acme Weather, building their own independent forecast stack rather than using WeatherKit. [^5]

### MusicKit — Apple Music Entitlement

Apps using `MusicPlaybackManager` require the MusicKit entitlement enabled on [developer.apple.com](https://developer.apple.com) under App Services (not in Xcode capabilities). Full playback requires the user to have an Apple Music subscription; catalog search and 30-second previews work without one.

### Footnotes

[^1]: [As Apple's WeatherKit launches, Dark Sky for iOS to wind down operations by year-end — TechCrunch (2022)](https://techcrunch.com/2022/09/13/as-apples-weatherkit-launches-dark-sky-for-ios-to-wind-down-operations-by-year-end/)
[^2]: [Dark Sky — Acquisition, API, Apple Weather — AppleInsider](https://appleinsider.com/inside/dark-sky)
[^3]: [WeatherKit Data Source Attribution — Apple Developer](https://developer.apple.com/weatherkit/data-source-attribution/)
[^4]: [Proper WeatherKit Attribution? — Apple Developer Forums](https://developer.apple.com/forums/thread/727294)
[^5]: [The Dark Sky Team Left Apple to Build What Apple Couldn't: Acme Weather — Tech Between the Lines (2026)](https://www.techbetweenthelines.com/the-dark-sky-team-left-apple-to-build-what-apple-couldnt-acme-weather/)

## Installation

### Swift Package Manager

Add CryoKit as a dependency in your Xcode project:

1. **File → Add Package Dependencies**
2. Enter: `https://github.com/fluhartyml/CryoKit`
3. Select version or branch
4. Add to your target

Or add to `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/fluhartyml/CryoKit", branch: "main")
]
```

### Requirements

- iOS 18.0+ / tvOS 18.0+ / macOS 14.0+
- Swift 5+
- Apple Music entitlement (MusicKit)
- WeatherKit entitlement (for CryoWeatherManager)
- Location Services (for CryoWeatherManager)

## Apps Using CryoKit

- **[CryoTunes Player](https://github.com/fluhartyml/CryoTunesPlayer)** — iPhone retro music player (App Store)
- **[Tally Matrix Clock](https://github.com/fluhartyml/Tally-Matrix-Clock)** — tvOS matrix rain clock with music (App Store)

## Project Information

- **Repository**: [fluhartyml/CryoKit](https://github.com/fluhartyml/CryoKit)
- **Language**: Swift
- **Frameworks**: MusicKit, WeatherKit, CoreLocation, MediaPlayer
- **License**: GPL v3
- **Developer**: Michael Lee Fluharty
- **Engineered with**: Claude by Anthropic

## Support

For issues, questions, or feature requests:
- Open an issue on [GitHub](https://github.com/fluhartyml/CryoKit/issues)
- Email: [michael@fluharty.com](mailto:michael@fluharty.com)
- Visit: [Portfolio Website](https://fluharty.me)

-----

[Portfolio](https://fluharty.me) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----
