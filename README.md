# fs-screenshot

Take and look at pictures of the windows of our own programs. AI-written (Claude Sonnet 5.5) under the direction of the FreeSynergy project.

This repository is a program in the sense of the project: descriptions only, no code. It holds `program.toml` (format `fs-program/1`), the frontend description `forms/screenshots.toml`, the words in `texts/`, the desktop entry in `packaging/` and no settings (they are the settings of the module `capture`). The take is the human-only word `screenshot.take` of the module `fs-module-screenshots` (consent and redaction inside it), called by the flow `capture.take` of `fs-module-capture`; the kind `Screenshot` (it narrows `Picture`) lives in the sheet of `fs-module-picture`; the caption is a text object of the record. Today `fs-module-capture` serves `capture.list` only and `fs-module-screenshots` has no repo yet.

Rules that come from the project: only our own windows are taken, a person starts every take (never an AI seat, never a run), and a picture never leaves the machine by itself.

Licence: Apache-2.0 or MIT, your choice.
