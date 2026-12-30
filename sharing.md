# Who sees what

The website has one copy per role. Each person logs in and gets only their copy, so what they can't see isn't hidden: it isn't there at all, not even in the page source.

## The roles

| Role | Sees |
|---|---|
| **Admin** | Everything: every DM's content, every spoiler, every character. |
| **DM** | Every tab, limited to the worlds `access.yaml` gives them (see below) plus `shared`. Shared content, their own content, spoilers for DMs and their own named spoilers. The characters whose `dm` is them, and the ones they play themselves (`player` spelled like their DM name), without the spoilers of the DM who runs those. |
| **Player** | Worldbuilding, Workshop, Characters (only their own) and Chronicles, plus the Reference catalogs. Shared content and the content of their characters' DMs. No spoilers. |
| **Player without a character** | The same, with the Characters tab dimmed. |

A DM with nothing of their own yet sees the shared content and no characters. The live home page on your computer always shows everything, like the admin.

## Giving people access

On the server, in `/srv/docker/dnd-homebrew/config/access.yaml`, one line per email:

```yaml
users:
  you@gmail.com: admin
  ana@gmail.com: dm Ana @ argain, pabloland   # a DM and the worlds they run
  martin@gmail.com: player Martín
  martin.work@company.com: player Martín   # several emails can be the same person
  friend@gmail.com: player                 # no character yet
```

- Names are matched without accents or capitals: `Martín`, `martin` and `MARTÍN` are the same.
- A player's name is the `player` in their `character.json`. A DM's name is the one used in `owner`, `spoiler` and a character's `dm`.
- Every email must also be allowed in the Cloudflare Access policy, or it can't log in.
- Older lines still work: `dm` alone means admin, and a bare name (`Martín`) means that player.

## DMs are players too

Every DM can switch to their player copy with **Player view** in the line under the top bar (and back with **DM view**). The player copy is what a player named like the DM sees: their own characters, no spoilers. Nothing to add in `access.yaml`. **Log out** is on the same line.

## Worlds: what a DM sees

A DM's worlds come after the `@`. Worldbuilding, Adventure (encounters, NPCs, monsters), their items and the Characters of their DM show only those worlds' content, plus whatever is in `world/shared/`. A DM with no `@` sees no world content. The admin sees every world. A player sees the worlds of the DMs who run their characters; a player without a character sees none.

Adventure and Characters get a world filter when there are two or more. The Workshop's Player and DM fields are dropdowns filled from `access.yaml` (names only, never emails) plus the names already in the character files.

The builder reads `access.yaml` from `/config/access.yaml` (mounted in `deploy/compose.yml`). On your own computer there is no such file: nothing is limited by world and the dropdowns list the names found in the characters.

## Characters: which DM

A character shows up for the DM named in its `dm` field (and for the admin):

```json
"player": "Martín",
"dm": "Ana",
```

Without `dm`, only the admin sees the character (and its player).

## Owner (shelved)

`owner: Ana` in a file's header is ignored for now: worlds decide what a DM sees. The lines can stay where they are.

## Spoilers

A whole file:

| Line | Who sees it |
|---|---|
| `spoiler: true` | DMs and the admin, no players |
| `spoiler: Ana` | Ana and the admin only |

Part of a text (world docs, backstories, rules):

```markdown
The tower stands empty.

::: spoiler
The lich sleeps in the cellar.
:::

::: spoiler Ana
Ana's table killed the lich in session 12.
:::
```

Those who may see a spoiler get it in a dashed box marked "Spoiler · DMs only" or "Spoiler · Ana only". A spoiler block can't hold a `::: note` box.

A link to a doc someone can't see becomes plain text for them, and the doc is left out of every list and History.

## Good to know

- NPC and monster pages are printed pages, built once: a `::: spoiler` block inside `npc.md` is not removed. Use `owner` or `spoiler` on the whole NPC instead.
- Chronicles is the same for everyone (it's empty for now).
- Spoilers and owners only matter on the website. The files are all in the repo, so anyone with access to the repo can read them.
