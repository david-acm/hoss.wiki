# Load test summary

How many tables Hoss holds on the larger staging sizes, and what a game costs. Every load run posts its raw numbers on [#99](https://github.com/david-acm/hoss/issues/99) automatically; this page is the summary, updated by hand from those comments ([how](https://github.com/david-acm/hoss/blob/main/docs/staging.md#the-wiki-summary)).

Last updated: 2026-12-22, from the ramp results on [#405](https://github.com/david-acm/hoss/issues/405#issuecomment-7963715580).

## Tables held per size

Scenario S2: 5 tables to start, +5 tables a minute, up to 20 minutes (about 100 tables). "Saturates" means the database at 90% DTU or more. The "push payload" column is the #405 what-if branch (`claude/hoss-push-payload-whatif`, PR #407), which applies a push's view instead of always re-reading; "main" is today's code.

| Size | Database | App | Saturates at (push payload) | Saturates at (main) | Card play p50 / p95 | Bot lateness p50 / p95 |
|---|---|---|---|---|---|---|
| s0 | S0, 10 DTU | 0.5 vCPU | ~25 tables | not run | 1.5 s / 2.9 s | 4.4 s / 12.5 s |
| s1 | S1, 20 DTU | 0.5 vCPU | ~45 tables | ~35-40 tables | 687 ms / 1.5 s | 1.0 s / 5.4 s |
| s2 | S2, 50 DTU | 0.5 vCPU | not reached (90% at 100 tables) | ~95-100 tables | 96 ms / 332 ms | 0 / 0.3 s |
| s1-bigger-cpu | S1, 20 DTU | 1 vCPU | ~45 tables | not run | 593 ms / 1.35 s | 0.8 s / 4.4 s |

What it shows:
- **The database is the limit up to S1.** More app CPU changes nothing there: the app used 0.13-0.33 cores.
- **On S2 the app is the limit,** on main and on the push-payload branch alike: the 0.5 vCPU app is full from about 80 tables.
- **The push-payload change helps less as the tier grows.** S1 gains about 15-25%, and S2 is about the same as main.
- **Errors appear only past saturation.**

## Cost per game

Estimated on 2026-12-22 from the runs above, with the database and app fully used:

| Size | Cost per game |
|---|---|
| s1 (S1) | about $0.0005 |

## Runs

Newest first. Each row comes from the "Row for the wiki's load-test summary" in the run's comment on #99. The runs below predate those comments, so their rows are written from #405, and `?` marks what #405 doesn't say. A `+` on the DTU means at least that much: #405 gives the reading where the database saturated, not the run's peak.

| Date | Run | Ref @ commit | Switches | Scenario | Size | Tables | Duration | Ran | Peak DTU | Card play p50 / p95 | Bot lateness p50 / p95 | Errors |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-22 | [51144972799](https://github.com/david-acm/hoss/actions/runs/51144972799) | `claude/hoss-push-payload-whatif` | push payload: applied when safe (#405) | S2 | s0 | 5, +5/min | 00:20:00 | full | 99% | 1.5 s / 2.9 s | 4.4 s / 12.5 s | 3 of 25,178 |
| 2026-12-22 | [51135935286](https://github.com/david-acm/hoss/actions/runs/51135935286) | `claude/hoss-push-payload-whatif` | push payload: applied when safe (#405) | S2 | s1-bigger-cpu | 5, +5/min | 00:20:00 | ? | 92%+ | 593 ms / 1.35 s | 0.8 s / 4.4 s | 0 |
| 2026-12-22 | [51122876628](https://github.com/david-acm/hoss/actions/runs/51122876628) | `claude/hoss-push-payload-whatif` | push payload: applied when safe (#405) | S2 | s2 | 5, +5/min | 00:20:00 | ? | 90% | 96 ms / 332 ms | 0 / 0.3 s | 0 |
| 2026-12-22 | [51115927509](https://github.com/david-acm/hoss/actions/runs/51115927509) | `claude/hoss-push-payload-whatif` | push payload: applied when safe (#405) | S2 | s1 | 5, +5/min | 00:20:00 | ? | 89%+ | 687 ms / 1.5 s | 1.0 s / 5.4 s | 0 |
| 2026-12-22 | [51107767640](https://github.com/david-acm/hoss/actions/runs/51107767640) | `claude/hoss-push-payload-whatif` | push payload: applied when safe (#405) | S2 | s0 | 5, +5/min | 00:20:00 | early (p95 over 5 s, minute 8) | ? | 1.4 s / 3.9 s | 1.4 s / 7.3 s | 0 |
| 2026-12-22 | [51063727057](https://github.com/david-acm/hoss/actions/runs/51063727057) | `main` | none | S2 | s1 | 5 → 100 | ? | ? | 92-100% from ~35 tables | ? | ? | ? |
| 2026-12-22 | [50963560149](https://github.com/david-acm/hoss/actions/runs/50963560149) | `main` | none | ? | s1 | 10 | ? | ? | 40% | ? | ? | ? |
