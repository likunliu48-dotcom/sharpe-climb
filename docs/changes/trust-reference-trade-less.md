# Trust the reference book more, trade less

The head's layers each re-decide part of the book the previous layer already
settled, and pay costs for the disagreement. This change moves every layer
one step toward trusting the slower, cheaper opinion:

- `joint-book.js`: REFERENCE 55 → 110, so the final joint book stays closer
  to the reference book instead of re-trading toward its own opinion.
- `execution.js`: BAND 1.4 → 3.0, a wider no-trade band in execution.
- `index.js`: OUTER_HEAD_W 0.3 → 0.4 and ANCHOR_W 0.35 → 0.45, more weight
  on the baseline/anchor sleeves against the challenger; PRIM_GAMMA
  11.6 → 14.5, a more risk-averse primary QP.
- `challenger.js`: CHAL_GAMMA 3.5 → 2.5, so the challenger sleeve that
  remains is sized by its own conviction rather than shrunk twice.

Public samples (tools/backtest.mjs, 32 paths, in-sample): candidate Sharpe
about 6.94 vs head 6.70, Δ about +0.24, positive on both 16-path halves
(about +0.22 / +0.28), Δ at double costs about +0.33, turnover about 0.96x
the head's, mean gross about 0.56. The direction of every knob is the same
(less churn, more trust in the reference), which is the reason to believe
some of the gain is structural rather than sample noise; the size on hidden
paths is uncertain and may not clear the margin.
