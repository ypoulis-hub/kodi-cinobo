# Cinobo for Kodi

**Unofficial Cinobo add-on for Kodi.**

[![GitHub release](https://img.shields.io/github/v/release/ypoulis-hub/kodi-cinobo?label=latest%20release)](https://github.com/ypoulis-hub/kodi-cinobo/releases/latest)
[![Kodi](https://img.shields.io/badge/Kodi-21%20Omega-blue)](https://kodi.tv/)
[![License](https://img.shields.io/github/license/ypoulis-hub/kodi-cinobo)](LICENSE)
[![GitHub downloads](https://img.shields.io/github/downloads/ypoulis-hub/kodi-cinobo/total)](https://github.com/ypoulis-hub/kodi-cinobo/releases)
[![GitHub stars](https://img.shields.io/github/stars/ypoulis-hub/kodi-cinobo)](https://github.com/ypoulis-hub/kodi-cinobo/stargazers)
[![Issues](https://img.shields.io/github/issues/ypoulis-hub/kodi-cinobo)](https://github.com/ypoulis-hub/kodi-cinobo/issues)

Cinobo for Kodi is an unofficial Kodi add-on that lets [Cinobo](https://cinobo.com) subscribers browse and watch the Cinobo catalogue of arthouse and independent cinema directly inside Kodi. It is also known as a Cinobo Kodi add-on, Cinobo Kodi plugin, or `plugin.video.cinobo`.

[![Donate with PayPal](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://paypal.me/ypoulis)

---

## Features

- Browse the Cinobo home rows, curated **Collections** and director **Filmographies**
- **Search** the full Cinobo catalogue (Greek and English titles)
- **My List** — add or remove titles from your watchlist via the context menu
- **Continue Watching** — resume films from where you left off
- Login with your existing **Cinobo** account (email and password)
- Adaptive streaming via `inputstream.adaptive` — DASH with **Widevine** DRM
- Up to 1080p video, with **Dolby Digital (AC-3) 5.1** audio where the title provides it
- Greek subtitles (embedded in the stream)
- Works on a TV-friendly Kodi interface (Estuary and other skins)

## Installation

### Recommended — via the YPoulis Kodi Repository (auto-updates)

Install the repository once and Kodi will keep this add-on up to date automatically.

1. Download **`repository.ypoulis-1.0.0.zip`** from [the repository's releases](https://github.com/ypoulis-hub/kodi-repo/releases/latest) (or [direct link](https://ypoulis-hub.github.io/kodi-repo/zips/repository.ypoulis/repository.ypoulis-1.0.0.zip)).
2. In Kodi → **Settings → Add-ons → Install from zip file** → select the downloaded ZIP.
3. Then **Install from repository → YPoulis Kodi Repository → Video add-ons → Cinobo**.
4. Enter your Cinobo email and password in the add-on settings (see below).

Full instructions and one-click landing page: [ypoulis-hub.github.io/kodi-repo](https://ypoulis-hub.github.io/kodi-repo/).

### Alternative — install the ZIP manually

1. Download the latest **`plugin.video.cinobo-x.y.z.zip`** from the [Releases page](https://github.com/ypoulis-hub/kodi-cinobo/releases/latest).
2. In Kodi → **Settings → Add-ons → Install from zip file** → select the downloaded ZIP.
3. Open the add-on once it appears under **Video add-ons**.
4. Enter your Cinobo email and password in the add-on settings (see below).

> Manual installs do not auto-update — you'll need to repeat the steps above each release. Use the repository path if you want hands-off updates.

## Requirements

- Kodi 21 (Omega) or later
- An active **Cinobo** subscription
- A Greek IP address — Cinobo playback is geo-restricted to Greece (a VPN with a non-Greek exit will be blocked)
- `inputstream.adaptive` (bundled with most Kodi builds)
- A Widevine CDM for DRM playback — installed automatically by `script.module.inputstreamhelper` on first play
- `script.module.requests` (resolved from the official Kodi repository)

## Authentication / Login

The add-on logs in directly with your Cinobo account — no cookies or browser steps required.

1. Open **Add-on Settings → Λογαριασμός / Account**.
2. Enter your Cinobo **Email** and **Password** (the same ones you use on cinobo.com).
3. Start browsing — the add-on signs in automatically and stores the session token locally.

Your password is stored only in Kodi's local add-on settings on your device and is sent only to Cinobo's own login endpoint.

## Supported Kodi versions

- **Kodi 21 Omega** — primary target, regularly tested
- Kodi 20 Nexus may work but is not officially supported

## Supported platforms

- Windows 10 / 11
- LibreELEC (tested on Kodi 21)
- Other Linux desktops running Kodi
- macOS (untested but should work)

## Known limitations

- Playback is geo-restricted to Greece by Cinobo; it cannot be bypassed with a client-set header
- Some older / restored titles ship stereo audio only (no 5.1)
- Series support is basic (episode listing); the focus is the film catalogue

## FAQ

**Is this an official Cinobo add-on?**
No. This is an unofficial Kodi add-on. It is not affiliated with, endorsed by or sponsored by Cinobo.

**Do I need a Cinobo subscription?**
Yes — playback requires an active Cinobo subscription tied to the account you log in with.

**Does it support Greek subtitles?**
Yes — Greek subtitles are embedded in the stream and selectable from Kodi's subtitle menu during playback.

**Does it do surround sound?**
Where a title provides it, the add-on can play **Dolby Digital (AC-3) 5.1**. Enable passthrough and set your channel count in Kodi's audio settings.

**Does it work on Kodi 21 Omega?**
Yes — Kodi 21 Omega is the primary target.

**Does it work on LibreELEC?**
Yes — it is regularly tested on LibreELEC running Kodi 21.

## Troubleshooting

| Problem | Likely cause / fix |
|---|---|
| Login failed | Wrong email or password. Confirm they work on cinobo.com, then re-enter them in the settings. |
| "Not available in your region" | You are not on a Greek IP (or a VPN/proxy is active). Cinobo playback is geo-locked to Greece. |
| Video does not start / DRM error | Widevine CDM missing **or outdated** (Google revokes old CDMs; `kodi.log` then shows `License server returned failure (HTTP error 403)`). Since v0.1.2 the add-on runs InputStream Helper before playback; if it still fails, open **InputStream Helper → (Re)install Widevine CDM** in its settings, or on Windows copy the current `widevinecdm.dll` + `manifest.json` from Chrome/Edge's `WidevineCdm` folder into `%APPDATA%\Kodi\cdm\`. |
| Settings dialog is empty | Update to 0.1.1 or later. |
| No 5.1 audio | Enable passthrough and set the channel count in **Settings → System → Audio**; some titles are stereo-only. |
| Stream unavailable | The Cinobo/Magine backend may be temporarily down, or the title has left the catalogue. Retry later. |

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Support

- Open a [GitHub issue](https://github.com/ypoulis-hub/kodi-cinobo/issues).
- Use [GitHub Discussions](https://github.com/ypoulis-hub/kodi-cinobo/discussions) for questions, ideas or feedback.

If you find this add-on useful, you can support development with a one-time donation:

[![Donate with PayPal](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://paypal.me/ypoulis)

## Disclaimer

This is an unofficial add-on and is **not** affiliated with, endorsed by or sponsored by Cinobo. A valid **Cinobo** subscription is required for playback. All content is provided by Cinobo; this add-on only presents it inside Kodi for paying subscribers.

## License

[MIT](LICENSE)
