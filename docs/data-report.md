# Data cleaning report, 2026

Source data fetched 2027-01-01T18:16:34Z.

## What went in and what came out

- DAT track records pulled: **1413**
- Rated tornadoes kept: **1210** EF0 499, EF1 613, EF2 79, EF3 18, EF4 1
- Deaths in kept records: 16, injuries: 239

## Removed

- 158 x EFU (unrated, removed by decision)
- 37 x TSTM/Wind (not a tornado)
- 1 x N/A (no usable rating or geometry)
- 1 x EF0 (no usable rating or geometry)
- 6 x exact duplicate record

## Flagged but kept

- Width missing or zero: 58 (shown as not recorded)
- Peak wind missing or zero: 17
- No usable name (label generated from nearest town): 248
- Straight 2-point tracks: 250
- Property damage: withheld: no documented units, ~98% missing/zero
- **Playback disabled for unreliable timing: 53**
  - 5: implied speed over 120 mph
  - 22: start and end time are identical
  - 21: duration over 3 hours
  - 4: end time is before start time
  - 1: implied speed under 5 mph

## Damage outlines

- Tornado-rated outline polygons: 669, matched to a track: 641
- Tracks with a real outline: **260 of 1210** (22%); 256 cover at least 80% of the track
- Ambiguous polygons resolved by overlap: 23
- Joined by geometry and date because DAT's `path_guid` key is mostly empty.

## Warnings

- Tornado warnings in the archive: 3234
- Tornadoes matched to a warning: **1025**; none: 185
- Warned after the tornado began (negative lead): 161
- Median lead when warned first: 17.0 min (max 59.0)
- Warnings covering more than one tornado: 192 (most: 6)
