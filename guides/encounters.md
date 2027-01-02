# Encounters

An encounter is one small file: who fights, how many, and for which party. It shows in **Adventure**, only to its DM and the admin.

## Steps

1. Open **Workshop › Encounter** on the website.
2. Answer the questions: who plays, how hard, what it looks like and who takes each place. **Fill** suggests creatures; you can also make a new one there.
3. **Download**. When the fight has creatures you made or changed, it is a zip with every file in its folder; if not, the first line of the file says where it goes.
4. Put the files there, commit and push. The website shows the fight within about a minute.

To change one, open it in Adventure and press **Edit**, then download it again over the old file. To delete one, delete its file.

Unsaved work stays in your browser. In the live preview on your own computer, **Save** writes the files for you.

**By hand:** copy [`templates/encounter.yaml`](../templates/encounter.yaml) to `world/<world>/encounters/` (or `world/shared/encounters/` if it belongs to no world), name it in lowercase with hyphens (`bridge-ambush.yaml`) and fill it in. `python dnd.py check` in the toolkit lists anything wrong.

## Running it

1. Open the encounter in **Adventure** and press **Run**.
2. Say who plays (a party fills this in) and type the initiative the players rolled. Empty ones are rolled for you. Monsters of one kind share a roll unless you choose **Roll for each one**.
3. Whoever's turn it is stays on the left. Tap someone in the list to make them the target; tap again to let go.
4. Type the damage and press **Damage** or **Heal**. Tapping an attack's bonus rolls it and fills in the damage. The **+** on others hits them too: once for full, twice for half.
5. **Next** moves on. **Undo** takes back the last thing, whatever it was.
6. **Finish** shows the XP and moves the fight to the encounter's **History**, with its log.

Close the page whenever you like: everything is saved as you go. The encounter's page then says **Continue** in that browser, and lists the fight under **Browse** in any other. Resuming it elsewhere moves the fight there.

Worth knowing:

- Players' hit points are typed by you, not read from their pages. **Player HP** hides them.
- Advantage and resistances are read from the creatures' and characters' texts. A trait worded in an unusual way may not show a hint.
- Changing the encounter's file doesn't change a fight already started.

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
notes: |
  Your text, as many lines as you want.
```

## Fields

| Field | | What to write |
|---|---|---|
| `monsters` | Required | Each creature and how many. NPCs go here too when they fight the party |
| `spoiler` | Always write it | Your DM name. Only you and the admin see the encounter |
| `name` | Optional | Without it, the encounter is called by its monsters |
| `party` | Optional | The party's file name in the players repo's `parties/`, without `.yaml` |
| `estimate` | Optional | Instead of a party: `{characters: 4, level: 3}` |
| `absent` | Optional | Characters of the party who miss this fight |
| `characters` | Optional | Characters outside the party who join it |
| `allies` | Optional | NPCs on the party's side, and how many |
| `notes` | Optional | Terrain, tactics, what starts the fight. `notes: \|` and the text under it, indented |

**Names of creatures and characters** are never the title on the page:

- Your NPCs and monsters, and the characters: the folder name (`johnny-quicksilver`).
- Base monsters: the name in lowercase with hyphens (`dire-wolf`).

The world is the folder the file is in, not a field.

**Your own monsters:** players can look up every monster in the Monsters catalog. To keep one secret, add `spoiler: true` under its name in `monster.md`; `check` reminds you when a monster in an encounter is still open to players.

## Difficulty

Nothing calculated goes in the file. Difficulty and XP are worked out from the creatures and the characters' current levels, so they stay right when the party levels up.

- It follows the 2014 rules: the monsters' XP, multiplied for how many there are, against what the party can take at its level.
- **Allies** count by their level, like one more character, and take an equal share of the XP. An NPC without a level does not count towards the difficulty, but still takes a share.
- **No party or estimate** means no difficulty, only the XP.
