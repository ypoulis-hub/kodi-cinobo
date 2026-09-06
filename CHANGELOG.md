# Changelog

All notable changes to **Cinobo for Kodi** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.2] – 2026-09-06

### Fixed
- **Nothing played — Widevine license refused (HTTP 403).** Google revokes old Widevine CDMs, and Kodi's copy is not updated by itself; once the installed CDM (4.10.2934) was revoked every license request failed with Magine's generic `LicenseError`, on Windows and LibreELEC alike. The add-on now runs **InputStream Helper** before playback, which installs the Widevine CDM on first use and offers updates when a newer CDM is available (`script.module.inputstreamhelper` is now a declared dependency).
- The "inputstream.adaptive missing" message now also covers a missing/outdated Widevine CDM and points to InputStream Helper.

### Notes
- If playback still fails with a license error after updating, open **InputStream Helper → (Re)install Widevine CDM** from its add-on settings, or copy the current `widevinecdm.dll` from Chrome/Edge into Kodi's `cdm` folder on Windows.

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
