# Architecture

Levyra is built as two platform-native applications sharing the same product philosophy while keeping platform-specific runtime concerns independent.

- **Android** uses Kotlin, Jetpack Compose and AndroidX Media3 / ExoPlayer.
- **Windows** uses Kotlin, Compose Multiplatform and libvlc.

The architecture prioritizes playback reliability, responsive UI, local-first data and clear ownership of application state.

---

# High-level architecture

```mermaid
flowchart TD
    USER[User]

    USER --> UI[UI Layer]
    UI --> STATE[State / ViewModels]
    STATE --> DATA[Data & Resolution Layer]
    STATE --> PLAYBACK[Playback Layer]

    DATA --> NETWORK[Remote Sources]
    DATA --> LOCAL[Local Storage]

    PLAYBACK --> MEDIA[Media Engine]
    PLAYBACK --> QUEUE[Queue & Session]
    PLAYBACK --> OFFLINE[Offline Media]

    NETWORK --> DATA
    LOCAL --> STATE

    MEDIA --> OUTPUT[Audio / Video Output]
    QUEUE --> UI
```

The exact implementation differs between Android and Windows, but the general separation of responsibilities remains consistent.

---

# Android architecture

The Android application lives primarily under:

```text
app/src/main/java/com/luc4n3x/levyra/
```

Its main architectural areas include:

```text
ui/
viewmodel/
data/
player/
```

---

## UI layer

```text
ui/
```

The UI is implemented with **Jetpack Compose**.

Its responsibility is presentation and user interaction.

The UI should:

- Render application state
- Forward user actions
- Avoid owning playback logic
- Avoid expensive blocking work
- Remain responsive while data is loading
- React to state changes instead of manually synchronizing screens

Visual components should not become owners of persistent application state.

---

## State layer

```text
viewmodel/
```

ViewModels coordinate application state between the UI and the underlying systems.

Levyra favors:

- Unidirectional data flow
- Predictable state ownership
- Immutable UI state where appropriate
- Lifecycle-aware asynchronous work
- Clear separation between presentation and runtime systems

A simplified flow looks like:

```mermaid
flowchart LR
    UI[Compose UI]
    ACTION[User Action]
    VM[ViewModel / State Owner]
    DOMAIN[Data or Player]
    STATE[Updated State]

    UI --> ACTION
    ACTION --> VM
    VM --> DOMAIN
    DOMAIN --> VM
    VM --> STATE
    STATE --> UI
```

---

# Data and resolution

```text
data/
```

The data layer is responsible for obtaining and preparing information required by the application.

This can include:

- Music metadata
- Search results
- Artist and album information
- Lyrics
- Stream resolution
- Persistent application data
- Playback preparation
- Network-backed information

Remote work should remain asynchronous and must not unnecessarily block the UI thread.

---

# Playback architecture

```text
player/
```

Playback is one of Levyra's most important runtime systems.

On Android, Levyra uses **AndroidX Media3 / ExoPlayer**.

The playback architecture is responsible for:

- Audio playback
- Queue ownership
- MediaSession integration
- Background playback
- Playback notifications
- Android Auto integration
- Playback state
- Track transitions
- Stream preparation
- Offline playback

Playback ownership must remain consistent across the application.

```mermaid
flowchart TD
    APP[Levyra UI]
    VM[State / Commands]
    SERVICE[Playback Service]
    SESSION[MediaSession]
    PLAYER[Media3 / ExoPlayer]

    SERVICE --> QUEUE[Queue]
    SERVICE --> NOTIFICATION[Media Notification]
    SERVICE --> AUTO[Android Auto]

    APP --> VM
    VM --> SERVICE
    SERVICE --> PLAYER
    PLAYER --> SESSION
    SESSION --> APP
```

The player, MediaSession, notification, queue and background service should represent the same playback state.

---

# Audio and video

Levyra supports both music playback and native video experiences.

These modes are related but remain logically distinct.

```text
Audio playback
      │
      ├── Media3 / ExoPlayer
      ├── Queue
      ├── MediaSession
      └── Background playback

Video playback
      │
      ├── Native video surface
      ├── Video-specific controls
      └── Shared media context where appropriate
```

Changes to one mode should not accidentally modify the behavior of the other.

---

# Motion artwork and Canvas

Visual media such as Canvas and motion artwork are **decorative enhancements**.

They must never become a dependency for audible playback.

Conceptually:

```text
Track requested
      │
      ▼
Resolve playable media
      │
      ▼
START AUDIO
      │
      ├──────────────► Artwork
      ├──────────────► Canvas
      └──────────────► Motion visuals
```

Audio should remain able to begin even if visual content is unavailable, slow or fails entirely.

---

# Local-first data

Levyra keeps important listening information locally.

Depending on the feature, this includes data such as:

- Playlists
- Favorites
- Listening history
- Listening statistics
- Queue state
- Settings
- Followed artists
- Offline media information

The goal is to avoid making core application behavior dependent on a mandatory Levyra account or remote telemetry service.

---

# Offline architecture

Downloaded music is designed to remain useful outside Levyra.

Supported downloads can be stored as portable media files rather than being locked inside a proprietary application-only container.

Offline systems interact with:

```mermaid
flowchart LR
    DOWNLOAD[Download]
    FILE[Portable Media File]
    META[Metadata]
    ART[Artwork]
    LYRICS[Lyrics]
    LOCAL[Local Library]
    PLAYER[Levyra Player]

    DOWNLOAD --> FILE
    META --> FILE
    ART --> FILE
    LYRICS --> FILE

    FILE --> LOCAL
    LOCAL --> PLAYER
```

Local media should remain available even when network sources are unavailable.

---

# Preferences

Persistent settings use local storage as their durable source of truth.

Runtime code should avoid repeatedly blocking while waiting for storage access.

The preferred direction is:

```text
Persistent preferences
        │
        ▼
In-memory state
        │
        ├──► UI
        ├──► Player
        └──► Runtime systems
```

Hot runtime paths should consume already-available state whenever possible rather than performing synchronous storage reads.

---

# Networking and extraction

Network-backed music playback involves several separate responsibilities.

```mermaid
flowchart LR
    REQUEST[Track Request]
    META[Metadata]
    RESOLVER[Stream Resolver]
    SOURCE[Remote Source]
    RESULT[Playable Stream]
    PLAYER[Playback Engine]

    REQUEST --> META
    META --> RESOLVER
    RESOLVER --> SOURCE
    SOURCE --> RESULT
    RESULT --> PLAYER
```

Network failures should not unnecessarily destabilize unrelated application state.

Retries, fallbacks and cancellation should remain bounded and lifecycle-aware.

---

# Windows architecture

The Windows application lives under:

```text
desktop/
```

Important areas include:

```text
desktop/
├── app/
├── player/
├── core/
└── packaging/
```

---

## Desktop UI

```text
desktop/app/
```

The desktop interface uses **Compose Multiplatform**.

This layer manages the desktop application experience and platform-specific lifecycle.

---

## Desktop playback

```text
desktop/player/
```

Windows playback uses **libvlc** rather than the Android Media3 runtime.

The desktop player handles platform-specific concerns such as:

- Native playback
- Desktop media behavior
- Hardware acceleration
- Global controls
- Windows-specific lifecycle behavior

---

## Desktop core

```text
desktop/core/
```

The desktop core contains platform-specific application services such as:

- Stream resolution
- Downloads
- Local application storage
- Runtime coordination

---

# Platform independence

Android and Windows intentionally use different playback runtimes.

```mermaid
flowchart TD
    PRODUCT[Levyra]

    PRODUCT --> ANDROID[Android]
    PRODUCT --> WINDOWS[Windows]

    ANDROID --> COMPOSE[Jetpack Compose]
    ANDROID --> MEDIA3[Media3 / ExoPlayer]

    WINDOWS --> CMP[Compose Multiplatform]
    WINDOWS --> VLC[libvlc]

    COMPOSE --> PRINCIPLES[Shared Engineering Principles]
    MEDIA3 --> PRINCIPLES
    CMP --> PRINCIPLES
    VLC --> PRINCIPLES
```

They share product behavior and engineering principles without forcing platform-specific functionality into one runtime.

Android and Windows releases and versioning remain independent.

---

# Performance principles

Performance-sensitive work should follow several rules:

- Never perform expensive disk work on the UI thread
- Avoid blocking network operations
- Avoid synchronous database access in hot paths
- Avoid repeated preference storage reads
- Keep parsing and decoding away from UI-critical execution
- Cancel obsolete asynchronous work
- Bound retries and caches
- Prefer existing state owners over duplicated state
- Start playback independently from decorative UI work

Responsiveness is treated as an architectural requirement, not only a UI optimization.

---

# Reliability principles

Changes should protect:

- Playback
- Queue state
- MediaSession
- Notifications
- Android Auto
- Downloads
- Favorites
- Playlists
- Lyrics
- History
- Settings
- Localization
- Backups
- User data

A failure in a secondary feature should not unnecessarily compromise core playback.

---

# Privacy principles

Levyra follows a local-first and privacy-conscious architecture.

Core principles include:

- No mandatory Levyra account
- No unnecessary telemetry
- No hidden tracking
- Listening information remains local by default
- User data should remain portable
- Network communication should serve explicit application functionality

---

# Engineering philosophy

Levyra development generally follows:

```text
Plan
  ↓
Execute
  ↓
Verify
```

Changes should favor the **smallest coherent solution** that fixes the actual root cause while preserving existing behavior.

Large unrelated refactors should not be mixed into focused fixes.

---

# Explore the source

### Android

[Android application](https://github.com/LUC4N3X/Levyra-deepsound/tree/main/app)

### Windows

[Desktop application](https://github.com/LUC4N3X/Levyra-deepsound/tree/main/desktop)

### Project documentation

[Documentation](https://github.com/LUC4N3X/Levyra-deepsound/tree/main/docs)

### Engineering rules

[AGENTS.md](https://github.com/LUC4N3X/Levyra-deepsound/blob/main/AGENTS.md)

---

[← Development](Development) · [Home](Home)