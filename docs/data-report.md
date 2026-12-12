# Data cleaning report, 2026

Source data fetched 2026-12-12T03:26:23Z.

## What went in and what came out

- DAT track records pulled: **1391**
- Rated tornadoes kept: **1186** EF0 493, EF1 597, EF2 78, EF3 17, EF4 1
- Deaths in kept records: 15, injuries: 232

## Removed

- 159 x EFU (unrated, removed by decision)
- 38 x TSTM/Wind (not a tornado)
- 1 x N/A (no usable rating or geometry)
- 1 x EF0 (no usable rating or geometry)
- 6 x exact duplicate record

## Flagged but kept

- Width missing or zero: 61 (shown as not recorded)
- Peak wind missing or zero: 17
- No usable name (label generated from nearest town): 250
- Straight 2-point tracks: 246
- Property damage: withheld: no documented units, ~98% missing/zero
- **Playback disabled for unreliable timing: 51**
  - 5: implied speed over 120 mph
  - 20: start and end time are identical
  - 21: duration over 3 hours
  - 4: end time is before start time
  - 1: implied speed under 5 mph

## Damage outlines

- Tornado-rated outline polygons: 643, matched to a track: 616
- Tracks with a real outline: **251 of 1186** (21%); 247 cover at least 80% of the track
- Ambiguous polygons resolved by overlap: 23
- Joined by geometry and date because DAT's `path_guid` key is mostly empty.

## Warnings

- Tornado warnings in the archive: 3133
- Tornadoes matched to a warning: **1005**; none: 181
- Warned after the tornado began (negative lead): 156
- Median lead when warned first: 17.0 min (max 59.0)
- Warnings covering more than one tornado: 188 (most: 6)
