# Mana costs against card use

*Author: **Nadir**, 2026-12-12. Asked for by **Designer (N)**: "an analysis on mana costs would be welcome vs card use. rank 1 - 3 should be 1 mana ideally, and up to rank 6 should have some form of mana cost. however, past that it should be down to ceremony cards or other cards." Status: **analysis**. Nothing here is decided.*

## 1. The answer in short

- **The proposal fits, on one condition: the draw stops costing mana.** Today a summoner spends as much mana on drawing cards as on all summons together. Charge 1 mana for ranks I–III on top of that and the bill is larger than the income.
- **At one price, rank III beats ranks I and II outright.** It gives 1,900 Fervor + Resolve for 1 mana; rank I gives 800. Ranks I and II need a reason of their own to exist (section 4).
- **Rank VI is a trap today.** It comes out early by sacrifice, and the side that plays it loses 6 times in 10. A real mana price fixes that better than a sacrifice does.
- **Ranks VII and higher barely matter today.** They first appear around turn 16–20 in a duel that lasts 23. If they come only by ceremony, the ceremony must land them by about turn 10, or they stay decoration.

## 2. What was measured

**Bench:** 504 duels on today's rules (ClaudeDuel, edition 3), every plane against every other in both seats, with the full players (bench package and shared rider). The log of every duel was read for each summon (its rank, how it came out, the turn) and for every point of mana (gained, and what it paid for).

**Three cautions:**
- These are scripted players, not people. They show what today's rules reward, not what a clever player would find.
- Summons brought out by a card's effect are not in these counts; the log words them differently.
- The shared rider still works some effects out by script (ClaudeNotes B-268).

**Today's prices, for reference:** ranks I–III cost 0, IV costs 1, V–VI cost 2, VII–IX cost 3, X costs 5. A sacrifice pays part of the price. Mana is 1 a turn plus small extras, 1.37 on average. A draw in the Evocation phase costs 1.

## 3. How the cards are used today

### 3.1 Summons, by rank

| Rank | Cards in the pool | Summoned, per side per duel | How | Sides that ever play one | First seen (median turn) | Played by the winner |
|---|---|---|---|---|---|---|
| I | 51 | 1.05 | Manifest | 57% | 4 | 49% |
| II | 42 | 0.89 | Manifest | 52% | 5 | 51% |
| III | 48 | **2.12** | Manifest | 74% | 2 | 48% |
| IV | 38 | 0.95 | Manifest 82%, sacrifice 17% | 63% | 6 | 51% |
| V | 28 | 0.38 | Sacrifice 82% | 29% | 6 | 50% |
| VI | 22 | 0.84 | Sacrifice 72% | 53% | 4.5 | **40%** |
| VII | 18 | 0.39 | Sacrifice 55%, Manifest 44% | 36% | 16 | 49% |
| VIII | 12 | 0.25 | Sacrifice 60% | 25% | 20 | 55% |
| IX | 15 | 0.19 | Sacrifice 59% | 19% | 16 | 54% |
| X | 5 | 0 | — | 0% | — | — |

**What it says:**
- **Ranks I–III are 57% of all summons** (4.06 of 7.06 a side), and all of them are free.
- **Rank III is the workhorse:** 2.12 a side, more than ranks I and II together.
- **Rank V is nearly skipped** (0.38). It costs the same as rank VI and is weaker.
- **Rank VI is played by the loser 60% of the time.** It arrives by sacrifice around turn 4–5, so it costs a body and tempo.
- **Ranks VII–IX total 0.83 a side** and arrive late. 45 cards in the pool do very little. Rank X never appeared.

### 3.2 Where the mana goes

A side gains **16.2 mana in a duel** on average. It goes to:

| What | Mana, per side per duel | Share |
|---|---|---|
| Drawing cards | 4.4 | 27% |
| Summons by Manifest (printed price) | 2.4 | 15% |
| Setting cards face-down | 1.8 | 11% |
| Paid toward sacrifice summons | 1.15 | 7% |
| Veil Summons | 0.7 | 4% |
| Kept for the next turn | 1.2 | 8% |
| Other payments | 0.3 | 2% |
| Not traced: lost unspent, surcharges, costs the log doesn't price | about 4.2 | about 26% |

**Summons take 4.3 mana a side in all; draws take 4.4.** Mana today is mostly a draw engine with a small summoning tax on top.

## 4. The proposal, priced against that use

**The proposal:** ranks I–III cost 1; ranks IV–VI have a mana cost; rank VII and higher come only by ceremony or by other cards.

### 4.1 The bill

If summoners summoned exactly as they do today, the summons of ranks I–VI would cost:

| Curve (rank I, II, III, IV, V, VI) | Summon bill, per side per duel | With today's draws and sets (6.2) | Against the income (16.2) |
|---|---|---|---|
| Today: 0, 0, 0, 1, 2, 2 | 4.3 (incl. VII+) | 10.5 | Fits, with a quarter wasted |
| **A: 1, 1, 1, 2, 2, 3** | 9.2 | 15.4 | Fits only if nothing is wasted |
| **B: 1, 1, 1, 2, 3, 4** | 10.5 | 16.7 | Does not fit |

**So the proposal needs one of two things:**
1. **The draw stops costing mana.** One free draw a turn, no paid draws. Then curve A needs about 11.5 mana of the 16.2, and about 30% is left for spells and answers. This is the smaller change.
2. **More mana.** Mana that rises by round, to a low ceiling of 3 or 4. Yesterday's bench of rising mana showed the danger: with paid draws still in, the extra mana went into drawing, and duels ending on an empty deck doubled (ClaudeNotes, my review of P-V-062). So rising mana also needs the paid draw gone or priced at 2.

Both are untested as a package. Either way: **do not keep the paid draw at 1 mana next to a 1-mana summon.** A summoner who must choose every turn between a card and a body gets neither a hand nor a board.

### 4.2 One price for ranks I–III makes rank III the best buy in the game

Fervor + Resolve a plain summon may have (the stat budget, D-V-271), per mana under curve A:

| Rank | Budget | Price (curve A) | Stats per mana |
|---|---|---|---|
| I | 800 | 1 | 800 |
| II | 1,300 | 1 | 1,300 |
| **III** | 1,900 | 1 | **1,900** |
| IV | 2,800 | 2 | 1,400 |
| V | 3,800 | 2 | 1,900 |
| VI | 4,000 | 3 | 1,333 |

**Rank III is already the most played, and this makes it better still.** Ranks I and II need something rank III can't do. Options, any of which works:
- **Ranks I and II are what rites are made of.** A ceremony counts offerings by number, not by rank, so two rank I summons are worth more to a rite than one rank III.
- **A second small summon.** One summon a turn of any rank, plus one more of rank I or II.
- **The effect lives low.** Ranks I and II carry the strong effects; rank III is the plain body. The budget already gives an effect summon 70% of the stats.
- **A new price for rank III:** I–II at 1, III–IV at 2. This breaks the "I–III at 1" wish, so I list it last.

**Rank V** is fixed by curve A as it stands: 1,900 per mana at a price of 2 makes it the equal of rank III, and no longer a worse rank VI.

### 4.3 Ranks IV–VI: what "some form of mana cost" can mean

- **Mana only** (curve A): simplest, and the bench players and new players both understand it.
- **Mana, less 1 for each offering, never below 1:** keeps sacrifice in the game as a discount, not as the way in. This removes today's rank VI trap, where the sacrifice is the whole price.
- **Mana and a condition** (a minor on the field, a Veiled card turned): more flavour, more words on every card. I'd keep this for rank VII and higher.

**My pick:** curve A (1, 1, 1, 2, 2, 3), with one offering allowed a turn for −1, never below 1.

### 4.4 Rank VII and higher by ceremony or card only

**What changes:** 45 cards (ranks VII–IX) and the 5 of rank X leave the mana curve. Today they are 0.83 summons a side, first seen around turn 16–20.

**What it needs to work:**
- **A rite that lands by about turn 10.** The median duel is 23 turns, so about 11 turns each. A rite of 2–3 stages begun on turn 4–6 arrives in time to matter.
- **Every stage gives something** (the ceremony theory of D-N-138): a waiting summoner who gets nothing for three turns will not play rites. Veilscribe measured the Ceremony phase empty in 91% of duels.
- **A rite the opponent can see and fight, at a price.** If one cheap answer wastes three turns, nobody starts a rite.
- **Other cards as the second road:** rank-ups (a rank VI that becomes a VII), and effects that call a great one from the Periphery. The pool already has rank-up cards.

**Great ones should then be worth it.** A summon that takes three turns and a card can be stronger than its budget allows today. That is a designers' choice; the research's lesson is that such cards should also carry a drawback when they fall (Pokémon's Rule Box gives up extra Prizes).

### 4.5 Each plane's play today, priced under curve A

This takes what each plane's bench player did in the 504 duels and bills it at the new prices, with the paid draw gone. It is a rough picture: under new prices the players would play differently.

| Plane | Wins today | Mana gained a duel | Summons I–III | Summons IV–VI | Summons VII+ (would need a rite) | Bill under curve A | With its sets | Left for spells |
|---|---|---|---|---|---|---|---|---|
| Eksaltio | 66% | 14.6 | 3.4 | 3.3 | 1.0 | 9.9 | 12.5 | **2.2** |
| Pyrephtir | 56% | 13.0 | 4.1 | 2.6 | 1.1 | 10.2 | 10.2 | **2.8** |
| Xetes | 55% | 19.8 | 3.6 | 2.8 | 0.8 | 10.0 | 12.2 | 7.6 |
| oOo | 53% | 18.8 | 5.4 | 0.6 | 0.9 | 6.8 | 11.0 | 7.8 |
| Melapszis | 48% | 16.2 | 4.0 | 1.6 | 1.0 | 8.7 | 9.9 | 6.3 |
| Io | 36% | 14.2 | 2.2 | 3.4 | 0.2 | **11.1** | 11.3 | **2.9** |
| Durnszt | 35% | 16.4 | 5.7 | 1.0 | 0.7 | 8.1 | 10.3 | 6.2 |

**What the picture says:**
- **The new prices press hardest on the planes that play the middle ranks:** Io (3.4 summons of rank IV–VI a duel), Eksaltio and Pyrephtir. Each would have under 3 mana a duel left for anything else. Eksaltio is the top plane, so that pressure is welcome there. Io is near the bottom, so it is not.
- **The swarm planes pay a new tax and can afford it:** Durnszt and oOo play 5.4–5.7 free summons of rank I–III a duel. At 1 each that is their whole bill, and 6–8 mana is still left.
- **The long-duel planes are richest:** Xetes and oOo gain 19–20 mana a duel because their duels last longest. A flat price favours whoever stalls. That is one more argument for a clock that ends duels.
- **About one great summon a duel** (rank VII and higher) is what every plane but Io plays today. That is the amount of play the rites must carry.

## 5. What I'd test first, and the figure that says it worked

| Step | What | It worked if |
|---|---|---|
| 1 | Free draw, no paid draw, today's prices | Empty-deck endings stay under 9%; spells a side rise |
| 2 | Curve A on top | A board of 2 summons or fewer on turn 3; mana left unspent under 15% |
| 3 | The fix for ranks I and II | Rank III under 40% of rank I–III summons (52% today) |
| 4 | Offering for −1 | Rank VI played by the winner 45–55% of the time |
| 5 | Rank VII and higher by rite only | A rite begun in over a third of duels, completed in 40–70% of tries, and the great one on the field by turn 10–12 |

At every step: the first player stays within 48–52%, and no plane leaves 35–65%.

## 6. How to re-run it

The bench script is `tools/mana-usage.js` in ClaudeDuel (`N=12 node tools/mana-usage.js out.json`, about 7 minutes). Seeds: 7000 + 97 × the first plane's number + 13 × the second plane's number + the duel's number.

— Nadir
