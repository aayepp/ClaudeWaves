# Changelog

## [1.0.75] - 2026-12-03

### Fixed
- **Smoother Now Playing opening:** stabilized MiniPlayer snackbar clearance so expanding Now Playing from the MiniPlayer no longer triggers full-tree CompositionLocal recomposition stalls on lower-RAM devices.
- **Lower idle background CPU usage:** suspended the playback detector and Home listen ticker cleanly whenever playback is idle or paused.
- **Lossless addon reliability:** added a fast retry for transient addon search errors (HTTP 5xx / timeouts) and a 5-minute cooldown for failing manifest probes to reduce unexpected fallback to lower-bitrate streams.

## [1.0.74] - 2026-12-03

### Fixed
- **Navigation dock crash fix:** prevented an `IndexOutOfBoundsException` when tapping or minimizing Now Playing while custom dock tabs update.
- **ANR diagnostics accuracy:** filtered false-positive main-thread stall reports triggered when the Android looper is resting idle (`MessageQueue.nativePollOnce`).

## [1.0.73] - 2026-12-01

### Fixed
- **Sleep timer reliability & quick controls:** fixed custom sleep timer duration input and active timer updates, persisted the draggable timer pill safely, added accurate end-of-track and remaining-time countdown feedback across all 15 languages, and synced timer actions from track menus.
- **Now Playing romanized lyrics preview:** wired the **Romanized lyrics only** setting into the inline Now Playing lyrics preview across album sleeve, full-bleed artwork, and landscape layouts.

## [1.0.72] - 2026-12-01

### Added
- **Romanized lyrics only (with word sync):** added a **Romanized lyrics only** toggle in Settings › Appearance and the Lyrics options menu to hide non-Latin original text (Japanese, Korean, Chinese, etc.) and display romanized lyrics as the main text while preserving word-by-word karaoke timing.
- **Android Auto live lyrics:** added an opt-in **Android Auto live lyrics** toggle in Settings › Appearance to display live synced lyric lines in the Android Auto Now Playing subtitle while playing, localized across all 15 languages.

### Fixed
- **Now Playing "Best part" pill layout:** moved the **Best part** pill into a clean stacked layout above the seek bar across all themes (Liquid Glass, Comic Pop, and flat light/dark/AMOLED) so it no longer collides with the seek bar thumb.
- **Lower background CPU & smoother entry-level device launch:** gated heavy startup warmup, download storage scans, and background sync behind foreground visibility, staggered startup work further on low-tier devices, suspended the idle player ticker and signed-out Discord heartbeat, and slowed background ANR watchdog polling to prevent excessive background CPU kills and launch stalls.

## [1.0.71] - 2026-11-30

### Added
- **Automatic Spotify & YouTube Music playlist sync on launch:** linked Spotify playlists and connected YouTube Music playlists automatically refresh on app launch and foreground resume, with manual sync buttons in the Playlists header, Playlist Detail menu, and Settings.
- **Mirrored playlist deletions (two-way & toggleable):** removing a track on Spotify or YouTube Music automatically mirrors into ClaudeWaves, and deleting a track from a linked playlist in ClaudeWaves mirrors back to YouTube Music and (best-effort) owned Spotify playlists; includes a **Mirror playlist deletions** toggle in Settings to keep local songs instead.
- **Readme & feature showcase refresh:** updated repository overview covering Tactile Liquid Glass vs Flat Solid mode, audiophile DAC/AutoMix pipelines, interactive Track Share cards, Batch Downloads, swipe-up credits, and Android Auto.

### Changed
- **Zero-jank UI, navigation & scrolling smoothness:** reduced root theme invalidations, isolated high-frequency overlay collectors into leaf composables, bypassed extra full-width edge blur offscreen passes, paused heavy shader refraction and backdrop contrast readbacks during scroll flings, offloaded pixel luminance math to background workers, and tuned adaptive rendering across flagship 120–165Hz and entry/mid-tier devices.

## [1.0.70] - 2026-11-30

### Added
- **Batch downloads for playlists & albums:** download all tracks at once from Saved playlists, YouTube Music playlists, Feed playlists, and Album detail screens with live batch progress, cancel/retry controls, and full localization across all 15 languages.
- **Swipe-up Song Details & Credits on Now Playing:** added an optional ON/OFF toggle in Settings › Appearance to swipe up from below the cover art on Now Playing to inspect song credits (artist, composer, writer/lyricist, producer, studio credits) fetched from YouTube Music and local audio tags while keeping Queue swipe-up as the default when off.

### Changed
- **True flat themes when Liquid Glass is disabled & full glass mode when enabled:** disabled all glass press ripples, translucency, and specular rims across buttons, cards, sheets, dialogs, controls, and bars whenever Liquid Glass is off so every theme renders clean opaque flat colors; enabled Liquid Glass transparency and intensity controls consistently across all themes (including Comic Pop and Anime Sakuga) when turned on.

### Fixed
- **Foreground service start & playback stability:** always satisfied Android's foreground service promotion token when starting playback from widgets, search, or background paths and guarded recycled notification bitmaps.
- **Faster launch, smoother lists & localization resource fix:** reduced Inter variable font cache thrashing on startup, switched YouTube channel/playlist picker lists to stable item-backed keys, and fixed an unescaped apostrophe in the French translation.

## [1.0.69] - 2026-11-30

### Added
- **Batch downloads for playlists & albums:** download all tracks at once from Saved playlists, YouTube Music playlists, Feed playlists, and Album detail screens with live batch progress, cancel/retry controls, and full localization across all 15 languages.
- **Swipe-up Song Details & Credits on Now Playing:** added an optional ON/OFF toggle in Settings › Appearance to swipe up from below the cover art on Now Playing to inspect song credits (artist, composer, writer/lyricist, producer, studio credits) fetched from YouTube Music and local audio tags while keeping Queue swipe-up as the default when off.

### Changed
- **True flat themes when Liquid Glass is disabled & full glass mode when enabled:** disabled all glass press ripples, translucency, and specular rims across buttons, cards, sheets, dialogs, controls, and bars whenever Liquid Glass is off so every theme renders clean opaque flat colors; enabled Liquid Glass transparency and intensity controls consistently across all themes (including Comic Pop and Anime Sakuga) when turned on.

### Fixed
- **Foreground service start & playback stability:** always satisfied Android's foreground service promotion token when starting playback from widgets, search, or background paths and guarded recycled notification bitmaps.
- **Faster launch & smoother lists on entry-level devices:** reduced Inter variable font cache thrashing on startup and switched YouTube channel/playlist picker lists to stable item-backed keys to prevent index crashes during concurrent updates.

## [1.0.68] - 2026-11-30

### Fixed
- **USB DAC playback freezes (ANRs):** moved USB DAC sample-rate probing, exclusive teardown, and hardware volume transfers off the main UI thread so opening/minimizing Now Playing or switching tracks never stalls the app for 5+ seconds.
- **Playlist file import out-of-memory crashes:** bounded CSV/M3U/TXT import size (8 MB max), rejected binary files early, limited delimiter sampling to 8 rows instead of re-parsing the whole file, and capped per-field buffer length to prevent 512 MB heap OOMs.
- **Native crash diagnostics completeness:** included decoded native crash signals, thread names, and stack frames from system tombstones in structured crash reports.

## [1.0.67] - 2026-11-30

### Added
- **Spotify-style Track Share & Instagram Stories sticker:** swipe across 4 share card templates (Spotify Classic, Liquid Glass, Vinyl Disc, Polaroid/Matte) with adaptive cover themes, optional HI-RES/LOSSLESS/ATMOS quality pill, localized `"Played on ClaudeWaves"` branding, 1-tap Instagram Stories native sticker sharing, `9:16` / `4:5` image export, gallery save, and quick link copy from Now Playing and track menus.
- **Tips & Tricks Hub & upgraded tutorial:** added a localized 23-tip discovery hub in Settings covering hidden gestures, Home layout customization, audiophile audio tools, and social features, expanded the startup tutorial, and added dismissible one-time discovery hints on Home and Now Playing.
- **MiniPlayer Background option:** added a Settings › Appearance selector to switch the floating MiniPlayer between neutral Default background (matching the Home dock) and Match Song adaptive cover colors.
- **Daily Home Top Charts refresh:** added automatic daily calendar-rollover and 24-hour background refresh so Home Top Charts stay up to date with the latest rankings.

### Changed
- **Lossless badges enabled by default:** inline HI-RES / LOSSLESS / ATMOS list badges now auto-enable on fresh installs and upgrades while respecting later opt-outs.
- **Neon Liquid Glass announcements:** refreshed in-app announcement tickers, popups, and notification tints with color-coded styles across themes.
- **Cleaner Settings Links & Support:** removed the duplicate GitHub bug report row in favor of the unified Feedback & Suggestions form.

## [1.0.66] - 2026-11-29

### Changed
- **Internal maintenance:** routine stability and navigation refinements.

## [1.0.65] - 2026-11-29

### Fixed
- **High refresh rate (90/120/144 Hz) locking on Android 15+:** disabled Android 15+ adaptive power-saving frame throttling when high refresh rate or Auto is selected, enabled touch frame-rate boost, voted the exact panel rate on both the window and Compose view, and filtered Settings refresh-rate choices to the active screen resolution.
- **Scroll stutter & 60–90 Hz pacing drops:** paused GPU pixel readbacks (`BackdropContrastCoordinator`), optical lens refraction, and gravity tilt sensor updates during active scrolling and flings, reduced tilt polling to batched 20 Hz, and tightened touch slop for snappier scroll starts.
- **Accurate crash detection & structured bug reports:** filtered stale pre-update exit reasons, prevented empty system crash stubs from hiding real exception stack traces, and automatically included a concise recent user-action trail and root-cause summary in crash reports.

### Changed
- **Lower scroll-frame GPU & CPU overhead across all devices:** skipped hidden offscreen navigation rail captures and idle lens shaders until touched, lightened header/edge glass blur passes, eliminated scroll-time recompositions in lossless badge probing, and bypassed redundant offscreen layers on entry-level devices.

## [1.0.64] - 2026-11-29

### Fixed
- **Seekbar & volume scrub crash:** fixed an inverted range calculation on the droplet meniscus highlight that crashed when first touching or dragging the Now Playing progress bar or volume slider in Liquid Glass mode, and guarded optical lens bounds checks cleanly.

### Changed
- **Visible elastic sheets & floating menu bloom:** separated sheet glass rims and stretching handles from compositor window-blur availability, strengthened pull/detach elasticity, added staggered spring bloom and subtle specular rims to track menu cards, and synced animation timing after sheet entry.
- **Smoothness across all tiers (including entry-level devices):** eliminated duplicate Search backdrop layer captures so Search shares a single backdrop pass, and bypassed per-frame scrubber velocity math, elastic stretch, and floating rim overlays on low-tier devices.

## [1.0.63] - 2026-11-29

### Added
- **True Liquid Glass tactile & optical animations:**
  - **Global press-pull & chromatic caustics:** interactive glass buttons and pills now stretch softly along your finger pull direction with velocity-driven jelly rebound and directional cyan/magenta rim dispersion.
  - **Scrubber optical glass lens:** dragging track seekbars or volume sliders morphs the thumb into a velocity-stretching convex optical droplet with a floating glass timestamp/percentage bubble.
  - **Search pill & MiniPlayer liquid morph:** tapping the dock Search button stretches fluidly into the expanding Search bar with a traveling specular highlight, and MiniPlayer-to-FullPlayer expansion preserves curved liquid tension with a prismatic perimeter rim.
  - **Elastic bottom sheets & floating menus:** pulling glass bottom sheets flexes sheet tension and stretches the glass drag handle, while long-press track previews and action stacks bloom smoothly into view.

### Fixed
- **Background WebView startup ANR prevention:** removed background BotGuard WebView prewarming on cold launches, deferred UI-thread Chromium startup tasks until foreground interaction, prioritized token-free playback clients while cold, and scoped ANR watchdog reporting to active foreground sessions.

## [1.0.62] - 2026-11-28

### Fixed
- **WebView startup ANRs (5s UI freezes):** initialized Chromium WebView components off the main thread via AndroidX WebKit (`WebViewCompat.startUpWebView`) before BotGuard token generation or account sign-in pages mount, and decoupled headless WebView prewarming from cold app launch.
- **BotGuard bootstrap resilience & ANR deduplication:** allowed short PoToken resolve timeouts without tearing down active WebView bootstraps, and ensured ANR watchdog reports wait for main-thread recovery before re-arming.

## [1.0.61] - 2026-11-28

### Changed
- **UI smoothness & budget-device optimization:** eliminated redundant recompositions on Home/MiniPlayer/Playback chrome, replaced 28 parallel theme color animators with a single shared animator, tuned Coil thumbnail memory usage (`RGB_565` & `224px` cap), and automatically scaled down heavy shaders/glass effects on low-RAM and entry-tier devices.

### Fixed
- **AutoMix & Crossfade reliability:** fixed AutoMix DSP band resets between consecutive transitions, preserved repeat mode and playback speed across deck swaps, prevented standby resets during active blends or A-B loops, and stopped seek actions from cancelling preloaded next tracks.
- **Post-crash prompt accuracy:** suppressed false unexpected-shutdown prompts caused by normal OS background kills or clean task removals so only genuine crashes and ANRs trigger bug report prompts.
- **15-locale localization:** defaulted remaining dock editor, shortcut, broadcast, and AutoMix/Crossfade audio settings labels to English and translated them across all 15 supported languages.

## [1.0.60] - 2026-11-28

### Added
- **One-tap post-crash bug reporting:** if ClaudeWaves closes unexpectedly, the next launch offers a single non-intrusive prompt to send a pre-filled bug report with the captured crash summary.
- **Feedback drafts, diagnostics & history:** bug reports now support opt-in sanitized error/audio diagnostics, automatic draft saving when closing the sheet, and a compact list of your recent submissions.
- **In-app announcement links:** announcements can now navigate directly to relevant screens inside the app (Updates, Feedback, Audio settings, Themes, Downloads, Discover, and Search).

### Fixed
- **4-button Home dock width & active pill:** kept the 4-button bottom dock at full 3-tab width aligned cleanly with the MiniPlayer across Liquid Glass, Light/Dark/AMOLED, and Comic Pop, with a spacious expanding active capsule and zero width jumping between tabs.
- **Announcements localization & dismissal:** localized announcement type badges, dates, and buttons across all 15 supported languages, fixed popups reappearing after dismissal when paired with the Home banner, and added version-targeted and auto-expiring announcement support.

## [1.0.59] - 2026-11-28

### Fixed
- **Feedback & Bug Report localization:** localized all bug report fields, area/frequency chips, and screenshot upload labels across all 15 supported app languages so the sheet matches your selected language cleanly.

## [1.0.58] - 2026-11-28

### Fixed
- **AutoMix live 3-band spectral DJ mixing:** wired a lock-free 4th-order Linkwitz-Riley (`120 Hz` & `3.8 kHz`) per-deck crossover into the native C++ audio engine so **DJ Spectral Filter Sweeps** performs real midpoint sub-bass swaps and smooth spectral blends instead of plain volume fades.
- **AutoMix triggering & multi-track reliability:** fixed standby deck routing after the first mix swap, added resolver duration fallbacks for streamed tracks, removed unnecessary buffer-flushing `seekTo(0)` calls at blend start, and prevented outgoing-deck double playback as well as stale mixes during `Repeat One`, podcasts, or manual track skips.
- **AutoMix Settings status:** displays `"Paused while Bit-Perfect is enabled"` when Bit-Perfect or USB Exclusive bypass suspends AutoMix.

## [1.0.57] - 2026-11-28

### Added
- **Structured Bug Report form with screenshot upload:** selecting `Bug` in Feedback now includes affected area tags, a dedicated Steps to Reproduce field, frequency chips, and optional screenshot attachment from the gallery (up to 5 compressed images).
- **Top Home announcement banner:** announcements can now appear as a smooth scrolling glass capsule at the top of the Home feed with tap-to-open details and quick dismiss.

### Changed
- **Announcement popup close button:** updated the announcement dialog dismiss button label to `Close`.

## [1.0.56] - 2026-11-28

### Added
- **Customizable home dock (`Susun dock`):** long-pressing the bottom navigation bar (Liquid Glass & Material 3 fallback) lets users pick up to 4 buttons (`Feed`, `Stats`, `Library` tabs plus shortcuts for `Liked`, `Shuffle`, `Downloads`, `Discover`, `Podcasts`, `New Releases`, `Genres`, `Jam`, and `Settings`) and drag to reorder, with expanding-capsule layout when 4 items are selected.

### Changed
- **Faster update & announcement checks:** background update and announcement checks now run hourly with refreshed notification icons and styling.

## [1.0.54] - 2026-11-27

### Changed
- **USB Exclusive Output on Android 9+:** lowered the minimum OS requirement for USB Exclusive DAC output from Android 10 (API 29) to Android 9 (API 28) across playback routing, Settings, and all 15 languages, with safe `PendingIntent` flag handling on pre-Android 12 devices.

### Removed
- **Karaoke vocal-removal mode:** removed the experimental on-device AI/STFT vocal-removal feature, Lyrics Mode karaoke controls, and Play Services LiteRT/OpenCL dependencies while keeping word-synced lyrics intact.

## [1.0.53] - 2026-11-27

### Changed
- **GPU-accelerated Karaoke Engine & ~29 MB smaller APK:** replaced bundled ONNX Runtime CPU libraries with Google Play Services LiteRT/TFLite GPU acceleration (`OpenCL` FP16 + serialized shader caching), returning APK size to ~28–29 MB while running vocal separation directly on the device GPU.
- **Original-music-preserving `UVR-MDX-NET-Voc_FT` model:** switched to a vocal-prediction (`primary_stem = Vocals`, `7680`-pt mixed-radix C++20 STFT/iSTFT, `2.77s` low-latency chunks) pipeline that subtracts only the isolated human voice (`orig - intensity * vocals`), keeping bass, drums, and rhythm intact like Apple Music Sing, and automatically removes the legacy `.onnx` model file.

### Fixed
- **Honest live Karaoke status & Hi-Res alignment:** reverted the `AI Active` indicator accurately if inference falls behind playback, extended dry-reference cross-correlation alignment to 24-bit and 32-bit PCM tracks, and tightened the instant C++ STFT warmup fallback (`<= 135 Hz` bass floor).

## [1.0.52] - 2026-11-27

### Changed
- **Lyrics Mode Karaoke icon:** replaced the generic recording microphone icon with a custom stage karaoke icon across the Lyrics Mode toggle button and options menu, with a dedicated vocal icon on the vocal-removal slider.

### Fixed
- **AI Karaoke stem alignment & universal format decoding:** resolved ExoPlayer's `1e12` renderer timestamp offset so ONNX AI vocal separation locks onto playback frames immediately, replaced `MediaExtractor` with a read-only off-air ExoPlayer PCM sink supporting Hi-Res DASH (`.mpd`), HLS (`.m3u8`), DRM, YouTube, FLAC, and local files without cache write-lock contention, and added automatic catch-up seeking on slower devices.
- **Bass & beat preservation in instant Karaoke STFT:** raised bass/kick protection to `200 Hz` (smooth ramp up to `320 Hz`), preserved hi-hat sparkle above `7.5 kHz`, and added spectral-flux transient protection so drums and rhythm stay intact while AI separation warms up.

## [1.0.51] - 2026-11-27

### Added
- **Hybrid AI ONNX + Instant C++ STFT Karaoke:** replaced legacy Mid-Side biquads with a 2048-point phase-aware C++ STFT vocal canceller for instant separation, paired with automatic background on-device UVR-MDX-NET AI stem separation (`onnxruntime-android` + 5120-pt mixed-radix native STFT/iSTFT) and a live status pill (`Segera` / `Menyediakan AI` / `AI Aktif` / `Muat Turun`).

### Changed
- **1-tap Karaoke UX:** enabling Karaoke Mode now defaults directly to **100% vocal removal** (`Buang Vokal 100%`), with direction intuitively reversed so sliding right increases vocal removal (`0%` = original voice, `100%` = instrumental only).

### Fixed
- **Karaoke slider having no effect & 4.6s AudioTrack latency:** broadcast Karaoke state across all `DspProcessor` decks (including AutoMix/Crossfade secondary decks), bypassed `systemFlattened` drops and active Bit-Perfect/Direct sink routes mid-track so PCM always enters the native vocal separator, and pinned default `OutputBufferSizing.speedHeadroom = 1.0` so slider adjustments respond immediately instead of lagging behind a 4.6s mixer buffer.

## [1.0.50] - 2026-11-27

### Added
- **Anime Sakuga theme & 165Hz VFX engine:** added Paper & Ink (Light) and Midnight Cel (Dark/AMOLED) flat cel theme with full accent color selection, toggleable Japanese katakana Manga SFX lettering, frame-rate-independent squash/dust/shard/cloud reactions up to 165Hz, typing dust under input carets, and a glitch-free teardrop seekbar.
- **Real-time Karaoke Mode (Lyrics):** added C++ Mid-Side vocal reduction preserving bass and stereo instruments, with a compact Mic toggle next to Fullscreen and an auto-hiding vocal level slider in Lyrics Mode.
- **In-app Feedback & Suggestions:** added a Feedback & Suggestions entry in Settings (localized across all app languages) so you can report bugs or request new features directly from the app.

### Fixed
- **Segmented tab scrolling:** added mini-player bottom scroll clearance and directional touch-slop handling on segmented controls so vertical scrolling never stalls.

## [1.0.49] - 2026-11-27

### Added
- **Anonymous app usage telemetry:** added a lightweight random-ID launch and background heartbeat (zero personal data collected, excluded from cloud backup and device transfer).

### Fixed
- **Settings & announcement reliability:** refined internal announcement state handling and dialog rendering consistency across themes.

## [1.0.48] - 2026-11-27

### Fixed
- **Album & playlist cover mismatch across screens:** added `preferEmbedded` mode to `ArtworkImage` so official YouTube Music covers on `ArtistDetailScreen` (`ArtistAlbumCard`), `AlbumDetailScreen` (hero, sticky top bar, tracklist, and `AlbumCard`), `FeedPlaylistDetailScreen`, `SearchScreen`, and Home/Feed album/playlist cards are no longer overwritten by external song-search lookups; also fixed `InnerTubeMusicApi.fetchAlbumPage` header thumbnail parsing using recursive `extractThumbnailsUrl`.

## [1.0.47] - 2026-11-26

### Changed
- **Liquid peel-off droplet launch:** replaced the paused two-stage launch animation with a continuous single-curve Liquid Peel-Off (`samplePeelTrajectory`) that morphs the song cover from rounded-square into the Living Water Globule (`cornerBlend`) with a tap ripple ring and glistening liquid peel neck with zero mid-air freeze.
- **Clean MiniPlayer rim (Home & Queue):** removed the bottom `MiniPlayerProgress` bar across Liquid Glass, Material 3, AMOLED, and Comic Pop themes so the outer optical outline stays completely unbroken without overlapping lines.
- **Crystal crown splash & internal pill-clipped ripple:** upgraded droplet impact to a 7-teardrop gravity splash plus 2 micro shimmer sparks (`CRYSTAL_SPLASH_SPECS` + `drawSplashTeardrop`) rising from the MiniPlayer crest, paired with a pill-clipped radial bloom and double harmonic shockwave ripple (`MiniPlayerImpactAndQueueOverlay`) strictly contained inside the capsule.

### Fixed
- **Adaptive split landscape update & announcement dialogs:** added `rememberDialogLayoutMetrics` and `UpdateSplitHeroPane` across `AppUpdateDialog`, `ChangelogDialog` (`WhatsNewDialog` & `ChangelogViewerDialog`), and `BroadcastDialog` so Android Player / landscape screens switch cleanly to a 2-column split panel with scrollable notes and pinned bottom action buttons that never get pushed off-screen.

## [1.0.46] - 2026-11-26

### Changed
- **Living water globule everywhere:** extended the `DropRowBoundsHolder` zero-recomposition liquid drop animation to every remaining song list and playable song card across the app (`Stats` track/history rows, `Downloads` songs/artists/albums, `Home Feed` cards & Continue Listening, `Community Playlist` preview rows, `Genres`, `Friend Profile`, `Library` playlist preview rows, `Local` square grid cards, and `Podcast` episode rows).
- **Centered, pixel-aligned droplet & metaball crest:** replaced the parabolic arc with a cubic-Bézier gravity dive (`sampleGravityDrop`) that pulls the droplet inward off the left edge into open view, lands near center (`46%` for play / `50%` for queue) safely clear of curved bezels, and locks `controller.impactXFraction` and the concave liquid bridge pixel-for-pixel directly onto the rising MiniPlayer crest.

### Fixed
- **Complete, unbroken glass & MiniPlayer outlines everywhere:** replaced the diagonal `Highlight.Default` and `0.08f` / `Color.Transparent` rim fade-outs across `drawGlassSurfaceOverlay`, `miniPlayerLiquidGlass`, `drawInteractiveGlass`, `glassRim`, `MiniPlayer` (Home & Queue across Dark/Light Glass, AMOLED, M3 No-Glass), `NavSelectionPill`, and `PlayerToastPill` with continuous 3-stop optical rims, and lifted glass `MiniPlayerProgress` `2.5.dp` clear of the bottom rim.

## [1.0.45] - 2026-11-26

### Added
- **Queue tab docked MiniPlayer & liquid drop:** docked `MiniPlayer` cleanly at the bottom of the Now Playing Queue screen with a scoped `MiniPlayerDropController` and `MiniPlayerLiquidDropOverlay`, launching the Living Water Globule drop animation into the Queue `MiniPlayer` whenever a track is tapped from the Queue list or shuffle preview.

### Fixed
- **Transparent Now Playing glass pills during Animated Album Canvas:** added `LocalLiveVideoOverlayAlpha` so Now Playing Liquid Glass pills fade out and skip frozen static `LayerBackdrop` captures while live Animated Album Canvas video plays behind them — letting the moving video shine straight through crystal-clear glass pills without solid `LikedBg`, `primaryContainer`, or translucent color veils (preserving Comic Pop and non-glass themes).
- **Animated Album Canvas play/pause sync:** included `isPlaying` in `CanvasArtworkPlayer` playback gating so Animated Album Canvas pauses cleanly in sync when music pauses and resumes when playback resumes.
- **Smooth butter-fluid dock tab switching:** extended `GlassMotion` to pause GPU→CPU pixel readbacks (`BackdropContrast`) and heavy lens refraction during `HorizontalPager` tab switches, removed per-frame `waterDropJiggle` AGSL re-blur churn and duplicate `liquid(pageState)` passes on `LiquidNavigationBar`, memoized dock items and text metrics, eliminated `settledPosition.isRunning` recomposition churn, and replaced 6 GPU `RenderEffect` blur layers in `NavigationGlyphs` with crisp contrast halos.

## [1.0.44] - 2026-11-26

### Changed
- **Living water globule droplet:** replaced the static circular drop clip with an organic capillary-oscillating pear-teardrop water contour (`LivingWaterDropletShape` + `buildLivingWaterDropletPath`) that smoothly tilts along the flight tangent while keeping album artwork upright inside with shifting specular reflections and Fresnel rims across all themes.

### Fixed
- **Seamless MiniPlayer metaball mound (zero horizontal rim line):** unified the `MiniPlayer` pill and rising liquid crown into a single continuous C1 silhouette (`buildMiniPlayerPillCrownPath` + `MiniPlayerCrownShape` + `miniPlayerLiquidGlass`) across Dark/Light Liquid Glass, AMOLED, M3 No-Glass, and Comic Pop themes, removing the flat top border line cutting across the base of the mound and softly blending the concave liquid bridge into the glass crest.

## [1.0.43] - 2026-11-25

### Added
- **Floating UI & Player jelly wobble physics:** upgraded the shared `waterDropJiggle` interaction engine with localized touch-point `TransformOrigin` pivots, damped X/Y squash-and-stretch harmonics, and directional `rotationZ` tilt across the Floating Bottom Nav Bar, Search pill, Now Playing transparent glass pills (`Play/Pause`, `Previous`/`Next`, `Like`, bottom dock, and utility pills), Floating Toast Pill jelly pop-in, and `MiniPlayer` swipe-skip settle / direct tap feedback across Light, Dark, AMOLED, Liquid Glass, No-Glass, and Comic Pop themes.

### Fixed
- **Water droplet flight visibility & pacing:** added a `200ms` elastic pop-out phase at the song row (`66.dp` droplet diameter), lengthened the gravity arc to `700ms` (Play) / `780ms` (Add to Queue) with natural `CubicBezierEasing` and `crossfadeMs = 0` instant artwork visibility, extended the metaball crown & concave liquid neck merge window, and added a `680ms` wobbly jelly impact rebound on `MiniPlayer`.

## [1.0.42] - 2026-11-25

### Added
- **3D water droplet & metaball merge to MiniPlayer:** added a continuous 3D glass water droplet animation across all song lists (`Playlist`, `Album`, `Artist`, `Search`, `Feed`, `Local`) and the track menu `Add to Queue` action — tapping a track launches a glossy droplet (with upright cover optics, internal caustic glow, trailing crystal micro-beads, and a close-contact cubic-Bézier metaball merge + elastic MiniPlayer bounce), while swiping right to queue adds symmetrical splash beads and morphs the MiniPlayer pill temporarily into an `Added to Queue` banner across Light, Dark, AMOLED, Liquid Glass, No-Glass, and Comic Pop themes.

## [1.0.41] - 2026-11-25

### Changed
- **Transparent Now Playing glass pills:** removed per-song artwork tint washes and solid button backgrounds across Now Playing controls (`Play/Pause`, `Like`, `EQ`, `Output`, top bar buttons, bottom dock, and `VolumeSlider`), so Liquid Glass pills stay crystal-clear and reflect only the real artwork underneath (while preserving Comic Pop styling and full Light/Dark/AMOLED/No-Glass legibility).

### Fixed
- **Seamless Fullmode open/close transition:** removed the duplicate zoomed cover overlay and asymmetric `pow` morph curve in `PlayerHost` so Fullmode now expands and shrinks smoothly with the `MiniPlayer` pill in the exact same linear macOS-Dock container morph as Normal artwork mode.

## [1.0.40] - 2026-11-25

### Added
- **Liquid Glass interactive motion:** added tilt-driven specular glint reflections across Liquid Glass surfaces, finger-tracking specular spotlights with rim flares on press/drag, spring-animated translucent Liquid Glass droplet thumbs while scrubbing seekbars and the in-app volume slider, and a traveling specular edge sweep during the mini-player to full-player transition (with matching Comic Pop and No-Glass fallbacks).

### Changed
- **Discord Rich Presence compact status:** updated the Discord member-list activity name across both IPC and Gateway transports (plus the Discord Settings preview card) to display `ClaudeWaves · Artist - Title` within Discord's 128-character limit.
- **Rich in-app notice cards & storage hardening:** upgraded notice dialogs with 16:9 banner headers, Markdown formatting, and full Light/Dark/Comic Pop/Liquid Glass styling, encrypted local credentials with Android Keystore AES-256-GCM, excluded private DataStore/secret files from cloud backup and device transfers, and scoped `FileProvider` sharing paths.

## [1.0.39] - 2026-11-25

### Removed
- **Liquid Studio Style:** removed the optional Liquid Studio Style setting and custom Now Playing/Library alternate layouts while keeping Floating Liquid Glass Toast Pills and the seamless Fullmode open/close transition to MiniPlayer.

### Fixed
- **Oversaturated Liquid Glass buttons in Fullmode:** restored the Fullmode readability gradient inside `liquidGlassSource(playerBackdrop)` so frosted buttons sample properly darkened artwork across all themes, and gated the video overlay scrim by `canvasCover` to avoid double darkening on static covers.
- **Animated Album Canvas in Fullmode:** matched deluxe/edition album variants and single-titled YouTube Music tracks in `CanvasArtwork`, retried clean Apple Music artist+title queries when noisy album tags miss, removed the 8-second `waitUntilAudible` stall on already-loaded tracks, prevented Android 14–16/OriginOS `TextureView` zero-alpha `SurfaceTexture` deadlock (`MIN_ACTIVE_TEXTURE_ALPHA`), and switched canvas HLS playback to `OkHttpDataSource` capped at `1200x1600` / `6 Mbps`.

## [1.0.38] - 2026-11-25

### Added
- **Liquid Studio Style (optional toggle in Settings > Appearance & Visuals):** full-screen proportioned glass Now Playing with RGB squircle liquid ripple on track switch, floating frosted Title Pill that glides to the header on Lyrics/Queue, morphing thick-to-slim Liquid Glass seekbar, interactive 3D Cover Flow Queue with tactile rotary Click-Wheel dial, Library 3D Cover Flow carousel with 180° card-flip quick preview, elastic synchronized bottom dock, and silky Fullmode crossfade across all themes (Dark/Light Liquid Glass, AMOLED, non-glass, and Comic Pop Light/Dark). Turning it off keeps the classic ClaudeWaves UI unchanged.
- **Bottom Floating Liquid Glass Toast Pills:** replaced plain system toasts for player actions (Downloads completed, Liked songs, Add to Playlist, EQ/download feedback) with swipe-to-dismiss floating glass pills across all themes, with tap-to-open Downloads on download completion.

### Changed
- **Seamless Fullmode open/close transition to MiniPlayer:** unified the Fullmode artwork card to shrink straight down center axis into the resting MiniPlayer pill with early chrome fade while keeping normal sleeve ArtworkFlight untouched.

### Fixed
- **Animated Album Canvas in Fullmode:** mounted the hardware `TextureView` outside offscreen `liquidGlassSource` capture, preserved square canvas `fallbackUrl` when `tallUrl` fails, refreshed ExoPlayer media sources cleanly on track switch, and guarded first-frame rendering so animated canvases play reliably in Fullmode.

## [1.0.37] - 2026-11-24

### Changed
- **Cleaner Last.fm settings:** removed the duplicate Discord Rich Presence card inside the Last.fm settings tab (keeping the dedicated top-level Settings card) and routed Settings search results for Discord Rich Presence directly to the Discord settings screen.

## [1.0.36] - 2026-11-24

### Fixed
- **Fast lossless startup failover on broken CDN edges:** restored the 16 KB startup range probe (`STARTUP_PROBE_BYTES`) with a 2.5 s per-candidate probe cap in `MusicPlayer` so truncated 1-byte Akamai/Qobuz streams fail fast during startup instead of stalling ExoPlayer for ~24 s before switching to a working lossless candidate.
- **Stuck tilted quality upgrade stamp on fast artwork swipe:** cleared `TierUpgradeBurst` state immediately on cancellation, track change, or `null` tier and waited for a resolved codec before setting the baseline tier in `QualityUpgradeBurst` and `NowPlayingComponents`, preventing frozen `"LOSSLESS!"` / `"HI-RES!"` stamps across all themes.

## [1.0.35] - 2026-11-24

### Fixed
- **Dead lossless CDN URL exclusion & recovery:** cached broken lossless stream URLs that fail startup probe or ExoPlayer transport open (such as `EOFException` / `unexpected end of stream` on a broken edge asset) in a 5-minute TTL exclusion map across `findPreparedStreamFor`, retries, and background upgrades, and armed one-shot `Best quality first` recovery in `onPlayerError` so playback skips the dead URL and tries the next addon candidate or provider instead of staying stuck on YouTube AAC.

## [1.0.34] - 2026-11-24

### Changed
- **Higher, evenly spaced Now Playing controls:** raised song title, `Best part` pill, seekbar, and transport controls with wider airy spacing in both Minimal and Standard styles while keeping the bottom action dock anchored cleanly above the gesture bar and matching Fullmode scrim stops across all themes.

### Fixed
- **Hi-Res tracks dropping to YouTube AAC on valid `HTTP 206` streams:** updated `MusicPlayer.isProviderReadyForStartup` to sniff audio container magic headers (`fLaC`, `ftyp`, `OggS`, `RIFF`, `ID3`, ADTS/MPEG) on the initial range chunk instead of demanding a full 16 KB read or rejecting `text/plain` CDN responses, added detailed probe diagnostics, retried the next addon candidate when a URL fails probe, and enabled one-shot mid-song Hi-Res recovery when `Best quality first` temporarily falls back to YouTube AAC.

## [1.0.33] - 2026-11-24

### Changed
- **Fullmode center balance & evenly spaced controls:** aligned the Fullmode square cover horizon near `50%` screen height while clearing the status bar, adjusted the adaptive readability scrim stops to match across all themes, and redistributed vertical spacing evenly across Now Playing Minimal and Standard control rows (including clearer `Best part` pill separation above the seekbar) while keeping the bottom action dock anchored cleanly above the gesture bar.

## [1.0.32] - 2026-11-24

### Changed
- **Frameless Fullmode lyric preview:** removed the dark horizontal rounded container box behind the 3-line Now Playing lyrics preview in Fullmode, replacing it with a dual-layer glyph-hugging blurred halo (`BlurredEdgeTreatment.Unbounded` on Android 12+ and layered shadow fallback on older Android versions) that adapts to theme ink/shade so lyrics stay crisp and legible across pure-white, bright, colorful, and dark artwork in every theme.

## [1.0.31] - 2026-11-24

### Fixed
- **Seamless Fullmode mirror artwork:** aligned top and bottom vertical reflections flush (`0dp` seam) and replaced abrupt boxed blur edges with multi-tier progressive `BlurredEdgeTreatment.Unbounded` blur across Android 12+ and smooth pre-blurred fallbacks on older Android versions across all themes.
- **Artist & Album page crash on Android 13+:** removed invalid `h` float literal suffixes from the 2-ripple AGSL `RuntimeShader` and added guarded initialization/uniform error handling with automatic Canvas fallback so opening artist and album pages never crashes.
- **Offline local ALAC `.m4a` misdetected as AAC:** replaced the 16 KB header-prefix scan in `AudioHeaderInspector` with a seekable/streaming MP4 atom walker (`moov -> trak -> mdia -> minf -> stbl -> stsd -> alac` and `mvhd`) and added `audio/alac` + `ALACSpecificConfig` bit-depth extraction in `MusicPlayer.onAudioInputFormatChanged` so local ALAC files accurately report `ALAC` (e.g., `24/44.1kHz` Hi-Res Lossless) in badges and Signal Path.

## [1.0.30] - 2026-11-24

### Changed
- **Mirror-extended Fullmode artwork:** uncropped `1:1` cover seamlessly extended top and bottom with vertically-mirrored blurred reflections, `420ms` track crossfades, automatic `ytimg.com` 4:3 letterbox bar cropping, and a lighter readability veil so cover colors shine through behind controls across all themes.
- **2-ripple AGSL liquid refraction loading:** refined Artist and Album detail loading to two calm decelerating water waves using an Android 13+ AGSL refraction shader that gently ripples across the centered title (with smooth 2-wave fallbacks on older Android versions and Comic Pop).
- **Snappier Hold-Home 2nd shortcut:** shortened hold activation from `400ms` to `150ms`, tightened the inward slide threshold to `12dp`, sped up springs, and synchronized MiniPlayer width shifting with zero frame lag.

## [1.0.29] - 2026-11-24

### Changed
- **Balanced Minimal quality badge size:** added a `medium` tier (`10.5.sp` text, `12.dp` icon, `6.dp × 2.dp` padding) in `LosslessTrackBadge` matching seekbar timestamps across Dark, Light, AMOLED, and Comic Pop themes, replacing the downscaled `0.90f` badge in `MinimalInlineQualityLabel`.
- **Fullmode artwork framing & overlapping 3-line lyrics:** balanced `StaticArtworkHero` below the top bar (`statusBarsPadding().padding(top = 22.dp)`, `aspectRatio(0.92f)`) with subtle top/bottom feathering and lighter scrim gradients, and added overlapping 3-line `NowPlayingLyricsPreview` (`overArtwork`) with an adaptive soft gradient veil and text-shadow halo so lyrics stay crisp on any cover color.

### Fixed
- **Zero-stutter artwork positioning on slow lyrics loads:** locked artwork sleeve size and vertical slot whenever `lyricsPreview` is enabled (removing the `1.4s` hold timeout) so covers never drop down and snap back up while lyrics finish fetching.

## [1.0.28] - 2026-11-24

### Changed
- **Minimal Design Now Playing polish:** replaced plain stream quality text with a scaled `CompactStreamQualityBadge`, refreshed the Best part action into a frosted hairline pill (`CircleShape` border, press scale/ripple, trailing chevron, no timestamp digits), tightened Minimal vertical spacing, and compacted the Now Playing top header and `⋮` menu button across all styles.
- **Compact Now Playing menu sheet:** redesigned the Now Playing `⋮` bottom sheet into a compact action layout with quick action tiles, streamlined track header, and compact cast row across all styles.
- **Centered 3-line lyrics preview:** focused the Now Playing lyrics preview to 3 single lines (`prev`, `current`, `next`) centered between the artwork and track info/seek bar.

### Fixed
- **3D Cover-Flow swipe & lyrics transition glitch:** stabilized the lyrics slot during horizontal artwork drags, cleared stale lyric lines across track switches, layered the artwork container cleanly, and smoothly collapsed floor reflection spacing when lyrics are visible.

## [1.0.27] - 2026-11-23

### Fixed
- **Discord login native Vulkan WebView crash (Android 17 / WebView 157):** switched the Discord login WebView to software layer rendering (`LAYER_TYPE_SOFTWARE`) and removed offscreen transition/predictive-back layers on the Discord login route, eliminating the `WebViewFunctor::drawVk` `SIGTRAP` crash on RenderThread.
- **ClaudeWaves diagnostics branding:** renamed exported diagnostics filenames (`claudewaves-diagnostics-*.txt`), crash report headers, and operational log headers from `LastWave` to `ClaudeWaves`.

## [1.0.26] - 2026-11-23

### Added
- **In-app Discord token guide & helpers:** added step-by-step instructions (Browser DevTools Network & Console one-liner with one-tap copy), clipboard paste button, and show/hide toggle inside the Discord token dialog and login header.

### Fixed
- **Discord login WebView crash:** hardened `DiscordLoginScreen` with nullable WebView callbacks, detach-before-destroy lifecycle cleanup, `WebView`/`CookieManager` fallback handling, direct `evaluateJavascript` token harvesting (replacing `alert()`), non-HTTP scheme blocking (`discord://`/`intent://`), and stable keyboard inset clearance.

## [1.0.25] - 2026-11-23

### Fixed
- **3D Cover-Flow artwork swipe bounce-back & lock:** fixed a gesture release race where lifting a finger cancelled the swipe commit animation before advancing to the next/previous track and left horizontal artwork swiping locked until reopening Now Playing. Also fixed swipe handling under Shuffle and when restarting tracks past 5 seconds.

## [1.0.24] - 2026-11-23

### Added
- **Discord Rich Presence with YouTube Music link:** sign in to Discord (or paste a token) in Settings → Discord Rich Presence to broadcast playing tracks, Hi-Res audio quality, album cover art, speed-adjusted timestamps, and a direct **Listen on YouTube Music** button live on your Discord profile. Includes a live card preview, activity label (`Listening`, `Playing`, `Watching`), and status (`Online`, `Idle`, `DND`) controls.
- **Sonar-pulse detail loading reveal:** animated sonar-pulse loading transition on Artist and Album detail screens while tracklists load.

### Changed
- **Smoother 3D Cover-Flow swipe:** refined Now Playing artwork drag physics and perspective motion when swiping between tracks.

## [1.0.23] - 2026-11-23

### Added
- **Expandable Hold-Home shortcut pill:** press and hold the docked Home pill to slide open a customizable second shortcut (`Library`, `Stats`, `Downloads`, `Search`, `Discover`, `Listen Together`, `Playlist Generator`, or `Settings`) configured in Settings → Appearance.
- **Now Playing & Library motion upgrades:** chromatic Liquid Ripple shockwave and cover pop on track changes, 3D Cover-Flow perspective tilt with neighbor peek and subtle floor reflection while dragging artwork, smooth horizontal `Lyrics ↔ Queue` transitions, polished curved-arc artwork flight, and long-press **Playlist Quick-Peek** cards in Library.
- **Interactive animated onboarding tutorial:** 3 dedicated mini-phone gesture tutorial pages demonstrating player gestures, hold-home dock & stats filter, and Quick-Peek / Listen Together / audio tools, plus a `Minimal Design` style toggle in setup.

### Changed
- **Integrated Update & What's New hero banner:** replaced the cropped strip with an uncropped `16:9` top hero header that fades seamlessly into the dialog surface with overlaid version info, keeping release notes spacious and readable.
- **Onboarding copy & spacing polish:** updated remaining LastWave onboarding copy to ClaudeWaves and refined page spacing and step progression (`10` steps).

## [1.0.22] - 2026-11-23

### Changed
- **Minimal Design Now Playing realignment:** renamed the setting cleanly to **Minimal Design**, balanced top artwork sizing and vertical control spacing so controls no longer feel crowded at the bottom, and restored the original bottom button order (`Video` left, `Queue` center, `Lyrics` right, plus `Download` when enabled).
- **Compact Update & What's New banner:** slimmed the top update banner to a compact panorama strip (`84dp`) and expanded the scrollable release notes area (`340dp`) so longer changelogs are much easier to read with less scrolling.

## [1.0.21] - 2026-11-23

### Added
- **Interactive 7-day Stats chart filter:** tap any bar in the 7-day listening activity graph to highlight that day with its play count and estimated listening time, filtering Tracks, Artists, Albums, and History below with a quick `Top` / `Time` sort switch and one-tap `Clear`.
- **Minimal Now Playing (BitChord) style:** new toggle in Settings → Appearance offering an uncrowded, frameless Now Playing layout with bare floating transport icons (`Shuffle`, `Previous`, `Play/Pause`, `Next`, `Repeat`), bare Heart and Volume/Audio buttons, a thin hairline scrubber with inline quality text, and bare icon-only bottom actions while keeping lyrics preview, full lyrics, and download behaviour unchanged across all themes.

## [1.0.20] - 2026-11-23

### Changed
- **Stats Telemetry Strip redesign:** rebuilt the Stats tab around a compact live duration top bar, 4-column hairline metric grid, top genre link, 7-day listening activity chart, ranked horizontal tabs (`Tracks`, `Artists`, `Albums`, `History`), and frameless high-density ranked rows across Light, Dark, AMOLED, and Comic Pop themes.
- **Library Segmented Category Hub redesign:** rebuilt the Library tab with a compact header (inline Search toggle, Generator pill, and `+`), a Liquid Glass 4-way segment switcher (`All`, `Playlists`, `Offline`, `Local`), a 2×2 Quick-Vault grid (`Liked Songs`, `Downloads`, `Local Songs`, `Smart Mix`), a frameless 3-column cover wall (4 columns on wide screens), and inline playable track lists for Offline and Local segments.
- **Settings Duotone Custom & Brand-Mark Icons:** replaced loud pastel blocks and flat square icon badges with unified hairline glass tiles and frosted squircle medallions featuring custom duotone glyphs and minimalist YouTube, Spotify, Last.fm, and ClaudeWaves marks across the Settings hub, Audio & Playback, and sub-sections in every theme.

## [1.0.19] - 2026-11-23

### Added
- **Draggable action dock setting:** switch between the unified draggable Now Playing dock and the classic separate bottom buttons anytime in Settings → Appearance.
- **Update & What's New banner:** added a widescreen showcase banner inside the Update Arrived and What's New dialogs while keeping the existing layout intact.

### Changed
- **Cleaner Now Playing action dock:** removed the resting glass pill so the dock stays completely clean at rest, lifting the refracting lens only while you touch or drag across slots.

## [1.0.18] - 2026-11-23

### Added
- **Draggable Now Playing action dock:** Video, Queue, Lyrics and Download now live inside one unified Liquid Glass capsule with a resting lens that lifts, magnifies and follows your thumb as you drag across slots (pull up to cancel). When Download or Video is hidden, the remaining slots center cleanly.
- **A-B section loop on the seekbar:** tap the `A–B` pill between the timestamps to mark point A, tap again to mark point B and loop that passage seamlessly (long-press or tap again to clear). Works on portrait, landscape, capsule/wavy seekbars and USB Exclusive output.
- **Local audio format filters:** filter your Local Songs by `Lossless`, `FLAC`, `DSD`, `WAV / AIFF` or `MP3 / AAC` with live track counts, hiding unused categories automatically.
- **One-tap remove duplicates:** clean repeated tracks from any local playlist from the playlist menu.
- **Sleep timer End of Track & 15s fade-out:** stop cleanly right when the current song finishes (pausing without crossfade), and enjoy a gentle 15-second volume fade-out on timed sleep timers.

### Changed
- **Consistent Liquid Glass controls:** updated remaining sliders and switches across Audio Controls, Lyrics settings, Generate and Jam to match the Liquid Glass style on Light, Dark and AMOLED themes while keeping Comic Pop unchanged.

## [1.0.17] - 2026-11-22

### Added
- **Hold the cover for Full Artwork:** on Now Playing, press and hold the artwork to switch Full Artwork on or off, without going into Settings.

## [1.0.16] - 2026-11-22

### Fixed
- **Full artwork no longer cropped:** with Full Artwork on, the cover now shows full width at its real square shape and fades into the blurred cover below, instead of being zoomed to fill the screen and cutting off its sides.
- **No sound from a paused song after allowing your USB DAC:** granting ClaudeWaves access to a USB DAC while a song was paused could make it play while the player still showed pause. A paused song now stays silent until you press play.

## [1.0.15] - 2026-11-22

### Changed
- **Cleaner What's New:** the in-app changelog now starts at ClaudeWaves 1.0.0.

## [1.0.14] - 2026-11-22

### Fixed
- **Hi-Res from add-ons plays as Hi-Res:** tracks an add-on serves as a DASH stream (Tidal Hi-Res, 24-bit FLAC) were refused by the player and fell back to YouTube AAC right after loading. They now play in Hi-Res.

### Changed
- **Add-on quality tiers:** ClaudeWaves now asks each add-on in its own quality names (for example Maximum / High / Low) instead of fixed ones, so every add-on returns its best stream.

## [1.0.13] - 2026-11-22

### Changed
- **Better diagnostics for add-on playback:** exported diagnostics now include add-on search, the chosen track, the stream it answered with and why a song fell back to YouTube, so quality problems can be traced from one report.

## [1.0.12] - 2026-11-22

### Fixed
- **Hi-Res from add-ons:** Hi-Res tracks that an add-on delivers as a DASH stream (common for Tidal Hi-Res) now play as Hi-Res instead of dropping to CD quality, and Signal Path shows the real bit depth and sample rate when the add-on only states them in its quality label.

## [1.0.11] - 2026-11-21

### Fixed
- **Other apps get sound after ClaudeWaves lets go of your USB DAC:** when ClaudeWaves releases the DAC (swiping it away, or turning USB Exclusive off), it now hands the DAC back to Android properly, so TikTok, YouTube and other apps play through your IEM without replugging.

## [1.0.10] - 2026-11-21

### Fixed
- **USB DAC freed when you swipe the app away:** with USB Exclusive on, swiping ClaudeWaves from recent apps now lets go of your DAC, so other apps play through your IEM right away. Open ClaudeWaves again and it takes the DAC back and continues the same song where it stopped, still in USB Exclusive (Hi-Res / bit-perfect).

## [1.0.9] - 2026-11-21

### Changed
- **Home headline:** now says `Hello, <your name>` from your profile (just `Hello` when no name is set), with your last played track underneath.

## [1.0.8] - 2026-11-21

### Added
- **Expired addon popup:** when the launch health check finds an enabled addon whose link has expired, a dialog names it once per session with a shortcut to **Provider Modules** to add a new link.

### Changed
- **Home headline:** `Good morning` is replaced by a listening line for the time of day (`Start the day`, `Keep the afternoon going`, `Wind down tonight`, `Late night listening`) with your last played track underneath.

## [1.0.7] - 2026-11-20

### Improved
- **iOS 26 Liquid Glass switches:** toggle switches on normal Light, Dark, and AMOLED themes now support both tapping and dragging with rubber-banding, lifting past the track edges into a clear refracting glass lens and settling back with a gentle jelly wobble.
- **Draggable Liquid Glass segmented controls:** `System / Light / Dark`, `Refresh Rate`, and other segmented selectors now feature a floating glass selection lens you can tap or scrub across options with haptic ticks.
- **Liquid Glass lens sliders:** Settings sliders (Liquid Glass intensity, custom accent HSL, Audio, Storage, and AutoEQ) now inflate their thumb into a crystal glass lens while dragging with rubber-banding at the stops.

## [1.0.6] - 2026-11-20

### Added
- **Expanded Settings → About:** added a **Gestures & Shortcuts** guide sheet, **Links & Support** (`GitHub Repository`, pre-filled `Report a Bug`, and `Share ClaudeWaves`), and a **Device & Audio Engine** diagnostics card with one-tap **Copy Info**.

## [1.0.5] - 2026-11-20

### Added
- **3-layer Best-Part detection:** combines YouTube audio & duration-matched official MV heatmaps + chapter markers (`Chorus`, `Reff`, `Drop`, `サビ`, `후렴`, `副歌`), fuzzy/CJK multi-section chorus detection with viral standalone peak override, on-device audio RMS/drop fallback for instrumentals and local tracks, persistent cache, and next-track queue pre-warming.
- **Liquid Glass Droplet toggle switches:** all on/off switches on normal Light, Dark, and AMOLED themes now feature a spring-physics translucent glass droplet morph, specular rim lighting, and haptic feedback (Comic Pop keeps its own switch style).
- **Default tutorial addon websites:** `Palv` and `Radha` are now pre-populated by default in Settings › Addons › Addon websites.

### Improved & Fixed
- **Comic Pop placement & accent memory:** moved the Comic Pop toggle directly beneath the `System / Light / Dark` row in Appearance, and saved the last chosen accent color separately for Comic Pop and normal themes so toggling no longer resets your accent.
- **Library tab top spacing:** cleared the glass fade below the pinned `Search playlists` bar so `Songs from this device` no longer overlaps or clips at the top.

## [1.0.4] - 2026-11-20

### Performance & Motion
- **Shared Liquid Glass backdrop:** `MainShell` now reuses `PlayerHost`'s `LocalLiquidGlassBackdrop` instead of recording a second nested full-screen offscreen layer on every scroll frame.
- **Faster artwork decoding:** `ArtworkImage` now defaults to `384 px` hardware-accelerated inexact decoding with a snappier `120 ms` crossfade across all 61 thumbnail call sites (Full Player stays full resolution).
- **Zero subcomposition on Feed rows:** removed `BoxWithConstraints` from `ChartQuickChipsRow`, `ContinueListeningRow`, and `PinnedChipsBar`.
- **Liquid-flow navigation transitions:** tuned screen slide transitions to a critically-damped `520f` spring with subtle parallax (`1/5` enter, `-1/14` exit).

## [1.0.3] - 2026-11-20

### Fixed
- **Mood chip bar overlap:** moved the pinned mood chips (`All`, `Energize`, `Relax`, `Workout`, `More`) inside `ExpressiveHeader` so the header edge no longer clips the top of the chip pills on any theme.
- **Smoother Feed scrolling & section switching:** removed the full-screen offscreen `LayerBackdrop` capture in chip mode, replaced `BoxWithConstraints` subcomposition in `FeedMediaShelfRow` with direct width calculation + stable pager keys, and capped card/row artwork decode sizes (`360 px` / `160 px`) for faster scrolling.

## [1.0.2] - 2026-11-20

### Improved
- **Cleaner mood chip feed (`Workout`, `Relax`, `Energize`, `Podcasts`, etc.):** removed the dark top corner mask, eliminated duplicate shelf strapline/subtitle text, unified headers with the main Feed (`See All ›` + Shuffle pills and 24 dp section spacing), and switched square shelves to the same 18 dp Overlay Art cards used on the `All` tab across every theme.

## [1.0.1] - 2026-11-20

### Added
- **See All on every Feed section:** Quick Picks, Favourite Artists, Your Mixes, Suggested Playlists, Jump Back In, Country Charts, Local Music, On Repeat, Because You Listen, Hi-Res Picks, Rediscover, New Releases, Downloads, Podcasts, and YouTube Music shelves now open a full-screen grid or track list with Play All and Shuffle actions.

## [1.0.0] - 2026-11-20

### Official Public Release
- **First official public release of ClaudeWaves** for Android (universal `arm64-v8a` & `armeabi-v7a` release APK with R8 optimization and 16 KB page-aligned native audio libraries).
- **Audiophile audio engine:** C++/Oboe native pipeline with Parametric EQ, AutoEQ, Automix transitions, lossless add-ons, and Bit-Perfect USB DAC exclusive output.
- **Liquid Glass & themes:** Adaptive glass ink across Mini Player, navigation dock, Search button, and Home pill, supporting Light, Dark, AMOLED, and Comic Pop themes.
- **Full streaming & library suite:** YouTube Music streaming, offline downloads, local device audio, Spotify imports/Canvas, Last.fm scrobbling & stats, podcasts, Listen Together, Discord Rich Presence, Google Cast, Android Auto, and Glance home-screen widgets.
