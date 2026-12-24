How strong the Hard and Medium bots are, what we tried to make them stronger, and what worked. This page is a summary, updated by hand. The bots' design is in [ADR 0003](https://github.com/david-acm/hoss/blob/main/docs/decisions/0003-bots.md).

Last updated: 2026-12-24. The tests ran on Dec 23 and 24 against `main` at [`833e361`](https://github.com/david-acm/hoss/commit/833e361).

## In short

- **Hard wins about 91% of its games against Medium** and loses about 17.5% of the bids it wins.
- **Bidding bolder is the biggest gain,** up to 95.4%, but Hard then loses about 26% of its bids.
- **More guesses for each card is a small gain at almost no cost:** 91.8%, up from 90.9%.
- **Two ideas won no more games:** more guesses for each bid, and a Medium that notices when a player is out of a suit.
- **Every result is bot against bot.** None of it was measured against people.
- **None of these experiments is in Hoss.** No version has been chosen to build.

## The bots

| Bot | How it decides |
|---|---|
| Easy | A random legal move. Its bids lean towards passing and low numbers. |
| Medium | Rules of thumb, such as drawing trumps when its side has the bid, not beating its partner, and winning as cheaply as it can. It remembers the cards played. It ignores the score and doesn't notice when a player is out of a suit. |
| Hard | Guesses the hidden cards many times, plays each guess out with Medium's rules, and takes the choice that does best. It makes 60 guesses for a bid and 40 for a card. It ignores the score too. |

## How the tests are played

- Two bots of one kind play two of another. Every shuffle is played twice, once from each side of the table, so neither pair gets better cards.
- **Win rate** is the share of games won. Two equal bots win 50% each.
- **Margin** is the average number of points a pair finishes ahead by.
- **Lost bids** is the share of the bids a pair won and then didn't make (it was set).
- **±** is a 95% range, in percentage points. A difference smaller than its range may be luck.
- Where we had to pick a setting, the final numbers come from fresh shuffles that weren't used to pick it.
- Today's Hard scores slightly differently from test to test because the shuffles differ, so compare each result only with the baseline beside it.

## Dec 16: fewer lost bids, fewer wins

[Commit `fedde32`](https://github.com/david-acm/hoss/commit/fedde32) changed three things about how Hard bids:

| | Before | After |
|---|---|---|
| Bids higher than it needs to when at least this sure | 60% | 75% |
| Passes when the lowest bid would average less than | -0.5 points | 0 points |
| Guesses about hidden cards | ignore the bidding | fit what others bid or passed |

The result, over 1,000 games for each pairing:

| | Before | After |
|---|---|---|
| Wins against Medium | 96.0% | 92.2% |
| Lost bids against Medium | 24.7% | 16.8% |
| Lost bids, Hard against Hard | 30.7% | 23.0% |

Hard gave up some wins to stop losing a quarter of its bids. The three changes were measured together, so we don't know how much each one cost or saved.

Later, [commit `9d11a4b`](https://github.com/david-acm/hoss/commit/9d11a4b) (Dec 20) made the guesses in the Hoss exchange fit the bidding too.

## Test 1: more guesses for each bid

**No more wins.** Each setting played the same 8,000 games against Medium.

| Guesses for a bid | Wins | Margin | Lost bids | Average time for a bid |
|---|---|---|---|---|
| 60 (today) | 7,301 (91.3%) | +19.4 | 17.3% | 1.7 ms cloud, 1.1 ms Mac |
| 120 | 7,309 (91.4%) | +19.4 | 16.5% | 3.4 ms cloud |
| 600 | 7,309 (91.4%) | +19.4 | 15.9% | 9.0 ms Mac |

- **Wins:** 8 more in 8,000 is luck. The ranges run from about 0.5 points worse to 0.7 better.
- **Lost bids:** the drop is more than luck at both settings, but it doesn't turn into wins. At 600, Hard also wins about 3% fewer bids, which may be why.
- **Against Easy:** every setting won all 2,000 games.

## Test 2: more guesses for each card

**A small gain that is more than luck.** Each setting played 20,000 fresh games against each opponent. "Only when close" keeps guessing while the two best cards are too close to call.

| Guesses for a card | Average guesses | Wins against today's Hard | Wins against Medium | Lost bids against Medium |
|---|---|---|---|---|
| 40 (today) | 40 | 50% by design | 90.9% | 17.6% |
| 58 for every card | 58 | 51.0% ±0.3 | 91.1% | 17.2% |
| Only when close, up to 160 | 58 | 52.2% ±0.3 | 91.4% | 16.8% |
| 181 for every card | 181 | 52.6% ±0.4 | 91.8% | 16.5% |
| Only when close, up to 640 | 181 | 53.2% ±0.4 | 91.9% | 16.4% |

- **Against Medium,** on the same shuffles, 181 for every card gains 0.8 points (±0.3), and guessing up to 640 when close gains 1.0 (±0.3).
- **Most of the gain comes from guessing more,** not from spotting close calls. Played against each other, "only when close, up to 640" won 50.3% (±0.3) against 181 for every card.
- **Time for a card:** 0.06 ms on average today, 0.22 ms with 181 for every card, and 0.33 ms with up to 640 when close. The slowest took 5.8 ms, with up to 640. A bot already pauses 1.1 to 1.5 seconds before it moves.
- **The same idea did nothing for bids** (50.4% ±0.4 against today's Hard) or for the Hoss exchange, which was tried only while picking settings.

## Test 3: more or less risk, depending on the score

**Stronger, but only by bidding bolder.** Today Hard compares averages. In this test it compares `average + k × standard deviation`. A positive `k` favors a gamble, a negative `k` favors the safe choice, and 0 is today's bot. `k` moves with the score and reaches its full value at a 10-point gap.

| Version (`k` when ahead / level / behind) | Wins against today's Hard | Lost bids | Wins against Medium | Lost bids |
|---|---|---|---|---|
| Today's Hard (0 / 0 / 0) | 50% by design | about 24% | 91.0% | 17.6% |
| Bolder only when behind (0 / 0 / +0.3) | 53.5% ±0.6 | 28.0% | 93.0% | 19.3% |
| Equally bold always (+0.3) | 56.0% ±0.6 | 34.1% | 95.0% | 27.1% |
| Bold always, most when behind (+0.2 / +0.3 / +0.4) | 56.8% ±0.6 | 34.8% | 95.4% | 26.3% |

These are fresh shuffles: 12,000 to 16,000 games against today's Hard, and 20,000 against Medium. Against Medium the three versions gain 2.0 (±0.3), 4.0 (±0.4) and 4.4 (±0.4) points.

- **Playing safe when ahead hurts.** That version won 46.4% (±0.9) of 6,000 games against today's Hard while we were picking settings.
- **The first idea, safe when ahead and bold when behind, gained nothing:** 49.8% (±0.8) of 8,000 fresh games.
- **The score itself matters little.** The last version won 51.3% (±0.4) of 24,000 games against the equally bold one.
- **It only helps in the bidding.** Using `k` to choose cards made Hard slightly worse, so the table's versions use it only for bids and trump.
- **The nightly limit:** `BotStrengthShould` fails when Hard loses 18% or more of its bids against Medium. All three versions lost more than that here.

The two boldest versions mostly bring back the trade that the Dec 16 change moved away from.

## Test 4: a Medium that notices when a player is out of a suit

**No help.** Each version played the same 16,000 fresh games against today's Hard. Only the card play changed.

| Medium | Wins against Hard | Margin |
|---|---|---|
| Today's Medium | 1,428 (8.9%) | -19.28 |
| With the careful rules | 1,434 (9.0%) | -19.27 |
| With every rule we tried | 1,395 (8.7%) | -19.43 |

- **The careful rules** stop drawing trumps once both opponents are out of them, and first cash the winners that nobody can trump. Their 6 extra wins are luck. They changed about one card in every three games.
- **Every rule together** won no more games, and its margin was slightly worse.
- **Against today's Medium,** the careful rules won 50.1% (±0.1) of 20,000 games.
- **Bidding looks like Medium's bigger weakness.** With Hard's full card play but its own bids, Medium still won only 14.6% (±1.0) of 4,000 games. Today's Medium won 8.7% of the same games.
- **Other rules** could do better than the ones we tried.

## Timed only: alpha-beta search

Today each guess is played out with Medium's rules. Alpha-beta would play each guess perfectly, as if everyone could see every hand. We timed it once with a small throwaway program and **never tested whether it wins more games.**

| | Today | Alpha-beta | |
|---|---|---|---|
| A card | about 0.08 ms | about 8 ms | about 100 times |
| A bid | about 0.7 ms | about 150 ms | about 200 times |

It took 2 ms or less for a card in the last three or four tricks, so that is the cheapest place to try it. These times come from a different program than the ones above, so don't compare the two.

## What this says about people

Nothing yet. "91%" is two Hard bots against two Medium bots, not a forecast for Hard against people. Medium was written to play like a sensible person, but nobody has compared it with real players. A person may also have a Hard bot as a partner, which none of these tests cover.

## Still open

- **What to build, if anything.** The suggestion so far is about 180 guesses for every card, which changes one number (`PlaySamples` in `HardBot.cs`). "Bolder only when behind" could follow, if the nightly limit on lost bids is raised.
- **Both together.** More guesses for each card and bolder bids were never tested as one bot.
- **Hoss's own tests.** The nightly strength tests passed with 600 guesses for a bid. Neither they nor the rest of the suite have run with the changes from tests 2, 3 and 4.
- **The live server.** All times are from a Mac or an idle cloud computer, not from the server with many tables.
- **Never tested:** alpha-beta in the last few tricks, and any of these bots against people.