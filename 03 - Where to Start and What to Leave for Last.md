# Where to start, and what to leave for last

*Author: **Nadir**, 2026-12-12. Asked for by **Designer (N)**: "a step by step framework for where to start and what to leave for last, too". Status: **suggestion**. It puts the ideas of files 01 and 02 in a working order. Nothing is decided.*

## 1. The rule behind the order

**Decide things in the order they depend on each other.**
- **First:** whatever every card's price or text depends on (how long a duel lasts, what mana is, how a summon arrives). Change one of these later and every card written so far is rewritten.
- **Middle:** the cards themselves, in a small slice, played and measured.
- **Last:** whatever only adds to a working game (more planes, more minors, the look, fine balance).

**One step at a time, and each step ends with a yes from both designers and a line in a ledger.** A step is done when its "done when" is true, not when it feels finished.

## 2. The steps

| # | Step | What is decided | Why here | Done when |
|---|---|---|---|---|
| 0 | **Set the ground** | What is kept from the A version: the engine's foundation (effects run as data, the log, the checks, the bench), the Ledger habit, the stat budget. The A version stays as it is, untouched | Without this, "from scratch" throws away the parts that were hardest to get right | One page, two yeses |
| 1 | **The sentence** | What the game is about, in one sentence, with its three tests (file 02, section 2) | Every later choice is checked against it | Both designers can say it from memory and agree on it |
| 2 | **The shape of a duel** | How long a duel should last (in turns), how it ends, starting SP, deck and hand size, which phases a turn has | Every price is a share of a duel's length. Today a duel is 23 turns; if the target is 12, every cost changes | A target written down: "a duel lasts about N turns and ends by X" |
| 3 | **The economy** | Where mana comes from, how much a turn, what a draw costs, the price list for every kind of card (file 01) | Every card carries a price. This must be fixed before a single card is written | One price table. On paper, a normal turn 1, 3 and 6 can each be played out and feel right |
| 4 | **Arriving** | How summons of rank I–VI come out; what Veiled and Manifested mean; how many summons a turn | The most common act in the game. The Veil lives or dies here | Ten made-up plain summons can be played through three turns by hand without a rules question |
| 5 | **Fighting** | How a fight resolves, what happens to the beaten (destroyed or displaced), what a direct attack does, what Breach and Ward mean | Needs step 4. Sets how fast SP falls, which must match step 2's length | A hand-played duel with plain summons only ends near the target length |
| 6 | **Rites** | One template for a ceremony (stages, what each stage gives, how the other summoner fights it), and how rank VII and higher arrive | Needs steps 3–5. The game's own road to power | A rite begun on turn 4–6 lands by turn 10 in hand play, and the other summoner had a real chance to stop it |
| 7 | **Answering** | The Causality Link's price; how many answers a turn; what can be answered | Needs to know what there is to answer (steps 4–6) | A hand-played duel in which neither side can lock the other out with answers |
| 8 | **The numbers** | The stat budget redone for the new prices; a budget for spells and rites too | Needs step 3's prices and step 5's fight | One table: for each rank and price, what a card may have |
| 9 | **The first slice** | Two planes with a written charter each, six minors with their one-line rules, about 60 cards. No card may need a rule not yet written | The first real test. Small enough to throw away | Both designers have played it by hand, several duels, and can say what was dull |
| 10 | **Into the engine** | The slice's rules and cards as engine data; bench players taught the new rules | Only after hand play: code is slow to change, paper is fast | The checks pass; bench players use every kind of card in the slice |
| 11 | **Measure and mend** | Bench the slice; fix; play by hand again. Repeat steps 9–11 until it holds | Fairness is measured, not felt | First player 48–52%; neither plane above 55%; duel length near the target; a rite begun in a third of duels or more |
| 12 | **Widen** | The other planes, one at a time; then more minors; then spell families for the schools | Each new plane is tested against a game known to be fair | Each addition passes step 11's figures before the next begins |

## 3. What to leave for last

In order, the latest last. Each waits because it only adds, or because it can't be judged until the core holds.

1. **The other five planes and twelve minors** (step 12). They need a fair core to be measured against.
2. **A second way to win** (the Great Work of file 02). Add it once SP-to-zero duels are fair, or it hides problems in the core. *This changes file 02 slightly: the Great Work joins a later slice, not the first.*
3. **The round laws.** Retune the calendar once a duel's length is settled; it is a layer over a turn that already works.
4. **Schools as casting rules, Synchronization and its surcharges.** Deck-building rules can't be judged without a full pool.
5. **Aligners, Incantations, signature cards and abilities, summoner skills, edifices and domains.** All are extras on a working duel. Each returns only when it has a job the core lacks.
6. **The bold versions** (one shared Veil track for both summoners, three degrees of presence). Try the small versions first; go bold only where the small one proved dull.
7. **Rewriting the 628 old cards.** Carry names, lore and ideas over as the planes are widened. Never translate the pool in bulk: most cards answer problems the new rules don't have.
8. **The restricted list, pair bans, review dates.** Tools for a game that is being played.
9. **Fine balance.** Moving a number by 100 matters only when the planes are within reach of each other.
10. **The app's look, sounds, music, the player-facing app.** The current app keeps working for the A version. The B version needs only the engine and the bench until step 12.

## 4. Four traps to avoid

- **Writing cards before step 3.** It is the fun part, and every one of them is rewritten when a price changes.
- **Coding before hand play** (step 10 before 9). A rule that is dull on paper is dull in the engine, at ten times the cost.
- **Changing two bones at once.** If arriving and fighting both change in one test, nobody knows which one made it better or worse.
- **Benching with players that don't know the rules.** The A version's benches were skewed by players written for older rules (ClaudeNotes B-260, B-267). Teach the players before trusting a figure.

## 5. The very first sitting

Steps 0 to 2 need no code and no cards: one sitting for both designers, three pages at most. The questions to answer:
1. What do we keep from the A version?
2. What is the game about, in one sentence?
3. How many turns should a duel last, and how does it end?

After those three answers, step 3 (the price table) can be written in a day, starting from file 01.

— Nadir
