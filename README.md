# Super Chess Fighter II

Public development log for an experimental chess/fighting-game project by Shael Riley. This repository documents milestones and verification results; it does not distribute a game or any cartridge images, patches, soundtrack files, or proprietary assets.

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
