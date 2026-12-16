This page explains how to use Lintel with the keyboard, with a screen reader, and with
low vision. Lintel's accessibility work comes in two parts. Lintel 0.3.0 brought the first
part. The sidebar in 0.4.0 was built to the same standard. For what is not done yet, see
[What is not done yet](#what-is-not-done-yet).

Where this page says Cmd, use Ctrl on Windows and Linux.

## Use Lintel with the keyboard

![A row in the Files tree with the keyboard focus ring round it](images/keyboard-focus.png)

### Move between the areas of a window

Press F6 to move focus to the next area of the window, and Shift+F6 to move back. The
areas are, in order:

1. the toolbar;
2. the sidebar;
3. the document in the active tab, or **Open a file** when no tab is open;
4. the status bar.

F6 skips an area that is hidden, such as the toolbar after you untick
**View > Show Toolbar**. The same keys are in the **Window** menu, as
**Focus Next Area** and **Focus Previous Area**. They are the same on every system. On a
Mac laptop whose top row of keys controls the brightness and sound, press Fn+F6.

In the sidebar, F6 stops on:

- in Files, the row of the active tab's file if it shows, or else the first row;
- in Files with no folder open, **Open Folder…**;
- in Outline, the current heading, or the **Outline** tab if the document has no headings;
- when the sidebar is folded, the strip's button for the current view.

In the status bar, F6 stops on its first button, such as the lint count. If the status bar
has no button, it takes focus itself, and screen readers call it "Status bar".

### Tabs and documents

- When you switch tabs, by keyboard, menu or mouse, focus goes to the document shown: the
  page in Read, or the editor otherwise.
- When you close the active tab, focus goes to the document now shown. When no tab is left,
  it goes to **Open a file**.
- When you close a tab that is not active, with Delete or Backspace, focus goes to the tab
  that takes its place.
- The **Window** menu has some of the items of a tab's right-click menu, for the active
  tab:
  **Pin Tab**, **Close Other Tabs**, **Close Tabs to the Right**, **Close All Tabs**,
  **Open in New Window**, **Copy Path**, and **Reveal in Finder** (**Show in Explorer** on
  Windows, **Show in Folder** on Linux).

### Lint and spelling

- **Edit > Lint > Next Lint Problem** (Cmd+' on macOS, F8 on Windows and Linux) moves the
  cursor to the next lint problem and opens its card. After the last problem it goes back
  to the first. See [Lint rules](Lint-Rules#go-to-the-next-problem).
- **Edit > Lint > Show Fixes at Cursor** (Option+Enter on macOS, Alt+Enter on Windows and
  Linux) opens the card for the problem at the cursor.
- **Edit > Spelling > Next Misspelling** (Cmd+; on macOS, F7 on Windows and Linux) goes to
  the next misspelt word.
- In a lint or spelling card, Enter or Space presses the button that has focus.

### Status bar notices

Some status bar notices have more to say, such as why a file did not open. Such a notice is
a button. Press it to see the details in a panel above the status bar. Press Escape to
close the panel.

A notice stays while it has focus. Otherwise it goes 10 seconds after it appears or after
your last key press,
when you edit the document, when you press Escape, or when the next notice comes. Pressing
Shift, Ctrl, Alt or Cmd, or moving the mouse, does not clear it.

### Wide tables, code, diagrams and formulas

In the rendered page, a table, code block, diagram or display formula that is wider than
its box can take focus. Press Tab to reach it, then use the Left and Right Arrow keys to
scroll it sideways.

### The sidebar

- In the tabs at the top of the sidebar, Left and Right Arrow switch between **Files** and
  **Outline** at once. Home and End go to the first and last.
- The Files tree has its own keys. See
  [Sidebar and folders](Sidebar-and-Folders#use-the-tree-with-the-keyboard).
- To resize the sidebar, press Tab until its edge has focus, then use the Left and Right
  Arrow keys. Each press changes the width by 16 px.

### Settings

When you choose a section in Settings, focus moves to the section's heading at the top.
Press Tab to reach its first control.

## Use Lintel with a screen reader

Lintel's manual checks use VoiceOver on macOS, Narrator on Windows and Orca on Linux.

### Names

- **Editors and pages** are named after their file, such as "notes.md, Markdown source" and
  "notes.md, preview". A second view of the same file adds "view 2". The names follow
  **Save As**.
- **The window title** names the active tab, such as "notes.md — Lintel", so you can tell
  windows apart. With no tab open, it is "Lintel".
- **Tabs** say their file name, then "pinned", "unsaved changes", and "updated",
  "deleted on disk" or "changed on disk" when these apply. For example: "notes.md, pinned,
  unsaved changes".
- **Outline rows** say their level, such as "Goals, heading level 2".
- **The Files tree** is called "Files in" and the folder's name, such as "Files in notes".
  Each row says its name, its level and its place, such as "2 of 4", and a folder says
  whether it is expanded or collapsed. The active tab's file is read as selected. A file
  with unsaved changes is read as, for example, "chapter-10.md, unsaved changes".
- **The sidebar's tabs** are a tab list called "Sidebar view".
- **Formatting buttons** show their shortcut in the tooltip, such as "Bold (⌘B)", or
  "Bold (Ctrl+B)" on Windows and Linux. Screen readers read it after the button's name.
- **A window with no tabs** has a heading "Lintel" that screen readers find and that does
  not show on screen.
- **Settings** has a heading for each section and for each group in it, such as **Theme**
  and **Accent colour**.

### What is read out when it appears

Screen readers read these when they appear, without you moving to them:

- the update bar, the bar that says a file changed on disk, and the bar that says web
  images were blocked;
- the notice that a large file's preview is off, and the message when a page could not be
  shown;
- "Installing update…";
- status bar notices, such as "No more lint problems";
- after a rename or a move to the Trash in Files, a sentence such as "Renamed to
  chapter-1.md." This is read out only, not shown;
- problems in Settings, such as a change that could not be saved.

A tab in the background stays quiet until you show it.

### Diagrams, formulas and images

- **A Mermaid diagram** is read as one image. Its name comes from the diagram's `accTitle:`
  line, and its description from its `accDescr:` line or `accDescr { … }` block. A diagram
  with no `accTitle:` is called "Diagram". This works in the page, in print and in exported
  HTML. For example:

  ````markdown
  ```mermaid
  graph TD
    accTitle: Sales
    accDescr: Sales went up each month
    Jan --> Feb --> Mar
  ```
  ````

- **A formula that cannot be drawn** is read as its source, then the error message.
- **An image** is read by its alt text, then the reason if it cannot be shown, such as
  "Save the document to show relative images." In print and exported HTML, the reason is
  always "Image not available", so no path on your computer is shared.
- **A wide table** is called "Table", and a wide code block "Code". A table is still read as
  a table, with its rows and columns.

## See where you are

- **Focus line.** The editor or page that has focus shows a thin line in the accent colour
  along its top. The highlight on the cursor's line shows only in the editor that has
  focus.
- **Focus ring.** Each control you reach with the keyboard shows a visible ring.
- **Control edges.** Text fields, menus, buttons, colour pickers and the find bar have an
  edge with a contrast of at least 3 to 1 against the page and the window.
- **Links** in the page, in print and in exported HTML are underlined, not only coloured.
- **The current search match** has a second sign as well as its brighter colour: an
  outline in the editor, and an outline or an underline in Read.
- **The toolbar's Sidebar button** shows a thin border while the sidebar shows, as well as
  its colour.
- **Custom colours.** In **Settings > Appearance > Custom…**, Lintel says in plain words
  which colours are hard to tell apart, such as "The accent colour is too faint on the
  page." You can still save any colours.

## Targets

- The close buttons of Find, in the editor and in Read, and of the web images bar, are at
  least 24 by 24 px.
- The status bar's lint count, **Fix all** and update buttons are at least 24 px tall.
- The Files header's **New File** and **New Folder** buttons are at least 24 by 24 px.
- Long lint messages and the web images bar's text wrap onto more lines instead of being
  cut off.

## What is not done yet

The second part of the work will add:

- zooming the whole window, so the toolbar, tabs and status bar grow with the text;
- using Lintel in a window 320 px wide without scrolling sideways;
- resizing panes, moving tabs within a group, and moving tabs between groups from the
  keyboard;
- Windows High Contrast themes;
- underlined access keys in the menus on Windows and Linux.

Some gaps are known now. For example, when a screen reader reads the whole editor, it stops a
little past the lines on screen. Read the document in Read instead. For the full list, see
[Accessibility in the known issues](https://github.com/robgaskell/lintel/blob/main/docs/known-issues.md#accessibility).

To report a problem, [open an issue](https://github.com/robgaskell/lintel/issues).
