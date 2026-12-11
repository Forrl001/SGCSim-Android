# SGCSim Android (recreation prototype)

An original Android implementation inspired by the supplied SGCSim v5.1.0 installer. The supplied ZIP contained only a Windows MSI and setup executable, not the original source project/assets, so this is a clean-room recreation rather than a direct port.

## Current prototype features
- Full-screen landscape Android shell (WebView hosting local game UI)
- Animated Stargate ring and 7 moving/locking chevrons
- Touch DHD-style symbol pad and address entry
- Gate activation, wormhole visual and disconnect sequence
- Synthesized interface/chevron audio using Web Audio
- No network permission or external runtime dependencies

## Build APK
Open this project in Android Studio (Giraffe or newer) and build `app` > `assembleDebug`, or push to GitHub and run the **Build SGCSim Android APK** workflow. The workflow uploads `app-debug.apk` as an artifact.

## Important
This is an early playable foundation. Exact SGCSim v5.1.0 feature parity and authentic original audio/assets cannot be claimed because those were not included in the supplied installer ZIP. The sound effects here are synthesized placeholders. Replace package/application branding and add original/licensed assets only where permitted.