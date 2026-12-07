# Changelog

Changes since the 3.10.3 release (2026-08-20). The version number and date
for the next release are not decided yet.

## Unreleased

### Added

- **`tabular` import (F2)**: the LaTeX import now also reads a basic
  `tabular` environment, in addition to `tblr` / `longtblr` / `talltblr` /
  `tabularx`. As with `tabularx`, the goal is an editable starting point rather
  than a perfect round trip.
  - Rules (`\hline`, `\cline`, booktabs rules) are not imported.
  - The original colspec is kept in the manual colspec box. Column
    decorations such as `p{3cm}` and `>{\centering\arraybackslash}` become
    `Q[...]`; vertical rules and `@{}` / `!{}` / `<{}` are dropped.
  - `\multicolumn` and `\multirow` become merged cells.
  - `\rowcolor` and `\cellcolor` become `bg=` settings in Row/Col Format and
    Cell Format (gray color models are converted, other color models are not).
  - Line-spacing arguments such as `\\[2pt]`, `\cmidrule` and `\addlinespace`
    are discarded.
  - Nested `tabular` tables are rejected with a message; `tabular*` is not
    recognized.
- **Undo for Replace All**: Ctrl+Z (⌘Z on macOS) restores the cells changed by
  the last Replace All in the table. Cells edited after the replacement are left
  as they are. The undo history is cleared when a file is loaded or a new task
  is started.
- Replace All in the settings editors (Lines / Row·Col Format / Cell Format /
  Generic) now honors the "match case" and "use regular expression" options, and
  the replacement can be undone with Ctrl+Z inside that editor.

### Fixed

- **Replace All in the settings editors failed** because it called a method
  that `ReplaceDialog` does not have (`get_texts`).
- **New Task (Ctrl+N) kept the previous table's merged cells.** It now resets
  the merges, the column widths, the bottom option checkbox and extra command,
  the search results, and the Replace All undo history along with the contents
  and settings.
- **Loading a `.tblr` file kept the previous table's merged cells** when they
  were not overwritten by the file's own merges.

### Documentation

- README: mentions `tabular` import, the Windows and macOS installers, and the
  fact that the macOS build is not code-signed (remove the quarantine attribute
  if it will not open).
- User manual: corrected descriptions that no longer matched the app (F9 is the
  template manager, the empty initial state, valid colspec specifiers, the
  last-vertical-rule shortcut) and fixed typos. Added sections for installation,
  Ctrl+N (new task), the template manager, PDF preview, language switching and
  `tblr2tex`, and updated the import and replace sections. The PDF still needs to
  be rebuilt.
