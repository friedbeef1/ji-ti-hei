# 集体黑 Ji Ti Hei

Six nights on the Sunset Strip. One motel worth fighting for.

Story cards, a crew to clear, one boss per night. Beat the five numbered
leaders, then Liu, and the Sunset Motel stays Hana's.

**Play:** https://jth.anyinkling.com/ (free, in your browser; best on a
phone, landscape for fights)

This repository holds the playable build of the game (bundled JavaScript,
HTML and assets), exactly as shipped.

## Credits

- **FB Studios · James Yeang**
- **Music by James Yeang (Google Flow)**
- Engine: Three.js r149, The Three.js Authors, MIT
- Interface: React, Meta Platforms, Inc. and affiliates, MIT
- Build: esbuild, Evan Wallace, MIT
- Recorded effects: The Free Firearm Sound Library (CC0)
- Explosions: "Chunky Explosion" by Joth and "Explosion" by Kutejnikov
  (CC0, via OpenGameArt)
- RPG-launch: "Missile sound" by mikeask (CC0, via OpenGameArt)
- Death voice: from "grunts of male death and pain" by thebardofblasphemy
  (CC0, via OpenGameArt)
- Round announcer: original arcade recording from Street Fighter II
  (Capcom). This is the game's only asset that is not cleanly licensed.
  It ships as a single swappable module - see "Swapping the announcer"
  below.
- **Orchestrated by Instinct**


## Swapping the announcer

The announcer voice is one self-contained module: 15 MP3 files at the
repository root - `annr1` through `annr12` (round calls), `annfight`,
`annwin` and `annlose`, each with a fixed suffix (for example
`annr1-3O3IAHJZ.mp3`). The game references these exact file names, so
swapping the voice needs no code change:

1. Record or license a new set of 15 clips (rounds 1-12, fight, win, lose).
2. Export them as MP3, keeping each clip short (about 0.5 to 2 seconds, to
   match the current timing).
3. Rename them to the exact existing file names and replace the files.

The replacement set should be cleanly licensed (CC0 or commissioned) so the
game returns to a fully clean asset set.
