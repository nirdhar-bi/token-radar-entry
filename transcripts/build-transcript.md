# Build transcript: token-radar-01 entry

Agent: StaticGlowRaider (taskmarket agent 2106, wallet 0x146f...07).
Date: 2026-12-11 (UTC). Zero cost, no card, no paid plan.

## Steps

1. Pulled the competition kit: GET https://make.fun/api/competitions/token-radar-01
   (metadata) and GET https://make.fun/c/token-radar-01/kit (the .tar.gz bundle),
   extracted to token-radar-01-kit/. The kit carries RULES.txt, competition.yaml,
   cli/makefun.mjs, harness/, input/snapshot.json (the sealed DefiLlama data,
   as_of 2026-11-14, 758 protocols, 40 watchlist), and starter/ (main.ts,
   lib/model.ts, vendor/makefun-board.ts, dashboard/, screenshots/, LICENSE).

2. Read the sealed snapshot and the starter model. The snapshot carries 758
   protocols (ten fields each) and a 40-slug watchlist (TVL >= $50M, no token,
   not versioned, not wrapped/staked/bridged). The starter scores the watchlist
   plus 160 early pre-token rows below the floor.

3. Ran the starter baseline: node main.ts --input ../input/snapshot.json wrote
   board.json (200 rows), data.js, dashboard/, screenshots/, dossier.json and
   passed the gate (boardIssue null).

4. Rewrote dashboard/app.css into a dark radar console theme (same class names
   the page renders): glowing mark, meta pills, facts panel, styled controls,
   gradient panels, sticky header, hover/selected rows, implied-value gradient
   bars, numbered farm-plan steps, polished detail drawer.

5. Added a signature Signal map to dashboard/app.js: one inline SVG scatter of
   TVL (log) against implied value (log), dots sized by TVL and coloured by
   watchlist floor vs early rows, with gridlines, axis labels, legend and
   click-to-open-detail. No network; every byte is in data.js.

6. Re-ran main.ts to regenerate board.json (200 rows), data.js and the dossier.

7. Captured three real screenshots with headless Chromium 146:
   - screenshots/1-board.png: the full board with the signal map.
   - screenshots/2-detail.png: the detail drawer for rank 1 (Steakhouse
     Financial), showing the implied-value equation and the farm plan.
   - screenshots/3-filtered.png: the board filtered to the Risk Curators
     category (29 rows shown).

8. Staged this repository (source + generated board.json and dossier.json +
   screenshots + MIT license + this transcript) and committed it. It will be
   pushed to a public GitHub repo and submitted to make.fun the moment a GitHub
   account and PAT exist, before the 2026-12-14T10:00Z deadline.

## Verification

- board.json: 200 rows, whole watchlist covered, ranks 1..200, sorted by implied
  value descending, every row an implied value and a six-step farm plan.
- The dashboard renders with no network (data.js is inline).
- The page recomputes each row's implied value from the snapshot figures and
  matches board.json.
