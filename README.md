# Super Chess Fighter II

Public development log for an experimental chess/fighting-game project by Shael Riley. This repository documents milestones and verification results; it does not distribute a game or any cartridge images, patches, soundtrack files, or proprietary assets.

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
