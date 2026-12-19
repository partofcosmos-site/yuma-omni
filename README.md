# Yuma Omni (Public Releases)

**Yuma Omni** is a fast, clean, low-RAM Android YouTube Music & media player built for smooth playback, instant search, and reliable background listening.

## Latest Release: `v1.5.4`

Download the signed APK directly from the **[Releases](https://github.com/partofcosmos-site/yuma-omni/releases)** page and install it on Android.

### Recent Highlights
- **v1.5.4 (`vc=28`)** *(rolling out)*: Releases hardware video codecs & buffers on `ON_STOP` to eliminate background `LOW_MEMORY` kills on Android 14–17.
- **v1.5.3 (`vc=27`)**: Fixes YouTube Music search HTTP 400 `INVALID_ARGUMENT` via locale sanitization and clean anonymous fallback; removes infinite shimmer states.
- **v1.5.2 (`vc=26`)**: Eliminates concurrent InnerTube request storms (`Semaphore(1)` + sequential client failover) for instant track startup.

### Side-by-Side Installation
This public release uses its own package ID (`re.muwmix.yumaplayer.omni.debug`) so it installs cleanly side-by-side alongside standard YouTube Music or other players without conflicts.
