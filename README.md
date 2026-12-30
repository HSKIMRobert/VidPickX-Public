# VidPickX 3.0.0

![VidPickX](docs/brand/logo.svg)

[한국어](README_KO.md) · [Setup](SETUP.md) · [Privacy](PRIVACY.md) · [Security](SECURITY.md)

VidPickX is a Chromium Manifest V3 extension that detects supported media on a page and saves it locally. No VidPickX account or cloud service is required.

[**Download Browser-only 3.0.0 from GitHub Releases**](https://github.com/HSKIMRobert/VidPickX-Public/releases)

Download `VidPickX-3.0.0-Browser.zip` and verify the published SHA-256.

## Features

- Save supported direct MP4/WebM, images, completed HLS streams and supported BAND content.
- Find media by video title, use suggested filenames and select the available quality.
- Choose a local folder (when the browser supports it) or browser Downloads. Track progress, cancel jobs and handle filename conflicts without automatically overwriting existing files.
- Use English or Korean and grant only the site permissions needed. All-site access is optional.
- Media whose page association cannot be established remains individually selectable; it is excluded from automatic bulk selection.

## Editions

| | Browser-only | Full (Windows x64) |
|---|---|---|
| Availability | First public edition, 3.0.0 | Planned for a separate later release |
| Supported media saving | Browser capabilities | Browser capabilities plus supported Native processing |
| Runtime | No Native Host, Python, Node or FFmpeg required | Local Native Runtime for additional supported features, including YouTube quality selection and video/audio pairing and merging |

Quality options group offered formats by actual resolution. When available at the same resolution, H.264 is preferred; advanced options retain codec and FPS choices. Native features belong to the later Full Edition and are not available in Browser-only.

## Installation and browser support

The extension requires Chrome 116 or later (manifest minimum); actual acceptance was performed in Chrome 159 on Windows. Other Chromium browsers may behave differently. Some Brave configurations do not support direct folder selection; use browser Downloads in that case.

Extract the ZIP to a permanent folder, open `chrome://extensions`, enable Developer mode and load the folder containing `manifest.json`. See [Setup](SETUP.md) for details. There is no Chrome Web Store listing.

Use only content you have permission to save. DRM, bypassing access controls and unsupported live/streaming formats are outside scope. Site availability is not guaranteed.

## License, privacy and security

Copyright © 2026 Haksoo Kim, for VidPickX-owned materials. VidPickX is proprietary freeware, not open-source software. Under the VidPickX Freeware License v1.0, personal, educational and internal company use and personal source modification for one's own use are permitted upon activation. Prior authorization is required for redistribution of proprietary original or modified copies; commercial resale, competitive repackaging and unauthorized brand use are prohibited, subject to law and separate licenses. Future paid versions may be offered. Third-party licenses remain unchanged.

See [License](LICENSE), [scope](LICENSE_SCOPE.md), [third-party notices](THIRD_PARTY_NOTICES.md), [name/logo policy](TRADEMARK.md), [Privacy](PRIVACY.md) and [Security](SECURITY.md). The public repository provides user documentation, brand and language resources, not private development history or implementation source. Installable archives contain inspectable implementation files.
