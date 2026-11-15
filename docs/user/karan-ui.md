# Karan UI build

Private derivative of T3 Code v0.1.7 (`322f6544`). This patch does not change provider authentication, agent permissions, Connect, notification delivery, or the native iOS app.

## UI controls

- **Settings > Threads > Usage limits > Show usage as**: choose remaining (default) or used. Labels, bar fill, pace markers and reset previews change together. This is the provider's reported usage, not a separate billing meter.
- **Settings > Appearance > Background image**: enable it, choose a local JPEG/PNG/WebP image, and adjust fade. Images are normalized and stored in this browser's local IndexedDB. The image bytes do not sync to another device; select the image again there. With an image showing, solid surfaces keep text readable and the glass-opacity slider is disabled. Remove deletes the local stored image.
- **Settings > Appearance > Thread details**: choose individual items. Right-clicking the details card opens the same control. This already exists in upstream v0.1.7 and is preserved unchanged, rather than adding an older duplicate section-hiding implementation.

## Provenance

The usage-display and background-image changes were adapted from Abhay Mettu's MIT-licensed branches, retaining v0.1.7's newer effort display, provider accent colors, typography preferences and details controls:

- Repository: https://github.com/abhaymettu/t3code
- Usage source: `up/usage-display`, tip `cf11115cabb87987aa4c82e111966fe56c8e22df`
- Background source: `up/background-image-v3`, tip `c5a1e1f2ad136e4d2e65d644b8a58b8d3b181687`

The original T3 Tools MIT license and third-party notices are retained. This is a standalone private repository, not a GitHub-network fork.

## Installation and updates

Building is not installation. The working official application and service must remain untouched until installation is separately approved.

A locally built macOS package is not signed or notarized with T3 Tools' Apple identity. It should not be assumed to inherit official Gatekeeper trust, passkey entitlements or release signatures. Test those separately before replacing an official installation.

No official update feed should be embedded in this derivative: an official automatic update would discard the UI patch. A private repository alone is not an authenticated update service. Keep automatic updates unavailable unless a deliberately configured and tested private release channel is added later. For now, updates mean rebasing this small patch onto a selected upstream release, running tests, building again, and approving the new installation. These UI changes affect desktop/web only; the native iOS client remains its official build.
