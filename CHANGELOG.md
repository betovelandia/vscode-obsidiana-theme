# Change Log

All notable changes to the "obsidiana" extension are documented in this file.

## [0.1.1] - 2026-12-04

- Brighter editor and sidebar foreground (`#cdb8ff`), line numbers and icons.
- Dimmer punctuation and lighter, higher-contrast comments.
- Single-quoted strings now match other strings (no bold cyan).
- Function parameters are coral-pink italic.
- Semantic highlighting: properties, types, enum members and namespaces.
- Stronger fade for unused code.

## [0.1.0] - 2026-12-04

- First release under AlbertoVelandia, forked from Obsidiana Shine by Timoideas.
- Editor overlay colors (selection, find, highlights) are now translucent.
- Active and hover list rows are translucent, so git decoration colors stay readable.
- Added the missing terminal ANSI colors, and fixed `terminal.ansiGreen`, which duplicated magenta.
- Gave blue, bright red and bright magenta their own shades, so all 16 terminal colors are distinct.
- Set `list.warningForeground` and a translucent `editorUnnecessaryCode.opacity`.
- Removed the commented-out color entries from the theme file.
- Added an icon and a Marketplace screenshot.
