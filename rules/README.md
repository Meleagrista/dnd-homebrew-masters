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

This folder is for your own rules (The Soul Collector, Oath of the Reaper, Drakkar Knight, the Harpy, Reptilard, Slime, Steppe Orc and Steppe Kobold races). Published material written up in our own words lives with its book in `.toolkit/data/<book>/`. The Rules catalog lists everything, filtered by source (Base, Homebrew or a book); Creations lists only your own.

**A picture for a race.** Put it in `images/` inside `races/`, named like the race (`harpy.png`, `steppe-orc.jpg`, or `dwarf.jpg` for a published one). It shows on the race's card and page in Reference › Races.

**Extra lore in a race.** Put it after a line of `---` at the end of the file. It shows last, in a panel titled *Lore*; write `--- Your title` to name the panel yourself. Each `***Name.***` paragraph in it gets its own small heading (the Steppe Orc clans, for example).

**Backgrounds.** The files in `backgrounds/` are general-setting versions of the books' backgrounds (names, places and factions removed; feats kept), plus new ones of your own (Wizard's Apprentice, Sex Worker, Drug Addict, Chef). Each ends with `--- Original: Name` and the book version, which shows in its own box; `original_book:` in the front matter gives the entry that book's tag and source filter in the Rules catalog. The books' versions of those 32 are no longer listed on their own: only the box keeps them. The 34 backgrounds that need no change stay in `.toolkit/data/<book>/backgrounds/`.
