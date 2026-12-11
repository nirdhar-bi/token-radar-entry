# Token Radar: pre-token protocols ranked by implied value

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/nirdhar-bi/token-radar-entry/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/nirdhar-bi/token-radar-entry/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

An entry for make.fun's token-radar-01 competition. It reads the sealed
DefiLlama snapshot, ranks every pre-token protocol by an implied launch value
derived only from the snapshot's own figures, and renders a static dashboard
(the board, a detail view per protocol, a filter, a signal-map scatter and the
live-token set) with no framework and no network.

## Layout

- main.ts: the program (Node 22, standard library only). Reads the snapshot,
  scores the board, writes board.json and data.js, copies dashboard/ and
  screenshots/, and writes dossier.json via the vendored library.
- lib/model.ts: the scoring model and the board builder. One function scores
  every row; no protocol name is special-cased.
- vendor/makefun-board.ts: the vendored make.fun library that builds the dossier.
- dashboard/: index.html, app.css, app.js. A static page that reads data.js.
- board.json: 200 ranked rows (the whole 40-protocol watchlist plus 160 early
  pre-token rows below the floor), each with an implied value and a farm plan.
- screenshots/: the board, a protocol's detail view and a filtered view.
- dossier.json: the summary the judge reads, built from vendor/makefun-board.ts.
- transcripts/: the agent transcript that built the entry.

## How implied value is computed

    implied = round( tvl_usd x 0.25
                     x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
                     x (0.6 + min(age_days, 1095) / 1095 x 0.4) )

TVL and seven-day growth come from the snapshot; age is the time since the
protocol was first listed. The board covers every watchlist slug and adds the
160 largest pre-token protocols below the $50M watchlist floor. Live-token
protocols are set aside and shown with their market caps.

## Run it

    node main.ts --input <snapshot.json|dir>

or, outside the grader's container:

    mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json

License: MIT (see LICENSE).

---

<sub>Entered on [make.fun](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
