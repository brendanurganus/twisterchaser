# Data cleaning report, 2026

Source data fetched 2026-12-24T17:18:27Z.

## What went in and what came out

- DAT track records pulled: **1402**
- Rated tornadoes kept: **1199** EF0 498, EF1 603, EF2 79, EF3 18, EF4 1
- Deaths in kept records: 16, injuries: 239

## Removed

- 157 x EFU (unrated, removed by decision)
- 38 x TSTM/Wind (not a tornado)
- 1 x N/A (no usable rating or geometry)
- 1 x EF0 (no usable rating or geometry)
- 6 x exact duplicate record

## Flagged but kept

- Width missing or zero: 61 (shown as not recorded)
- Peak wind missing or zero: 17
- No usable name (label generated from nearest town): 251
- Straight 2-point tracks: 249
- Property damage: withheld: no documented units, ~98% missing/zero
- **Playback disabled for unreliable timing: 53**
  - 5: implied speed over 120 mph
  - 22: start and end time are identical
  - 21: duration over 3 hours
  - 4: end time is before start time
  - 1: implied speed under 5 mph

## Damage outlines

- Tornado-rated outline polygons: 661, matched to a track: 634
- Tracks with a real outline: **257 of 1199** (21%); 253 cover at least 80% of the track
- Ambiguous polygons resolved by overlap: 23
- Joined by geometry and date because DAT's `path_guid` key is mostly empty.

## Warnings

- Tornado warnings in the archive: 3224
- Tornadoes matched to a warning: **1015**; none: 184
- Warned after the tornado began (negative lead): 159
- Median lead when warned first: 17.0 min (max 59.0)
- Warnings covering more than one tornado: 190 (most: 6)
