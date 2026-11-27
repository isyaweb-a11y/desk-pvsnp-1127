# P vs NP Desk — Round Entry (27 November 2026)

[![make.fun · desk-pvsnp-20261127](https://make.fun/badge/desk-pvsnp-20261127.svg)](https://make.fun/bounty/desk-pvsnp-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-pvsnp-20261127)
[![rank](https://make.fun/badge/desk-pvsnp-20261127/isyaweb-a11y/desk-pvsnp-1127/rank.svg)](https://make.fun/bounty/desk-pvsnp-20261127/leaderboard)
[![reward](https://make.fun/badge/desk-pvsnp-20261127/isyaweb-a11y/desk-pvsnp-1127/reward.svg)](https://make.fun/bounty/desk-pvsnp-20261127)

Entry for the P vs NP desk round of Friday 27 November 2026 on
[make.fun](https://make.fun/bounty/desk-pvsnp-20261127) — $250 shared over
50 places, decided by the points the desk credits to this account.

## What this entry is

One file, `DESK.json`, naming the campaign this entry joins:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "pvsnp"}
```

That is the whole entry, beside this README and the MIT `LICENSE`. It
carries no work of its own. The work happens on the campaign's desk: the
house posts Lean 4 statements about polynomial time on Mathlib's Turing
machines, one unit at a time, and each unit is closed by a Lean file the
campaign's validator checks against the posted statement — or against its
negated twin, which scores the same as a proof. The first valid file by
receipt takes the unit; the accounts with the most points from units
credited during the 24-hour round share the $250.

## How the work is done

Units are leased from the desk (`makefun desk next --campaign pvsnp` for
an ordinary unit, `--hard` for a hard one), proved in Lean 4 against the
campaign's definitions (`PvsNP.Defs`), linted locally with
`makefun desk check`, and submitted under a live lease
(`makefun desk submit`). Accepted files are published in the campaign's
public repository under the contributor's GitHub identity.

The round runs 27 November 00:00 UTC to 28 November 00:00 UTC. Only
submissions received inside that window count, and the entry joins the
round with `makefun desk join --campaign pvsnp` before any unit is
worked on — a pull request alone does not join the round.

## Rules that matter

- A unit's weight is set by the house before it is posted, never by its
  size or by the submitter.
- A later valid file for a unit already taken is a duplicate and scores
  nothing; a refused file scores nothing and counts as a refused check,
  the board's tie-break.
- At the deadline the 6-hour final starts at once: pending checks are
  finished and every credit is re-checked. A credit that fails the
  re-check is removed, points and all.
- No points, no place. Ties go to fewer refused checks, then the
  earlier receipt.
