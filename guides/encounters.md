# Encounters

An encounter is one small file: who fights, how many, and for which party.

> **Not on the website yet.** These files are the agreed format. The Adventure tab and Workshop › Encounter that will read and make them are not built, and the toolkit's check does not look at them.

## Steps

1. Copy [`templates/encounter.yaml`](../templates/encounter.yaml) to `world/<world>/encounters/`. Use `world/shared/encounters/` if it belongs to no world.
2. Rename it in lowercase with hyphens: `bridge-ambush.yaml`.
3. Fill it in and delete the lines you don't need.
4. Commit and push.

To delete an encounter, delete its file.

## Example

```yaml
name: Bridge Ambush
spoiler: Ana
party: party-file
absent: [character-folder]
allies:
  npc-folder: 1
monsters:
  hobgoblin: 1
  goblin: 4
```

## Fields

| Field | | What to write |
|---|---|---|
| `monsters` | Required | Each creature and how many. NPCs go here too when they fight the party |
| `spoiler` | Always write it | Your DM name. Only you and the admin see the encounter |
| `name` | Optional | Without it, the encounter is called by its monsters |
| `party` | Optional | The party's file name in the players repo's `parties/`, without `.yaml` |
| `absent` | Optional | Characters of that party who miss this fight |
| `characters` | Optional | Characters outside the party who join it |
| `allies` | Optional | NPCs on the party's side, and how many |

**Names of creatures and characters** are never the title on the page:

- Your NPCs and monsters, and the characters: the folder name (`johnny-quicksilver`).
- Base monsters: the name in lowercase with hyphens (`dire-wolf`).

## Difficulty

Nothing calculated goes in the file. Difficulty and XP are worked out from the creatures and the characters' current levels, so they stay right when the party levels up.

- It follows the 2014 rules: the monsters' XP, multiplied for how many there are, against what the party can take at its level.
- **Allies** count by their level, like one more character, and take an equal share of the XP. An NPC without a level does not count towards the difficulty, but still takes a share.
- **No party** means no difficulty, only the XP.
