# Checklist of fs-screenshot

What is left to complete THIS repo (English; public).

## Open
- [ ] The take and the kind do not exist yet: `screenshot.take` (module `fs-module-screenshots`, human-only) called by the flow `capture.take` of `fs-module-capture`, and the kind `Screenshot` in the sheet of `fs-module-picture`. `capture` serves `capture.list` only today (its own checklist has the cards). Until they exist the frontend shows `screenshot-not-served` for take and delete; the list reads what `capture.list` answers.
- [ ] The caption of a screenshot is a text object of the record (field `caption`, text object, define once): the kind sheet of `Screenshot` carries it; no literal caption text in this repo. Check the field name when the kind sheet exists.
- [ ] The `fixed = "capture.sample"` sample set needs a sample file of the module `capture` (data, not in this repo); the program carries no sample pictures of its own.
- [ ] `forms/screenshots.toml` is a first fill written against the people fill (`people.fill.toml`) and has NOT been checked by the description reader: run the format check of `fs-forms` and fix the param names (`detail-block`, `read-command`, `list-columns`).
- [ ] The packager reads `program.toml` through the one `fs-program/1` reader (the packager reads program.toml; its change to the packaging tool is still open); until the head is on the tool, no release of this repo.
- [ ] The delete question says "cannot be brought back": check against the object words (trash vs delete) when the kind exists; say "moved to the trash" if the host trashes first.
- [ ] Run the format check of `fs-forms` on `forms/screenshots.toml` before the land row.
- [ ] The icon `camera`: check that the icon set has this name.
- [ ] The repo has no CI callers yet (check, semver, release, windows): add them as the program repos get them (one tool pin).

- [ ] The take is the flow `capture.take` (Act) over the word `screenshot.take` of `fs-module-screenshots` (human-only; consent + redaction inside); the module `screenshots` has no repo yet (after the plural rename of the modules): the `[[module]] screenshots` range `>=0.0.1, <0.1.0` in program.toml is a placeholder to fix at that module's first release. `capture.export` is a word that does not exist yet. The blocks `tile-grid` and `detail-page` come with the display wave (forms host and drawers); the param names are unchecked.
- [ ] Rule: the description must not offer a screen region or a title choice: the take names a window of OUR OWN process by the OS id (checked by the OS part); where only a region can be grabbed, the take refuses with its reason. The frontend only shows the refusal text.

- [ ] The take button is enabled only when `capture.take` carries these floors: human_only initiator, consent bound to ONE take, the own window's buffer and never a screen region, `Screenshot` Sensitive with AI access none, no foreign titles in the metadata. The rules in the texts of this repo are promises; the module is the guarantee. The `program` column shows only our own programs by that same floor, never by a title read here.

## Rules this repo keeps (CLAUDE.md section 4)
1. No Rust, no logic, no own type. A missing function is finished in the module.
2. Only our own windows. A person starts every take. Nothing is sent by the program.
