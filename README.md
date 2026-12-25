# Yuma Omni

Public APK releases for Yuma Omni, a lightweight Android YouTube Music and media player.

## Download
Get the latest signed APK from [Releases](https://github.com/partofcosmos-site/yuma-omni/releases).

## Recent changes
- **v1.5.4 (`vc=28`)**: Releases hardware video codecs and buffers on `ON_STOP` to stop Android 14-17 from killing playback in the background for low memory.
- **v1.5.3 (`vc=27`)**: Fixes HTTP 400 `INVALID_ARGUMENT` search errors with locale cleanup and anonymous fallback; removes stuck loading shimmers.
- **v1.5.2 (`vc=26`)**: Serializes InnerTube requests (`Semaphore(1)`) with sequential failover so tracks start faster.

## Side-by-side install
Uses package ID `re.muwmix.yumaplayer.omni.debug`, so you can install it alongside regular YouTube Music or other players without conflicts.
