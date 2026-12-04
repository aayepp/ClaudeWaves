<div align="center">
  <img src="app/src/main/res/drawable-nodpi/ic_launcher_wave_badge.png" alt="ClaudeWaves Logo" width="108" height="108" />
  <h1>ClaudeWaves</h1>
  <p><strong>Audiophile YouTube Music, Hi-Res Addons &amp; Local Audio Player for Android.</strong><br/>Tactile Liquid Glass, Anime Sakuga 165Hz &amp; Comic Pop themes, Living Water-Droplet Physics, Native C++20/Oboe Bit-Perfect USB &amp; Internal Direct DAC, 3-Band DJ AutoMix, and Spotify-Style Track Share.</p>

  <p>
    <a href="https://github.com/aayepp/ClaudeWaves/releases/latest">
      <img src="https://img.shields.io/github/v/release/aayepp/ClaudeWaves?label=Latest%20Release&style=for-the-badge&color=7C4DFF" alt="Latest Release" />
    </a>
    <a href="https://github.com/aayepp/ClaudeWaves/releases">
      <img src="https://img.shields.io/github/downloads/aayepp/ClaudeWaves/total?label=Downloads&style=for-the-badge&color=00BFA5" alt="Total Downloads" />
    </a>
    <a href="LICENSE">
      <img src="https://img.shields.io/badge/License-GPL%20v3-blue?style=for-the-badge" alt="GPL v3 License" />
    </a>
    <img src="https://img.shields.io/badge/Android-9.0%20%E2%80%93%2017-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 9 to 17" />
    <img src="https://img.shields.io/badge/15%20Languages-Localized-FF6D00?style=for-the-badge" alt="15 Languages Localized" />
  </p>

  <p>
    <a href="https://github.com/aayepp/ClaudeWaves/releases/latest"><strong>Download Latest APK</strong></a>
    &nbsp;•&nbsp;
    <a href="#why-claudewaves-stands-apart"><strong>Why ClaudeWaves</strong></a>
    &nbsp;•&nbsp;
    <a href="#screenshots"><strong>Screenshots</strong></a>
    &nbsp;•&nbsp;
    <a href="#feature-deep-dive"><strong>Features</strong></a>
    &nbsp;•&nbsp;
    <a href="#quick-start"><strong>Quick Start</strong></a>
    &nbsp;•&nbsp;
    <a href="CHANGELOG.md"><strong>Changelog</strong></a>
  </p>
</div>

---

## Why ClaudeWaves Stands Apart

Most Android music clients wrap a basic player around a list of songs. **ClaudeWaves** is engineered natively in Kotlin, Jetpack Compose, and C++20 to combine **hardware-grade audiophile playback**, **tactile physics-driven UI**, **offline-first batch downloads**, and **deep personalization** in one lightweight APK.

| Signature Innovation | What Makes It Different |
| :--- | :--- |
| **Tactile Liquid Glass + Pure Flat Mode** | Real-time Android 12+ backdrop refraction, press-pull jelly wobble, cyan/magenta chromatic caustics, gravity-tilt glare, convex droplet scrubbers, and live Clarity slider across *every* theme — or switch Liquid Glass OFF for crisp, 100% opaque flat colors everywhere. |
| **Living Water-Droplet & Metaball Merge** | Tap a song or swipe to queue and watch a glossy teardrop carrying the upright cover arc smoothly into the rising MiniPlayer metaball crest with 7 crystal splash droplets and a pill-clipped shockwave ripple. |
| **Anime Sakuga (165Hz VFX) & Comic Pop** | Two full bespoke visual engines beyond standard Material: **Anime Sakuga** (Paper &amp; Ink / Midnight Cel, katakana Manga SFX, 165Hz squash/dust/shard reactions) and **Comic Pop** (bold ink, halftone, hard offset shadows with independent accent memory). |
| **Native C++20 / Oboe Audio Engine** | Exclusive **Bit-Perfect USB DAC** output (Android 9+), **Internal Direct Output** (UAPP-style HiRes Direct via Qualcomm `direct_pcm_out` &amp; AAudio Exclusive for phones and Android DAPs up to 384 kHz), live **Signal Path**, **10-band Parametric EQ + AutoEQ**, and real **3-Band Spectral DJ AutoMix**. |
| **Living Now Playing, Credits & Share Studio** | 3-layer **Best-Part Jump**, offline-cached **Animated Album Canvas** visible straight through transparent glass pills, 1-tap **Synced Music Video**, optional **Swipe-Up Below Cover → Song Credits**, word/duet synced lyrics, and **4-Template Spotify-Style Track Share + Instagram Stories Sticker**. |
| **Offline-First & Connected Everywhere** | One-tap **Batch Downloads** for entire playlists &amp; albums, **Customizable 4-Button Home Dock** + hold-slide shortcut, **Listen Together (Jam)** synced rooms, **Android Auto**, Google Cast, Last.fm stats, Discord RPC, Glance widgets, and **15 full languages**. |

---

## Screenshots

<div align="center">
  <table>
    <tr>
      <td align="center"><img src="docs/screenshots/home_dark.jpg" width="240" alt="Home Feed AMOLED Dark"/><br/><sub><strong>Home Feed (AMOLED + Liquid Glass)</strong></sub></td>
      <td align="center"><img src="docs/screenshots/now_playing_dark.jpg" width="240" alt="Now Playing with Best Part and Hi-Res"/><br/><sub><strong>Now Playing · Best Part &amp; Hi-Res</strong></sub></td>
      <td align="center"><img src="docs/screenshots/signal_path_dark.jpg" width="240" alt="Signal Path and Hi-Res Streaming Quality"/><br/><sub><strong>Audio Signal Path &amp; Quality</strong></sub></td>
    </tr>
    <tr>
      <td align="center"><img src="docs/screenshots/home_light.jpg" width="240" alt="Home Feed Light Liquid Glass"/><br/><sub><strong>Home Feed (Light Liquid Glass)</strong></sub></td>
      <td align="center"><img src="docs/screenshots/artist_light.jpg" width="240" alt="Artist Detail Page with Lossless and Atmos badges"/><br/><sub><strong>Artist Page · Lossless &amp; Atmos</strong></sub></td>
      <td align="center"><img src="docs/screenshots/library_light.jpg" width="240" alt="Library, Downloads and Local Music"/><br/><sub><strong>Library, Downloads &amp; Local Music</strong></sub></td>
    </tr>
    <tr>
      <td align="center"><img src="docs/screenshots/comic_home.jpg" width="240" alt="Comic Pop Home Feed"/><br/><sub><strong>Comic Pop Skin (Home Feed)</strong></sub></td>
      <td align="center"><img src="docs/screenshots/comic_lyrics_duet.jpg" width="240" alt="Word-by-Word and Duet Lyrics"/><br/><sub><strong>Word-by-Word &amp; Duet Lyrics</strong></sub></td>
      <td align="center"><img src="docs/screenshots/comic_settings.jpg" width="240" alt="Settings Hub in Comic Pop"/><br/><sub><strong>Settings Hub (Comic Pop)</strong></sub></td>
    </tr>
  </table>
</div>

<details>
<summary><strong>More Screenshots (Word-Sync Lyrics, Light Player, Stats &amp; Comic Pop)</strong></summary>
<br/>
<div align="center">
  <table>
    <tr>
      <td align="center"><img src="docs/screenshots/lyrics_dark.jpg" width="240" alt="Word-Sync Karaoke Lyrics Dark"/><br/><sub><strong>Word-Sync Lyrics (Dark)</strong></sub></td>
      <td align="center"><img src="docs/screenshots/now_playing_light.jpg" width="240" alt="Now Playing Light Theme"/><br/><sub><strong>Now Playing (Light Glass)</strong></sub></td>
      <td align="center"><img src="docs/screenshots/stats_light.jpg" width="240" alt="Listening Statistics"/><br/><sub><strong>Listening Statistics</strong></sub></td>
    </tr>
    <tr>
      <td align="center"><img src="docs/screenshots/comic_now_playing.jpg" width="240" alt="Now Playing Comic Pop"/><br/><sub><strong>Now Playing (Comic Pop)</strong></sub></td>
      <td align="center"><img src="docs/screenshots/comic_library.jpg" width="240" alt="Library Comic Pop"/><br/><sub><strong>Library (Comic Pop)</strong></sub></td>
      <td></td>
    </tr>
  </table>
</div>
</details>

---

## Feature Deep-Dive

### 1. Audiophile C++20 / Oboe Audio Pipeline
- **Bit-Perfect USB DAC Output (Android 9+):** Custom `usbdevfs` exclusive USB audio driver bypasses Android's mixer and sample-rate conversion for unaltered bit-exact playback.
- **Internal Direct Output (Phones &amp; Android DAPs up to 384 kHz):** Bypasses the Android mixer on built-in DACs via 24-bit packed `direct_pcm_out` (`AudioTrack`) and AAudio `EXCLUSIVE` MMAP — ideal for smartphones and Android DAPs with global SRC bypass, backed by a live **Signal Path** readout.
- **True 3-Band Spectral DJ AutoMix:** Lock-free 4th-order Linkwitz-Riley (`120 Hz` &amp; `3.8 kHz`) per-deck crossover in C++ performs tempo-aware sub-bass swaps, phrase-matched blends, and Schroeder echo freeze tails instead of basic volume crossfades.
- **10-Band Parametric EQ &amp; AutoEQ:** Fine-tune frequency, gain, and Q-factor per band or load measured AutoEQ target profiles for thousands of headphones and IEMs.
- **Inline HI-RES / LOSSLESS / ATMOS Badges:** Verified quality pills across lists and players (enabled by default and toggleable in Settings).
- **Custom HTTP Audio Addons &amp; Modern Android Native Libs:** Connect self-hosted or community HTTP audio addons alongside YouTube Music and local audio, packaged with **16 KB page-aligned** native libraries for Android 15–17.

### 2. Signature Themes, Liquid Physics &amp; 90–165Hz Smoothness
- **Liquid Glass Optical Engine (All Themes):** Android 12+ real-time backdrop blur, adaptive light/dark ink, press-pull stretch with cyan/magenta caustic rims, elastic bottom sheets with stretching drag handles, floating card spring bloom, droplet seekbar lenses, and a live **Glass Clarity** slider across every theme.
- **True Flat Solid Mode When Glass Is OFF:** Turning Liquid Glass off removes all translucency, press ripples, and specular rims across every theme, button, card, dialog, sheet, and player control for crisp opaque solid surfaces.
- **Living Water-Droplet &amp; Metaball Merge:** Tapping any playable row or swiping to queue launches the song cover inside a shimmering capillary-oscillating water globule that melts seamlessly into the MiniPlayer.
- **Anime Sakuga &amp; Comic Pop Skins:** Switch anytime between **Anime Sakuga** (Paper &amp; Ink / Midnight Cel, katakana Manga SFX, 165Hz squash/dust/shard VFX, caret typing dust), **Comic Pop** (Light &amp; Dark bold-ink halftone panels with remembered custom accents), true `#000000` AMOLED, wallpaper Dynamic Colour, and MiniPlayer Background mode (**Default** vs **Match Song**).
- **Android 15+ High Refresh Rate Lock &amp; Smart Tier Scaling:** Locks 90/120/144/165Hz panels on Android 15+, pauses background pixel readbacks during flings, and automatically scales down heavy GPU passes on entry-level devices for zero stutter.

### 3. Living Now Playing, Song Credits &amp; Share Studio
- **3-Layer Best-Part Detection:** Jumps straight to the chorus, beat drop, or viral bridge by combining YouTube watch heatmaps (audio + duration-matched official MVs), chapter markers (`Chorus`, `Reff`, `Drop`, `サビ`, `후렴`, `副歌`), multi-section fuzzy/CJK lyric chorus analysis, and on-device RMS energy scanning for instrumentals &amp; local files.
- **Swipe-Up Song Details &amp; Credits:** Optional toggle in **Settings → Appearance** lets you swipe up from below the cover art on Now Playing to reveal rich **Song Credits** (artist, composer, writer/lyricist, producer, and studio credits) parsed from YouTube Music and local audio metadata, while keeping Queue swipe-up when toggled off.
- **Spotify-Style Track Share &amp; 1-Tap Instagram Stories:** Swipe across 4 card templates (**Spotify Classic**, **Liquid Glass**, **Vinyl Disc**, **Polaroid/Matte**) with adaptive cover palettes, optional quality badges, `9:16` / `4:5` export, gallery save, link copy, and 1-tap Instagram Stories native sticker sharing.
- **Offline Animated Canvas &amp; Synced Music Video:** Motion album covers cache locally after first play so Canvas stays alive offline and shines cleanly through transparent glass pills; swap to synced Music Video in one tap without losing playback position.
- **Word-by-Word &amp; Duet Lyrics:** Karaoke sweep lyrics, overlapping duet vocal focus, instant next-track preloading, offline caching, per-track timing offset, translation &amp; romanization, and shareable lyric posters.

### 4. Offline Power, Custom Gestures &amp; Connected Ecosystem
- **One-Tap Batch Downloads &amp; Local Music Hub:** Download all tracks at once from Saved playlists, YouTube Music playlists, Feed playlists, and Album pages with live batch progress, cancel/retry controls, and full local storage management.
- **Customizable Home Dock &amp; Gestures:** Long-press the bottom navigation bar to customize and reorder up to 4 tabs/shortcuts; press-and-hold the collapsed **Home Pill** to expand &amp; slide straight to your favorite shortcut; scrub the bottom dock, pull up the MiniPlayer with a flying artwork morph, swipe rows to queue, and reorder Home Feed shelves.
- **Tips &amp; Tricks Hub + 8-Step Setup:** Interactive onboarding wizard and a 23-tip discovery hub in **Settings** covering every hidden gesture and audiophile control.
- **Connected Everywhere:** YouTube Music &amp; Spotify playlist import, Last.fm scrobbling &amp; stats, **Listen Together (Jam)** synced rooms, **Discord Rich Presence**, **Google Cast**, **Android Auto**, **Glance** home-screen widgets, automatic **Daily Top Charts** refresh, one-tap crash recovery reporting, screenshot-ready **Feedback &amp; Suggestions**, hourly in-app updates, and **15 supported languages**.

---

## Quick Start

1. Download **`ClaudeWaves.apk`** from [**Latest Releases**](https://github.com/aayepp/ClaudeWaves/releases/latest) (universal `arm64-v8a` &amp; `armeabi-v7a`, **Android 9.0 – 17**).
2. Install the APK (allow *Install unknown apps* if Android prompts).
3. Follow the optional 8-step setup wizard — sign in to YouTube Music for personalised shelves, pick **Liquid Glass**, **Anime Sakuga**, **Comic Pop**, or **Flat**, and optionally link a Hi-Res addon.
4. Stay up to date directly inside the app via **Settings → About → Check for Updates**.

### Verify APK Integrity
Every official release includes `SHA256SUMS.txt` alongside `ClaudeWaves.apk`, signed by the official release certificate (`SHA-256` fingerprint verified automatically in CI before publishing).

---

## FAQ

<details>
<summary><strong>Does ClaudeWaves require a YouTube Music or Spotify account?</strong></summary>
<p>No. You can stream, search, browse charts, and play local device audio without signing in. Signing in to YouTube Music unlocks your personalised Home feed, liked songs, and playlists; Spotify linking is optional for playlist import and Canvas covers.</p>
</details>

<details>
<summary><strong>Can I use Pure Flat themes without transparency or glass animations, or run smoothly on budget devices?</strong></summary>
<p>Yes. Turning off <strong>Liquid Glass</strong> in <strong>Settings → Appearance</strong> switches every theme, button, card, dialog, and control bar to 100% opaque flat surfaces with zero glass ripples or blur. On entry-level / low-RAM devices, ClaudeWaves also automatically dials down heavy offscreen shaders and thumbnail allocations while preserving smooth 90–165Hz frame pacing.</p>
</details>

<details>
<summary><strong>Does ClaudeWaves support Android Auto and Android DAPs (internal DAC SRC bypass)?</strong></summary>
<p>Yes. ClaudeWaves includes full <strong>Android Auto</strong> media browsing/search/queue/downloads support (for sideloaded APKs, enable <em>Unknown sources</em> in Android Auto Developer Settings). For audiophile DAPs and phones, enable <strong>Settings → Audio → Internal Direct</strong> (24-bit <code>direct_pcm_out</code> / AAudio Exclusive up to 384 kHz) or <strong>USB Exclusive</strong> for external USB DACs.</p>
</details>

<details>
<summary><strong>How do custom HTTP audio addons work?</strong></summary>
<p>Open <strong>Settings → Addons</strong> to connect any self-hosted or community third-party HTTP addon server that implements the addon protocol. Third-party sites listed under <em>Addon websites</em> are independent community links and can be edited or removed anytime.</p>
</details>

<details>
<summary><strong>How do I report a bug or request a feature?</strong></summary>
<p>Open <strong>Settings → Feedback &amp; Suggestions</strong> inside the app — you can submit bugs (with affected area chips, steps to reproduce, up to 5 screenshots, and opt-in sanitized diagnostics) or feature requests directly from one place. If an unexpected crash ever occurs, the next launch also offers a one-tap pre-filled report prompt.</p>
</details>

---

## Disclaimer

ClaudeWaves is an independent open-source project and is **not affiliated with, endorsed by, or sponsored by** YouTube, Google, Spotify, Apple, or any third-party addon provider. ClaudeWaves does not host, store, or distribute any media streams or third-party servers. Users are solely responsible for complying with applicable laws and the terms of service of any external services or addons they choose to connect.

---

## License (GNU GPL v3)

ClaudeWaves (`com.claudewaves.app`) is free and open-source software licensed under the **GNU General Public License v3.0**. See [LICENSE](LICENSE) and [NOTICE](NOTICE) for full details.
