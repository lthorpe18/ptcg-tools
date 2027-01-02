# First Meta review · 2 January 2027

Private preview source commit b67791e4cdbd9791c8c195bd42715be483c1e190. Private deployment succeeded. No main branch, live application, account, database, or sync changes.

## Shipped for review

- Four labelled tabs. Meta works. The remaining tabs describe their planned scope.
- Overall opens on the blended forecast. IRL and Online show observed field share. Inspect trends by date, sort by share or change, search a deck and open its evidence. Desktop uses two panes.
- Tournament sheets expose individual fields, available standings and links to Limitless. Las Vegas has all eight list links. Online has 36 events with some top finishes, 33 complete.
- A static PWA shell bundles sprites and public data. Public shell caching is separate from any account state.

## Data contract and verification

Source [ptcg-tools](https://github.com/lthorpe18/ptcg-tools/tree/5750219ee3b1c935e85db02fb94223eeb83dbbd1), release 3aae4dc6bfa76ae721e5, prediction-029c606fb2bfbf16abfd, blended-v2.1. TEF–DLR. Fixed snapshot. Overall uses 30% Las Vegas (2,829 classified of 2,876) and 70% subsequent eligible online (17,142 of 17,758 across 131 events). Compare cumulative snapshots seven days apart. IRL compares major weekends.

Run in the preview checkout with the pinned upstream at ../ptcg-tools-main

    python3 scripts/extract.py ../ptcg-tools-main
    node tests/audit.mjs ../ptcg-tools-main/v2-preview/data/meta/release

Independent audit passed for checksums, 145 forecast variants, 132 contributing events, 6,008 directional online matchups and observed records. The audit caught six deliberately corrupted inputs. No reconstructed IRL matchup records or doubled online mirrors. Online rate is wins divided by all paired results. Forecast quality remains unvalidated.

Rendered in Chromium at 375, 390 and 430 CSS pixels and desktop. Exercised source switching, search, drill-down, event sheets, individual field and back navigation. Physical Safari, VoiceOver, home-screen installation and offline recovery still need testing.

## Review boundary

Review Meta density, default forecast, chart usefulness and event navigation before expanding the remaining tabs. Follow up on automatic release refresh, format changes, historical selection, grouped variants and card-count trends. The initial adapter only accepts settled same-format forecasts. Keep production data untouched.
