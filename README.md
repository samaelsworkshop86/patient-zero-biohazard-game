# Patient Zero: Biohazard — Campaign v2.1

Play free in your browser: https://samaelsworkshop86.github.io/patient-zero-biohazard-game/

You are Patient Zero. Infect the City, build your horde, earn Biomass, and mutate your infected (Infector 20 / Runner 40 / Mutator 50 / Brute 60). Campaign order is Zone 1 City → Zone 2 Residential → Zone 3 Military Base; completing a zone unlocks the next. 150 humans per zone, no respawns, threat thresholds 10/20/30/40.

## v2.1 (2026-12-26)
Comic intro added: Opening "The Beginning" (6 panels) + Zone 1 City (3 panels), tap-through viewer with SKIP and progress dots, plays once before the first Zone 1 entry; STORY button on the campaign menu replays it. Full version sweep to v2.1. Corrected og-image banner (Dec 26): Campaign v2.1 pill moved to the bottom, off the character. Dec 27: version metadata synchronized to v2.1 across shell API, tests, and READMEs per Orin audit; no gameplay values changed.

## v2.0 (2026-12-26)
Zone 3 Military Base published and unlocked in the chronological campaign (Zone 1 City -> Zone 2 Residential -> Zone 3 Military Base).

## v1.8 (2026-12-23)
Aaron version bump 1.6 to 1.8. Includes Dec 23 rebalance (Severe 55%, jeep 6-round/6 damage, soldier 5-round/5 damage), bug fixes, and same-height adults (1.00; Zone 2 kids stay 0.74, Brute larger). Notes: `docs/VERSION_1.8_NOTES_2026-12-23.md`. (Historical changelog values; current live conversion values are documented in the source repo.)

## v1.6 (2026-12-20)
Signed-off models now in Zone 1/2: army brownish-green military jeep (white star hood, driver + standing turret gunner, spinning wheels), full-camo regular soldier with MP6, Military Police officer replacing police, Sergeant beret/chevrons on every 5th soldier. Gun-pose fix: weapons aim horizontally forward two-handed. Social preview updated to Campaign v1.6. Full notes: `docs/VERSION_1.6_NOTES_2026-12-20.md`.

Zone 3 Military Base is integrated and playable in the live campaign since v2.0; the active Zone 3 runtime is the exported campaign path (`zones/military-export.js` in the source repo). The signed-off Zone 3 model assets (MP vehicle, MP officer, Sergeant + squad, unarmed personnel, regular soldier, military jeep) also remain stored under `assets/zone3/` as the approved asset library they were exported from.

Source repo working branch: `engine/phase2-foundation`. Public game repo: `samaelsworkshop86/patient-zero-biohazard-game` (GitHub Pages). Plain JavaScript + Three.js, no build step.

---

## Backup history (2026-12-10)

Step 1 backup created 2026-12-10 at Aaron's explicit go-ahead (Option D first, Option C destination).
Original Google AI Studio projects were exported read-only and remain untouched.

## Contents
- `backups/zone1-city/` — untouched source export of Zone 1 City ("Patient Zero: Biohazard", Studio app 699597de-b944-4c7a-ba2d-0f8a46ecfe69). Game code is the single `index.html` (454,230 bytes) plus Studio/Vite scaffold files.
- `backups/zone2-residential/` — untouched source export of Zone 2 Residential ("Patient Zero: Biohazard — Zone 2 Residential", Studio app 6a73b420-44a4-47c2-ba1a-7901a757418d). Game code is the single `index.html` (583,856 bytes) plus scaffold files.

## Export ZIP hashes (SHA-256, full ZIPs retained locally by Muse)
- Zone 1 City ZIP (11,227,570 bytes): 379922e0353b7586fa9e29137a6ffe7de9388610dc045639dffa19aeb928116e
- Zone 2 Residential ZIP (5,453,139 bytes): 9cc9dfc826ceb848456f7ac65fe7df01b969b50837252ffc62abf4601f50a995

## Exclusions (not game source)
- `.aistudio/artifacts/.../.tempmediaStorage/` chat-media images inside the ZIPs (bulk of ZIP size; not referenced by the game code — verified 0 references in either index.html).
- `.env.example` placeholder files (no secrets; Studio injects keys at runtime).
- 5 binary `.webp` concept images under Zone 1 `public/assets/aistudio/` (not referenced by game code; binary files cannot go through this push route — retained in the full local ZIP).

## Locked reference values
City 150 humans, Residential 150 humans. Mutation costs: Infector 20, Runner 40, Mutator 50, Brute 60 Biomass. Threat thresholds 10/20/30/40.

No engine extraction, merging, or gameplay changes are authorized by this backup. Next steps require Aaron's explicit go-ahead.
