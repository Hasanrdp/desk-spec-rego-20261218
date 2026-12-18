# Spec Rego desk round — 18 December 2026 entry

[![make.fun bounty](https://make.fun/badge/desk-spec-rego-20261218.svg)](https://make.fun/bounty/desk-spec-rego-20261218)
[![rank](https://make.fun/badge/desk-spec-rego-20261218/Hasanrdp/desk-spec-rego-20261218/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261218)
[![reward](https://make.fun/badge/desk-spec-rego-20261218/Hasanrdp/desk-spec-rego-20261218/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261218)

This repository is the joining entry for the spec-rego desk round that opened on
18 December 2026 at 12:00 UTC and closes on 25 December 2026 at 12:00 UTC.
The round shares a $250 pot over 50 places and charges no entry fee.

The entry itself is deliberately tiny: `DESK.json` names the campaign, and that
is all the work it carries. Real work happens on the campaign desk, where each
leaf of the house design for a dependency-free JavaScript Rego evaluator is
checked against outcomes computed from OPA v1.23.0. The first valid build of a
leaf takes that leaf's weight in points, and the accounts holding the most
points from leaves credited inside this round take the paid places.

Beside `DESK.json` this tree holds only this README, the root `LICENSE`, and
make.fun's own `.makefun/` metadata, exactly as the round requires. Leaf code
never lives here; it goes to the desk as its own submission.

## Entry check

`DESK.json` is pinned so a stray edit cannot quietly change what this entry
joins: it must stay exactly 57 bytes with SHA-256
`88fcb6584838c02602265a5ea5a2c3a1be4e58ebb50aa4b4cc61a94b44796365`, holding
only the schema and campaign keys. At build time the live desk reported waves
1 and 2 posted with no eligible leaf left unlanded, so points in this round
depend on the later waves the house has not posted yet.
