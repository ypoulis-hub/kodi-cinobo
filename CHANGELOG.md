# Changelog

All notable changes to **Cinobo for Kodi** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.1] – 2026-07-05

### Fixed
- Settings dialog rendered empty on LibreELEC / some skins — rewrote `resources/settings.xml` in the classic Kodi settings format so the **Account** (email / password) and **Playback** options display correctly.

## [0.1.0] – 2026-07-05

### Added
- First release of the Cinobo add-on for Kodi.
- Browse the home rows, curated **Collections** and **Filmographies**.
- **Search** the full Cinobo catalogue.
- **My List** (watchlist) with add/remove from the context menu.
- **Continue Watching** with resume from your last position.
- Email / password login (authenticates directly against the Cinobo/Magine backend).
- DASH playback with **Widevine** DRM via `inputstream.adaptive`, up to 1080p.
- Greek subtitles (embedded in the stream); Dolby Digital (AC-3) 5.1 audio where the title provides it.
