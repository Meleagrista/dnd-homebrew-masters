---
name: The Soul Collector
kind: Otherworldly Patron
class: Warlock
source: Homebrew
summary: "A warlock whose patron is death itself: mark a creature, collect soul dice and spend them on omens, hounds and a final toll."
---
# The Soul Collector (Warlock)

<!--
Editor notes (not shown in the catalog):
Formerly "Patron of Death" (renamed by the author).
Custom otherworldly patron for the warlock (2014 rules). English version of `../source/Patrón de la Muerte.pdf`, with feature texts following Johnny's page. Khazaash, the lich, is a patron of this kind.
Used by: Johnny Sterling (adapted, see his page) and Nyxara (Shadow sorcerer 8, no warlock levels; Khazaash taught her only Mark of Death and Khazaash's Toll, see her page). Skellug (Fey Wanderer ranger 8, no warlock levels; serves in Khazaash's legions with Collected Souls, Favorable Omen, Mark of Death and Khazaash's Toll, see his page).

Changes from the original PDF: Death tokens and Death dice are merged into soul dice (as on Johnny's page); Fatal Omen (+1 to attack rolls) is replaced by Favorable Omen; the Death Roll (now Death's Toll) deals the full total on a failed save that doesn't kill, and half on a success.
Death's Breath: the original proposal dealt 1d6.
Khazaash's warlocks call Death's Toll "Khazaash's Toll".
-->

Your patron is a master of death itself: a being that has outlived its own mortality and now collects the debts of the dying. Some such patrons are liches who rule over legions of the dead, others are ancient spirits of endings that wait at the threshold every soul must cross. The lich Khazaash is a patron of this kind.

A warlock bound to such a power marks the living for death. Each soul that falls under the mark is owed to the patron, and the warlock can spend those debts to bend fate, call forth hounds of death and, in the end, demand the final payment.

## Expanded Spell List

| Spell level | Spells |
|---|---|
| 1st | *false life*, *ray of sickness* |
| 2nd | *ray of enfeeblement*, *blindness/deafness* |
| 3rd | *animate dead*, *speak with dead* |
| 4th | *blight*, *death ward* |
| 5th | *contagion*, *danse macabre* |

## Level 1: Mark of Death

***Mark of Death.*** Starting at 1st level, you can use a bonus action to mark one living creature you can see within 60 feet of you for 1 minute. The mark doesn't require concentration. Only one creature can bear the mark at a time; undead and constructs are immune. If the marked creature dies, you can move the mark to a new creature as a bonus action without expending a use. You can use this feature a number of times equal to your proficiency bonus, and you regain all uses when you finish a long rest.

## Level 1: Collected Souls

Also at 1st level, your patron grants you a share of the souls you claim. You can hold a number of soul dice equal to your proficiency bonus + your Charisma modifier (minimum 1), the debts of those who died under your mark. Whenever a creature bearing your Mark of Death dies, you gain one soul die. Your soul dice are d4s, and they become d6s at 6th level, d8s at 10th level, and d10s at 14th level. Unspent soul dice remain when you finish a long rest. (Variant: you lose all unspent soul dice when you finish a long rest.)

You can expend soul dice in the following ways.

***Favorable Omen.*** When you make an attack roll, ability check, or saving throw, or when a creature makes an attack roll against you, you can expend one soul die after seeing the d20 but before the outcome is determined. You roll the die and add the number to your own roll or subtract it from the attacker's.

***Summon Death Hound.*** As a bonus action, you expend one soul die to summon a Death Hound (see Summons below) in an unoccupied space within 30 feet of you. It lasts for 1 minute, until it drops to 0 hit points, or until you summon another one.

***Death's Toll.*** As an action, you expend all your soul dice (minimum 1) and roll them. The creature bearing your Mark of Death, if within 60 feet of you, must make a Charisma saving throw against your spell save DC. On a failed save, the target dies if its current hit points are equal to or less than the total; otherwise it takes necrotic damage equal to the total. On a successful save, it takes half as much damage.

## Level 6: Transferred Debt

Starting at 6th level, when you take damage from a source you can see, you can use your reaction to pass the debt to the creature bearing your Mark of Death, provided it is within 60 feet of you. You take none of the damage. Instead, roll a d6: the marked creature takes the damage as necrotic damage, divided evenly among the starts of its next turns equal to the number rolled.

If the creature dies before it has taken all of the damage, the rest is lost, and the creature still counts as having died under your mark. If you fall unconscious, your Mark of Death ends and any damage still owed is lost.

Once you use this feature, you can't use it again until you finish a short or long rest.

## Level 10: Spawn Harvest

Starting at 10th level, when a creature bearing your Mark of Death is killed by one of your attacks or spells, or by your Death Hound, it rises at the start of your next turn as a Death Spawn under your control (see Summons below). The spawn crumbles to dust at the end of your third turn after it rises.

Which spawn rises depends on the challenge rating or level of the creature it came from (see Summons below).

You can control a number of spawn at once equal to your Charisma modifier (minimum of one).

## Level 14: Death's Breath

At 14th level, the creature bearing your Mark of Death feels death breathing down its neck. While it bears the mark, it can't regain hit points and takes 2d6 psychic damage at the start of each of its turns. At the start of each of your turns, you can pull it up to 10 feet toward you; no saving throw is allowed. It also has disadvantage on its saving throw against your Death's Toll.

## Summons

The full stat blocks are in the Monsters catalog; the numbers that depend on you are below.

### Death Hound

Stat block: [Death Hound](/catalog/monsters#hb-death-hound) (shown for a 10th-level warlock with Charisma 18). Its numbers come from yours:

| Statistic | Value |
|---|---|
| Armor Class | 13 + half your proficiency bonus (rounded down) |
| Hit Points | 5 + 5 × your warlock level |
| Bite to hit | your spell attack bonus |
| Bite damage | 1d8 + 2 + your proficiency bonus necrotic |
| Prone save DC | your spell save DC |
| Bites per Attack | 1, or 2 from 10th level |

It acts right after you in initiative and obeys your commands without you spending an action. If you give none, it attacks the marked creature or, if there is none, takes the Dodge action.

### Death Spawn

The spawn that rises depends on the creature it came from. It keeps that creature's size.

| Original CR / level | Spawn | CR | AC | HP | Slam |
|---|---|---|---|---|---|
| CR 0–2 / level 1–4 | [Lesser Death Spawn](/catalog/monsters#hb-lesser-death-spawn) | 1 | 12 | 75 | +4, 2d8 + 2 bludgeoning |
| CR 3–5 / level 5–8 | [Death Spawn](/catalog/monsters#hb-death-spawn) | 2 | 13 | 90 | +5, 2d8 + 3 bludgeoning + 1d6 necrotic |
| CR 6–9 / level 9–12 | [Greater Death Spawn](/catalog/monsters#hb-greater-death-spawn) | 3 | 13 | 105 | +6, 2d8 + 4 bludgeoning + 2d6 necrotic |
| CR 10+ / level 13+ | [Elder Death Spawn](/catalog/monsters#hb-elder-death-spawn) | 4 | 14 | 120 | +7, 2d10 + 4 bludgeoning + 2d6 necrotic |

It acts on your turn, right after you, and follows your commands without you spending an action.
