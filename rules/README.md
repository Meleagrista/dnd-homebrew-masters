# Rules

Guide: [`guides/items-spells-rules.md`](https://github.com/Meleagrista/dnd-homebrew/blob/main/guides/items-spells-rules.md) (steps, fields and allowed values).

One Markdown file per rule, by kind: `subclasses/`, `races/`, `feats/`, `backgrounds/`, `features/` (optional class features), `boons/`. Originals of your own material are in `source/`.

Each file starts with a short front matter block:

```
---
name: Shadow Magic
kind: Sorcerous Origin
class: Sorcerer            # subclasses only
source: Homebrew            # your own
link: https://dnd5e.wikidot.com/sorcerer:shadow
---
```

Rules may have `icon: <file name>` in the front matter (a file from `.toolkit/assets/icons/`, without `.svg`); subclasses use their class icon. On the Homebrew tab each rule shows one summary line: the first sentence of its first paragraph, or `summary: "..."` in the front matter if you want your own (quote it when it has a colon). In a race, every `## Heading` is a variant; the row shows how many. The rule page hides the front matter and the editor comment and shows the class, kind and source under the title. Items show their rarity in text next to the type, read from the item's type line.

This folder is for your own rules (The Soul Collector, Oath of the Reaper, Drakkar Knight, the Harpy, Reptilard, Slime, Steppe Orc and Steppe Kobold races). Published material written up in our own words lives in `.toolkit/data/<kind>/`. The Rules catalog lists everything, filtered by source (Base, Homebrew or a book); Creations lists only your own.

**A picture for a race.** Put it in `images/` inside `races/`, named like the race (`harpy.png`, `steppe-orc.jpg`, or `dwarf.jpg` for a published one). It shows on the race's card and page in Reference › Races. Pictures of published races and classes belong to the toolkit (`.toolkit/data/images/`); keep only your own here.

**Extra lore in a race.** Put it after a line of `---` at the end of the file. It shows last, in a panel titled *Lore*; write `--- Your title` to name the panel yourself. Each `***Name.***` paragraph in it gets its own small heading (the Steppe Orc clans, for example).

**Backgrounds.** `backgrounds/` holds only your new ones (Wizard's Apprentice, Sex Worker, Drug Addict, Chef), with no book version. The general-setting versions of the books' backgrounds (names, places and factions removed; feats kept; each ends with `--- Original: Name` in its own box) are toolkit data in `.toolkit/data/backgrounds/` and do not show on the Homebrew tab.
