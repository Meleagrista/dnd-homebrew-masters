# Argain: DM content

Everything the players must not see: NPCs, monsters, magic items, your own spells and rules, and the world. The toolkit ([`dnd-homebrew`](https://github.com/Meleagrista/dnd-homebrew)) clones this repo into its `homebrew/` folder and builds the pages and the website from it. Player characters live in [`dnd-homebrew-players`](https://github.com/Meleagrista/dnd-homebrew-players).

## Folders

```
spells/                 <spell>.yaml: spells you made (source: Homebrew)
rules/
  subclasses/ races/ feats/ backgrounds/ features/ boons/    one <rule>.md each
  races/images/         a picture per race, named like the race (harpy.png)
  tables/               your own tables
  source/               originals of your own material
world/
  <world>/              world.md + sectors/ people/ organizations/ creeds/ figures/ events/ myths/, one <doc>.md each
    npcs/
      <npc>/            one folder per NPC, lowercase-with-dashes (johnny-quicksilver)
        npc.md          pages 1, 3 and 4: lore, Meeting, Facing (required)
        statblock.yaml  page 2: the stat block (required)
        loot.yaml       the Loot Dropped box (optional)
        cr.yaml         the Challenge Rating Estimation box (optional)
        images/         the portrait; your original drawings in images/source/
    monsters/
      <monster>/        monster.md + statblock.yaml (one page)
    items/
      <item>/           item.html: a magic item, DMG style; optional item.yaml: what it gives a character (attacks, features)
    encounters/
      <encounter>.yaml  prepared fights
  shared/               npcs/ monsters/ items/ encounters/ that belong to no world or to several (no world.md)
  source/               originals
templates/              what to copy to start an encounter
guides/                 how to write one
```

NPCs, monsters and items are grouped by world only to keep the folders tidy: the website shows them all the same. Folder names are unique across all categories and worlds (an NPC and an item can't share one): the toolkit's commands, the built pages and loot references use just the name.

## Starting something new

Copy the matching folder from the toolkit's [`templates/`](https://github.com/Meleagrista/dnd-homebrew/tree/main/templates) (`npc/`, `monster/`, `item/`, `spell.yaml`, `world/`) into the right folder here and fill it in. Replace every `{{NAME}}` and `[text in brackets]`: the toolkit's check lists any left. The catalogs' **Make my own version** button does the copying for you in the live preview.

An encounter is made in the website's **Workshop › Encounter**, which downloads the file, or by hand from [`templates/encounter.yaml`](templates/encounter.yaml) in this repo.

## Formats

The toolkit's guides explain each format, step by step:

| What | Guide |
|---|---|
| NPCs: the four pages, stat block, loot, CR | [`guides/npcs.md`](https://github.com/Meleagrista/dnd-homebrew/blob/main/guides/npcs.md) |
| Items, spells and rules | [`guides/items-spells-rules.md`](https://github.com/Meleagrista/dnd-homebrew/blob/main/guides/items-spells-rules.md) |
| Encounters: prepared fights | [`guides/encounters.md`](guides/encounters.md) |
| The world | [`guides/world.md`](https://github.com/Meleagrista/dnd-homebrew/blob/main/guides/world.md) |
| Every allowed value (tags, types, icons) | [`guides/pick-lists.md`](https://github.com/Meleagrista/dnd-homebrew/blob/main/guides/pick-lists.md) |
| Where each thing goes | [`guides/where-things-go.md`](https://github.com/Meleagrista/dnd-homebrew/blob/main/guides/where-things-go.md) |
| Who sees what: owners, spoilers, roles | [`sharing.md`](sharing.md) |

Short version:

- **Markdown files** (`npc.md`, rules, world docs) start with a front matter block between `---` lines (`name:`, `kind:`, `source:`, `summary:`...). Quote a value that has a colon in it.
- **YAML files** (`statblock.yaml`, `loot.yaml`, `cr.yaml`, spells): two-space indent, no tabs. In stat block text write `{DC}`, `{CHA}`... instead of numbers.
- **Stat blocks without typing YAML:** the toolkit's Workshop › Monster (DMs only) makes a monster or changes an NPC's or monster's `statblock.yaml`, with its CR worked out live. Lair actions go under `lair_actions:`; `legendary_per_round: 3` adds the legendary actions' opening line.
- **Art**: drop the original in `images/source/` and run `python dnd.py art <slug> <image> --bg none|white|black` in the toolkit; it makes the page portrait.
- **Spanish versions**: `page.es.md` next to `page.md` is the same page in Spanish.
- **For one DM**: `owner: Ana` at the top (front matter; a top-level line in a spell's `.yaml`; `<!-- owner: Ana -->` on the first line of `item.html`). Only Ana, the admin and Ana's players see it; without it every DM sees it.
- **Spoilers**: `spoiler: true` hides a whole file from players, `spoiler: Ana` from everyone but Ana and the admin. In world docs and rules, `::: spoiler` … `:::` (or `::: spoiler Ana`) hides a part. They are left out of the website copies, not just hidden.

## Working on it

Run the toolkit's launcher (`homebrew.bat` on Windows): it clones this repo into `homebrew/` the first time and opens the live preview, which rebuilds as you save. Before pushing, run `python dnd.py check` in the toolkit. Commit and push here; the website rebuilds itself within about a minute.
