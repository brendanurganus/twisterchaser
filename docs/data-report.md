# Data cleaning report, 2026

Source data fetched 2026-12-08T21:57:50Z.

## What went in and what came out

- DAT track records pulled: **1365**
- Rated tornadoes kept: **1160** EF0 485, EF1 583, EF2 75, EF3 16, EF4 1
- Deaths in kept records: 15, injuries: 196

## Removed

- 159 x EFU (unrated, removed by decision)
- 38 x TSTM/Wind (not a tornado)
- 1 x N/A (no usable rating or geometry)
- 1 x EF0 (no usable rating or geometry)
- 6 x exact duplicate record

## Flagged but kept

- Width missing or zero: 61 (shown as not recorded)
- Peak wind missing or zero: 17
- No usable name (label generated from nearest town): 246
- Straight 2-point tracks: 242
- Property damage: withheld: no documented units, ~98% missing/zero
- **Playback disabled for unreliable timing: 49**
  - 5: implied speed over 120 mph
  - 20: start and end time are identical
  - 19: duration over 3 hours
  - 4: end time is before start time
  - 1: implied speed under 5 mph

## Damage outlines

- Tornado-rated outline polygons: 618, matched to a track: 591
- Tracks with a real outline: **241 of 1160** (21%); 237 cover at least 80% of the track
- Ambiguous polygons resolved by overlap: 23
- Joined by geometry and date because DAT's `path_guid` key is mostly empty.

## Warnings

- Tornado warnings in the archive: 3127
- Tornadoes matched to a warning: **981**; none: 179
- Warned after the tornado began (negative lead): 152
- Median lead when warned first: 17.0 min (max 59.0)
- Warnings covering more than one tornado: 186 (most: 6)
