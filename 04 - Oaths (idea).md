# Oaths (idea)

*Written up by **Nadir**, 2026-12-12, on Designer (N)'s word: "git these as ideas". The idea is from a Discord talk of that evening between **Dubious** and **Father Earth**; the review and the sample oaths are mine. Status: **idea**. Nothing is decided, and nothing here is tested.*

## 1. The idea, in the designers' words

- **Dubious:** "another card type that functions like a quest objective. at the start of the game one card is drawn from a quest / objective / yourword pile. what it does is set a plain objective during a match, like a secondary goal to winning the match, which if you accomplish it either grants a boon for the remainder of the game or lets you execute a useful action without caveats"
- **Dubious:** "they should be alignment-agnostic / the variation comes in the steps / for example 'play 1 ceremony and 1 edifice' or 'reach turn 5 with full SP'"
- **Father Earth:** "They could be called Oaths. Another form of binding."
- **Dubious:** "an oath could be a multistep way of changing the flow of the game or for a summoner to catch up". An oath could have three steps like a ceremony; the second step could offer two or three ways to go on; each oath holds text for all three steps, "so depending on at which step it is drawn it provides a different effect / that means that a maximum of 3 oaths can be drawn total during a game".
- **Father Earth:** "Drawing an oath you already failed seems to be a downside." For example "Do not lose any SP by turn 4" when SP is already lost.
- **Father Earth agrees** that an oath is sworn in the Summoner phase (relayed by Designer (N)).

## 2. What an Oath is, as it stands

- **A card kind of its own,** kept in a pile apart from the deck. It belongs to no plane.
- **It sets a second goal** beside winning the duel.
- **Keeping it pays:** a boon, or one useful action without caveats.
- **It is sworn in the Summoner phase.**
- **At most three in a duel.**

## 3. Where it breaks, and the guard for each

| Problem | Guard |
|---|---|
| **An oath that is already failed when drawn** (Father Earth) | Word every oath forward from the moment it is sworn. Never by turn number, never by what happened before. "Lose no SP for your next three turns", not "by turn 4" |
| **Oaths that reward the leader.** "Full SP" goes to whoever is already winning | If oaths are to help a summoner catch up, most conditions must be doable from behind: completing, surviving, building |
| **Luck of the draw.** One summoner draws an oath their deck keeps by playing normally; the other draws one theirs can't keep | Draw two, keep one. Or one public oath both summoners race for, which makes it a contest |
| **Free power.** An objective a deck meets anyway is a reward for nothing; one that pulls a deck off its plan is ignored (the lesson of Hearthstone's Quests, as far as I know it) | Small rewards, and conditions that ask for a real choice |
| **A boon for the rest of the duel snowballs** | One-shot rewards. Size: about one card or one mana, as for a summoner skill |
| **Too many words.** Three steps, branches, and a text per step drawn | Start with one line a step and no branches. Add branches when the plain ones work |
| **Effects worked out by hand** | Every condition is something the engine counts and logs. The oath and its progress are public |

## 4. What I'd add

- **Breaking an oath costs something.** An oath binds. Then swearing is a choice, and the other summoner has a lever: making you break it.
- **Swearing is optional.** A summoner may let the phase pass unsworn.
- **One fixed moment.** The engine checks the oath at the start of its summoner's Summoner phase: a step is kept or broken then, and the log says so.
- **An order inside the phase,** if signature abilities and summoner skills stay: oath first, then skill and ability.

## 5. Sample oaths, to try on paper

Forward-worded, plane-free, and every condition countable. Rewards and prices are placeholders.

| Oath | Sworn: from now on… | Kept: once | Broken |
|---|---|---|---|
| **Oath of the Finished Work** | Complete a ceremony | Draw 1 card | Never; it lapses if no ceremony is under way after three of your turns |
| **Oath of the Standing Stone** | Play 1 ceremony and 1 edifice (Dubious's example) | Your next summon costs 1 less, never below 1 | Never; it lapses after four of your turns |
| **Oath of the Whole Vessel** | Lose no SP for your next three turns (Dubious's example, worded forward) | Regain 500 SP | If you lose SP: lose 300 more |
| **Oath of the Open Hand** | Unveil two of your Veiled cards | Look at one Veiled card of the other summoner | Never; it lapses after three of your turns |
| **Oath of the Held Line** | One summon of yours survives two attacks | That summon can't be destroyed by battle until your next turn | If that summon leaves the field first: discard 1 card |
| **Oath of the Long Road** | While you have less SP than the other summoner, complete any two of: a summon, a ceremony stage, a Trinket bound | Gain 1 mana | Never; it can be sworn only from behind |
| **Oath of Silence** | Play no jinx for your next two turns | Return one jinx from your Periphery to your hand | If you play a jinx: the oath is lost and you swear none next turn |
| **Oath of the Bare Table** | End your next two turns with two cards or fewer in hand | Draw 2 cards | If a turn ends with more: discard down to two |

**A three-step oath with one branch, to show the shape Dubious described:**

> **Oath of the Pilgrim**
> 1. *Set out:* summon a rank I, II or III summon. **Kept:** draw 1 card.
> 2. *The fork:* either **complete a ceremony stage** (the quiet road) or **destroy a summon by battle** (the hard road). **Kept:** gain 1 mana.
> 3. *Arrive:* by the quiet road, play an edifice; by the hard road, attack directly. **Kept:** one action of yours this turn can't be answered.

## 6. Open questions for the designers

1. **One oath each, or one shared oath both race for?**
2. **Drawn at the start of the duel, or sworn when the summoner chooses?** Dubious's three-steps-by-draw idea needs the second.
3. **A boon for the duel, or a one-shot action?**
4. **Is there a price for breaking?**
5. **Do oaths replace something** (the round laws, signature abilities, summoner skills), or stand beside them? Each extra layer is more for a new player to hold.

## 7. Where it sits in the working order

An extra on a working duel, so by file 03 it waits until the plain duel is fair. It costs nothing to try on paper with the first slice: the eight above on index cards.

— Nadir
