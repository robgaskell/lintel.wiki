Lintel works with the keyboard, a screen reader and low vision. For gaps, see
[What is not done yet](#what-is-not-done-yet).

Where this page says Cmd, use Ctrl on Windows and Linux.

## Use Lintel with the keyboard

![A row in the Files tree with the keyboard focus ring round it](images/keyboard-focus.png)

### Move between the areas of a window

Press F6 to move to the next area, and Shift+F6 to move back. On a Mac laptop, you may need
Fn+F6. The areas are, in order:

1. the toolbar;
2. the sidebar;
3. the document, or **Open a file** when no tab is open;
4. the status bar.

F6 skips hidden areas. In the sidebar, it stops on the active tab's file in Files, or the
current heading in Outline. In the status bar, it stops on the first button. The same
commands are **Window > Focus Next Area** and **Focus Previous Area**.

### Tabs and documents

- When you switch tabs or close the active one, focus goes to the document shown, or to
  **Open a file** when no tab is left.
- The **Window** menu holds some of the active tab's right-click items, such as **Pin Tab**,
  **Close Other Tabs** and **Copy Path**.
- Delete or Backspace closes the focused tab, unless it is pinned.

### Lint and spelling

See [Lint keys](Keyboard-Shortcuts#lint-keys) and [Spelling keys](Keyboard-Shortcuts#spelling-keys).
In a lint or spelling card, Enter or Space presses the focused button.

### Status bar notices

Some notices are buttons: press one for details, and Escape to close the details. A notice
goes when the next one comes, when you edit, when Escape has nothing else to close, or after
10 seconds with no key press. It stays while it has focus.

### Wide tables, code, diagrams and formulas

In the page, press Tab to reach a wide table, code block, diagram or formula, then Left and
Right Arrow to scroll it.

### The sidebar

- In the sidebar's tabs, Left and Right Arrow switch between **Files** and **Outline**.
- For the Files tree, see [Files tree keys](Keyboard-Shortcuts#files-tree).
- To resize the sidebar, see [Resize the sidebar](Sidebar-and-Folders#resize-the-sidebar).

### Settings

Choosing a section moves focus to its heading. Press Tab to reach its controls.

## Use Lintel with a screen reader

Lintel is checked with VoiceOver on macOS, Narrator on Windows and Orca on Linux.

### Names

- **Editors and pages:** named after their file, such as "notes.md, Markdown source" and
  "notes.md, preview". A second view of a file adds "view 2".
- **Window title:** names the active tab, such as "notes.md — Lintel". A window with no
  tabs has a heading "Lintel" that screen readers find.
- **Tabs:** the file name, then "pinned", "unsaved changes", "updated", "deleted on disk"
  or "changed on disk" when these apply.
- **Outline rows:** say their level, such as "Goals, heading level 2".
- **Files tree:** called "Files in notes", for a folder called notes. Rows say their name,
  level and place, such as "2 of 4". The active tab's file is read as selected.
- **Sidebar tabs:** a tab list called "Sidebar view".
- **Formatting buttons:** the shortcut follows the name, such as "Bold (⌘B)".

### What is read out when it appears

Screen readers read these without you moving to them:

- the update bar, and the bars for a file changed on disk and for blocked web images;
- the notice that a large file's preview is off, and errors when a page cannot be shown;
- "Installing update…" and status bar notices;
- after a rename or move to the Trash in Files, a sentence such as "Renamed to
  chapter-1.md.";
- problems in Settings.

A tab in the background stays quiet until you show it.

### Diagrams, formulas and images

- **Mermaid diagram:** read as one image, named by `accTitle:` and described by `accDescr:`
  or an `accDescr { … }` block. Without `accTitle:`, it is called "Diagram". This works in
  the page, print and exported HTML:

  ````markdown
  ```mermaid
  graph TD
    accTitle: Sales
    accDescr: Sales went up each month
    Jan --> Feb --> Mar
  ```
  ````

- **Formula that cannot be drawn:** read as its source, then the error.
- **Image:** read by its alt text, then why it cannot be shown. In print and exported HTML,
  the reason is always "Image not available", so no local path is shared.
- **Wide table or code block:** called "Table" or "Code". A table is still read as a table.

## See where you are

- **Focus line:** the editor or page with focus has a thin accent-colour line along its
  top. Only that editor highlights the cursor's line.
- **Focus ring:** each control you reach with the keyboard shows a ring.
- **Control edges:** fields, menus, buttons, colour pickers and the find bar have edges
  with at least 3 to 1 contrast.
- **Links:** underlined in the page, in print and in exported HTML.
- **Current search match:** an outline in the editor, and an outline or underline in Read,
  as well as a brighter colour.
- **Sidebar button:** a thin border while the sidebar shows.
- **Custom colours:** **Settings > Appearance > Custom…** says which colours are hard to
  tell apart.

## Targets

- **24 by 24 px or more:** the close buttons of Find and the web images bar, and **New File**
  and **New Folder** in Files.
- **24 px tall or more:** the status bar's lint count, **Fix all** and update buttons.
- **Long text wraps:** lint messages and the web images bar are never cut off.

## What is not done yet

Planned:

- zooming the whole window, so the toolbar, tabs and status bar grow with the text;
- a window 320 px wide without scrolling sideways;
- resizing panes and moving tabs from the keyboard;
- Windows High Contrast themes;
- underlined access keys in the menus on Windows and Linux.

A screen reader reading the whole editor stops a little past the lines on screen: use Read
instead. See
[Accessibility in the known issues](https://github.com/robgaskell/lintel/blob/main/docs/known-issues.md#accessibility).

To report a problem, [open an issue](https://github.com/robgaskell/lintel/issues).
