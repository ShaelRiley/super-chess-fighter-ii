# Super Chess Fighter II

Public development log for an experimental chess/fighting-game project by Shael Riley. This repository documents milestones and verification results; it does not distribute a game or any cartridge images, patches, soundtrack files, or proprietary assets.

## v0.47.0-beta46 — December 30, 2026

**Milestone** — Air Specials overhaul and Psycho Crusher recovery.

- Character-specific aerial physics and move behavior for eleven fighters, including hover, recoil, lift, traveling combos and a wall rebound.
- Preserved T. Hawk's native dive and Ryu's native hurricane. Both optional Game Mods retain independent settings.
- Added phase-specific safeguards against a stalled Psycho Crusher, including when universal Short Charges is active.

### Verification

**16/16 named release checks passed**, including 68 targeted movement scenarios, 36 seeded Bison stress trials (122 Crusher starts without a lock) and eight deliberately induced stalls that recovered to grounded idle. The original intermittent freeze was not reproduced naturally. Cold-boot controller runs covered a solo match and rematch, two local matches, KO and time-over, the black-screen and 12% HP regression routes, and board return. The exact private installer and independent source rebuild matched byte for byte. Physical Steam Deck and original SNES testing remain outstanding.

### Artifact fingerprints (SHA-256)

| Artifact | SHA-256 |
| --- | --- |
| Private release ZIP | `9570cb207e83e9848f8818d0c389b9f77b80fa2c32edd68332be70d7695af4f3` |
| Private BPS patch | `fa591be2a989274a8779dc0483e46b26e8edfc152ef97da587bdcec2231d31b8` |
| Locally installed image | `912e3c66ccbf59b6ca73350c1b081e322cca69e755f81f91c0893fc97fb485cf` |

[Full Beta 46 verification record](docs/releases/v0.47.0-beta46.md)

This remains a closed-beta milestone. The public repository contains documentation and fingerprints only.

## v0.39.0-beta38 — December 30, 2026

**Milestone:** Fight graphics stability and clearer fight introductions.

- Reproduced intermittent fighter tile corruption in Beta 36 and Beta 37. Removed redundant palette transfers to resolve the identified graphics timing failure.
- Preserved the full-size victory portraits and distinct coronation dialogue introduced in Beta 37.
- Replaced the round announcement with the chess piece matchup while restoring the original FIGHT announcement on the following beat.
- Added a curtain reveal for the initial tier selection screen.

### Verification

**Zero missed graphics queue updates across 12,174 live fight frames** in Beta 38. Controller tests covered a full solo match and rematch, seven KOs, two-player mode, the prior black-screen and 12% HP regressions, timeout scoring, board return, HUD carryover and restart. Separate fixtures checked all 36 ordered piece pairings and 16 victory portraits. The packaged private installer reproduced the tested game byte for byte on a clean base copy, matching the independent source rebuild. Physical Steam Deck and original SNES testing remain outstanding.

### Artifact fingerprints (SHA-256)

| Artifact | SHA-256 |
| --- | --- |
| Private release ZIP | `4534a2efff747923ce84738df13e2946a470b1656d515dc2772046ae1709034f` |
| Private BPS patch | `83809571798b04b3e0376148df599942d6513432fa4e21134b7df4d3874d94c6` |
| Locally installed image | `fb84c13d1f0ef2cc7155dc9beb1e868c046ed6283af5777ceee47c2d564326d0` |

[Full Beta 38 verification record](docs/releases/v0.39.0-beta38.md)

This remains a closed-beta milestone. The public repository contains documentation and fingerprints only.

## v0.37.0-beta36 — December 28, 2026

**Milestone:** Jungle soundtrack and seven-style Shuffle.

- Added 18 Jungle arrangements spanning the 16 fighters, Team and Victory, with tempos from 157–172 BPM.
- Seven selectable soundtrack styles (Original, Club, Funk, Metal, Psytrance, Noir and Jungle). Shuffle remains the default for new saves.
- Sound Test now offers eight albums and 130 tracks, with separate effect pages. All 108 prior style uploads were verified unchanged.
- The 18 new cues played consecutively and returned to the first entry. Verified all seven styles in a consecutive-bout Shuffle run, and one-shot victory playback during a full Jungle match.
- The game retains persistent piece health, promotion, enhanced dialogue, animated arenas and optional Game Mods.

### Verification

**34/34 named emulator suite jobs passed.** Full controller-driven solo games and rematches, local two-player matches, the historical black-screen and 12% HP regressions, healing, airborne specials, menu transitions, Sound Test controls and music continuity were verified in Snes9x 1.63. A separately extracted source archive rebuilt the private installed image, patch and installer byte for byte. Physical Steam Deck and original SNES testing remain outstanding.

### Artifact fingerprints (SHA-256)

| Artifact | SHA-256 |
| --- | --- |
| Private release ZIP | `b25c09de2fd18b26da7d0860116b933dfd0bdb2a7ef618001c0dd23df86d3e1d` |
| Private BPS patch | `d7fff227d7319c2a56de425f8bfad1ff1b9e3c994ef347904f589342373133ea` |
| Locally installed image | `3cc35828da11d38323d2b0c6e1ce47cc9d5b8881dad6428048579b435746e50e` |

[Full Beta 36 verification record](docs/releases/v0.37.0-beta36.md)

This remains a closed-beta milestone. No cartridge image, patch, soundtrack file or proprietary game asset is publicly attached.

## v0.27.0-beta26 — December 27, 2026

**Milestone:** Closed-beta soundtrack refinement and release verification.

- Softened echo and doubled voices throughout the custom Club and Funk banks. Across 24 fighter mixes, 26 measured responses now sit approximately 9.7–20.1 dB below their paired lead voices. These values estimate gain from emulator voice and envelope registers.
- Revised eight Funk arrangements: Ryu (backing harmony and tuning), T. Hawk (melody and harmony alignment with the original score), Blanka (kick timing), Guile (rock beat and bass), Ken (dynamic bass articulation), Chun-Li and Dhalsim (bass balance), and Balrog (steady pulse).
- Preserved the chess and intro music from Beta 25. Original, Club, Funk, Shuffle and Off remain selectable, with Shuffle the default for fresh saves.
- Current game features include solo versus CPU and local two-player matches, persistent fighter HP, optional 30- or 60-second chess clocks, configurable difficulty and team-color palettes, and a confirmation screen before capture bouts.

### Verification

**180 recorded checks passed.** The exact packaged installer was applied to a fresh compatible base copy and the installed image matched the source rebuild byte for byte. Controller-driven Snes9x testing covered a complete standard 32-piece match, a rematch with the opposite winner, a fresh third board, attacker and defender victories, KO and time-over, consecutive bouts, board return, HUD and HP carryover, the earlier 12% HP regression, and the previous black-screen regression. Audio checks covered 68 fixed music routes and 48 Shuffle uploads across battery reloads. Each of the 26 revised fighter mixes ran for 4,800 emulator frames. Four supplementary replays ran for 31,020 frames in ordinary Snes9x 1.63. bsnes Accuracy checks covered the title and settings.

### Artifact fingerprints (SHA-256)

| Artifact | SHA-256 |
| --- | --- |
| Private release ZIP | `df359d5be8d9a70ed004e29f540af1dfc5540bb932affa06418117b658c72d49` |
| Private BPS patch | `cb4247b48bc12dcb58caf23ce4422ff5e3d69ad87bfe1bb036da8512029c22c9` |
| Locally installed image | `af8d5fe43dd0b91ac7023ec928c9d070e5b61ed12e5f9961548eba15b1b2cc1c` |

### Limitations

Physical Steam Deck, SNES and flashcart testing remain outstanding. No exhaustive new arena camera sweep, live browser playback or subjective listening panel was performed. Audio measurements establish timing, gain and pitch behavior under the tested conditions. This remains a closed-beta development milestone. The public repository contains documentation and fingerprints only. No affiliation with or endorsement by the original game's rights holders is claimed.

## v0.16.0-beta15 — December 27, 2026

**Milestone:** Closed-beta soundtrack overhaul and regression verification.

- Full Club Futurism soundtrack pass: 16 newly arranged native SNES cues, covering 14 fighter themes, team selection, and victory; 20 music cues in total, including four retained from Beta 14.
- Native audio integration, with a consistent fighter-theme idle mix measured at approximately −22.84 to −22.06 LUFS across the 16 fighters.
- Chess music resumes from its saved position following bouts. The title screen waits silently for 30 seconds before restarting the attract intro. The match-end cue plays once.
- Standard 32-piece matches, persistent HP, 30-second move clock and 60-second bouts; local one- and two-player modes.

### Verification

**38/38 recorded release checks passed.** Snes9x 1.63 and bsnes-mercury v094 Accuracy were used for controller-driven complete matches and rematches, opposite match outcomes, and local two-player coverage. Regression checks included consecutive bouts, board return, KO and time-over, 5,339 exact HUD transfers, the prior 12% HP case, and the former black-screen transition. Audio checks included the chess loop and resume bookmarks, all fighter and team cues, and one-shot victory playback. The offline installer and archived build source reproduced the packaged patch and installed image.

### Artifact fingerprints (SHA-256)

| Artifact | SHA-256 |
| --- | --- |
| Private BPS patch | `723f75b797097c5702055a6505ac3e7ce24a078d05a91c12fd20aa8e68175615` |
| Locally installed image | `02ff2aa1f08ef641b4ad4d700928ee34ef390e03a1092012816b846126a47627` |

### Limitations

No physical Steam Deck or original SNES hardware test was performed for this checkpoint. An exhaustive new visual sweep of all 64 arenas was not performed. This is a closed-beta development milestone, not a public playable release. No affiliation with or endorsement by the original game's rights holders is claimed.
