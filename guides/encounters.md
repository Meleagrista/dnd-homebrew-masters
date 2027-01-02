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

**The map:** the Workshop asks where it happens, and **The map** is the last panel afterwards. Paint the ground, set the size and drag everyone to where they start. An encounter's page shows its map, with **Edit map**.

## Without preparing it

Open the **Encounters** tab. **Right now** makes a fight on the spot: choose the party, add creatures and press **Run it now**. Nothing is written to a file. The tab also lists the prepared encounters, each with **Run**.

## Running it

1. Open the encounter in **Adventure** and press **Run**.
2. Say who plays (the last party is there already) and type the initiative the players rolled, or press the die. Empty ones are rolled for you. Monsters of one kind share a roll unless you choose **Roll for each one**.
3. Whoever's turn it is stays on the left. Tap someone in the list to make them the target; tap again to let go.
4. Press an attack's bonus, or open a spell and press **Cast**. Choose whom it hits, then mark the hit or the saves and the damage. Nothing is spent until you have chosen. **Roll** buttons roll for you, the players' saving throws too.
5. To change hit points by hand, type a number and press **Damage** or **Heal**. The **+** on others does it to them too: once for full, twice for half.
6. When someone acts on another's turn, press **Someone else acts** or, on the target, **acts on**. Say what it is: an opportunity attack, a reaction, a legendary action, or nothing spent. It acts against whoever's turn it is, and then the turn goes on.
7. **Next** moves on. **Undo** takes back the last thing, whatever it was.
8. **Finish** shows the XP and moves the fight to the encounter's **History**, with its log.

Close the page whenever you like: everything is saved as you go. The encounter's page then says **Continue** in that browser, and lists the fight under **Browse** in any other. Resuming it elsewhere moves the fight there.

The page warns but never stops you. Whoever is out of reach, a used action or one target too many shows dimmed with the reason, and **Attack anyway** goes ahead.

- **Down characters** roll their death saves on their turn. Damage while down counts as a failed one.
- **Wild Shape** and summoning spells ask which creature. **+ Add a creature** brings in anyone in the middle of the fight.
- **Conditions** from spells and attacks end when they should, and ask for the repeat save. Rage ends after a turn without attacking or taking damage. Those you set by hand stay until you take them off.

### On a map

Press **Map** above the list (on a phone, the **Map** tab). Each square is 5 feet, and diagonals too.

- Drag a creature, or tap a green square to move whoever's turn it is.
- Distance, cover and reach are worked out. Area spells ask where they go.
- When someone walks out of an enemy's reach, it asks whether the enemy takes its opportunity attack.
- **Edit map** paints floor, blocked, difficult and dangerous squares, or puts a picture under them. That browser remembers it for the encounter's next fight.
- To keep a map in the encounter's file, press **Copy for its file** and paste it there. A picture goes beside the file with the same name (`bridge-ambush.jpg`).

Worth knowing:

- Players' hit points are typed by you, not read from their pages. **Player HP** hides them.
- Advantage and resistances are read from the creatures' and characters' texts. A trait worded in an unusual way may not show a hint.
- Changing the encounter's file doesn't change a fight already started.

## Trying it first

**Simulate**, on the encounter's page, plays the fight by itself: once, with its log, or 1,000 times to see how it usually ends. Choose the party and whether it happens on a map; on a map, **replay** plays the fight, or goes through it step by step, with everyone's hit points beside it.

It is a guide, not a promise. Monsters pick targets at random, the party finishes off the weakest and starts fresh, and abilities worded in an unusual way are left out.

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
| `map` | Optional | `map: \|` and a row of characters for each row of squares: `.` floor, `#` blocked, `~` difficult, `x` hurts |
| `places` | Optional | Who starts where: `goblin: T5 T6`, a column letter and a row number from the top left. `party` is for whoever plays; a character's folder name, for that character |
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
