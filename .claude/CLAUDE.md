# Working in this repo

This is the DM content of the D&D homebrew toolkit (`Meleagrista/dnd-homebrew`): NPCs, monsters, items, spells, rules and the world. The toolkit clones it into its `homebrew/` folder; work from there, with the toolkit checked out around it, and follow the toolkit's `.claude/CLAUDE.md` (formats, house rules, the user's preferences).

- Commit and push every new or changed file here to `main` with a clear message, in the same session it changes. Toolkit changes (scripts, templates, guides) go to the toolkit repo; only the encounter template and guide live here (`templates/`, `guides/`).
- Run `python dnd.py check` in the toolkit before committing.
- Never commit the WotC rulebook PDFs or the Emmet Byrne sheets here.
- Keep `README.md` (the guide) in step with the toolkit's guides when a format changes.
