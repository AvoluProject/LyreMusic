# LyreMusic
Fork of [Metrolist](https://github.com/MetrolistGroup/Metrolist) (GPL-3.0), restyled after Apple Music iOS 18. Not affiliated with Apple. Playback, queue, lyrics, downloads and accounts are unchanged from Metrolist; license and attribution are kept (see LICENSE).
Changes: Apple red accent (system dynamic colour off by default, still switchable), iOS corner radii, SF-style type tracking, 14dp floating mini player card, app renamed to LyreMusic.
Now Playing: artwork springs between 84% (paused) and 100% (playing) with a lifted shadow, like Apple Music.
Defaults for new installs: animated artwork-colour gradient Now Playing background, slim 4dp seek bar, Apple-style word-by-word lyrics (already in Metrolist).
Compatibility: minSdk stays 24 (Android 7+), so Android 10-12 work. System dynamic colour (Android 12+ only) is guarded and off by default; the artwork pulse and gradient background use plain Compose APIs, no API 31 blur.
Tab bar: icon + 10sp label on every tab (Apple Music style).
Shapes: album art 8/12dp, thumbnails 6/8dp, menus 14/12dp (iOS-like).
Tab bar: red selected icon+label, no pill indicator. Dark mode: pure black by default in Auto. Launcher icon: red gradient with white music note (adaptive + monochrome + pre-26 layer-list).
Motion: iOS push/pop page slide (parallax 1/3), spring press-scale on all cards and mini player (PressScale.kt).
Home: shelf titles 22sp bold, tight tracking. Lyrics: left-aligned (Apple). Player: play button is a steady circle (no square morph).
