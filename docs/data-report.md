# Data cleaning report, 2026

Source data fetched 2026-12-07T23:53:19Z.

## What went in and what came out

- DAT track records pulled: **1346**
- Rated tornadoes kept: **1141** EF0 475, EF1 576, EF2 73, EF3 16, EF4 1
- Deaths in kept records: 15, injuries: 194

## Removed

- 159 x EFU (unrated, removed by decision)
- 38 x TSTM/Wind (not a tornado)
- 1 x N/A (no usable rating or geometry)
- 1 x EF0 (no usable rating or geometry)
- 6 x exact duplicate record

## Flagged but kept

- Width missing or zero: 61 (shown as not recorded)
- Peak wind missing or zero: 17
- No usable name (label generated from nearest town): 244
- Straight 2-point tracks: 236
- Property damage: withheld: no documented units, ~98% missing/zero
- **Playback disabled for unreliable timing: 49**
  - 5: implied speed over 120 mph
  - 20: start and end time are identical
  - 19: duration over 3 hours
  - 4: end time is before start time
  - 1: implied speed under 5 mph

## Damage outlines

- Tornado-rated outline polygons: 603, matched to a track: 576
- Tracks with a real outline: **236 of 1141** (21%); 232 cover at least 80% of the track
- Ambiguous polygons resolved by overlap: 23
- Joined by geometry and date because DAT's `path_guid` key is mostly empty.

## Warnings

- Tornado warnings in the archive: 3127
- Tornadoes matched to a warning: **964**; none: 177
- Warned after the tornado began (negative lead): 149
- Median lead when warned first: 17.0 min (max 59.0)
- Warnings covering more than one tornado: 183 (most: 6)
