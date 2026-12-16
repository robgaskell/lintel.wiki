Every keyboard shortcut in Lintel, for macOS and for Windows and Linux. Cmd is the Command key
(⌘) and Option is the Option key (⌥). For what each command does, see [Features](Features).

## Lintel menu (macOS only)

On Windows and Linux, **Settings…** and **Exit** are at the end of the **File** menu.
Lintel asks about unsaved changes before it quits.

| Command | macOS | Windows and Linux |
| --- | --- | --- |
| **Settings…** | Cmd+, | Ctrl+, |
| **Hide Lintel** | Cmd+H | – |
| **Hide Others** | Option+Cmd+H | – |
| **Quit Lintel** (**Exit** on Windows and Linux) | Cmd+Q | Ctrl+Q |

## File menu

| Command | macOS | Windows and Linux |
| --- | --- | --- |
| **New** | Cmd+N | Ctrl+N |
| **Open…** | Cmd+O | Ctrl+O |
| **Save** | Cmd+S | Ctrl+S |
| **Save As…** | Shift+Cmd+S | Ctrl+Shift+S |
| **Close Tab** | Cmd+W | Ctrl+W |
| **Print…** | Cmd+P | Ctrl+P |

**Close Tab** closes the window when no tab is open, and closes Settings in the Settings
window. The other **File** items have no shortcut.

## Edit menu

| Command | macOS | Windows and Linux |
| --- | --- | --- |
| **Undo** | Cmd+Z | Ctrl+Z |
| **Redo** | Shift+Cmd+Z | Ctrl+Shift+Z or Ctrl+Y |
| **Cut** | Cmd+X | Ctrl+X |
| **Copy** | Cmd+C | Ctrl+C |
| **Paste** | Cmd+V | Ctrl+V |
| **Select All** | Cmd+A | Ctrl+A |
| **Find…** | Cmd+F | Ctrl+F |
| **Find and Replace…** | Option+Cmd+F | Ctrl+Alt+F |
| **Lint > Next Lint Problem** | Cmd+' | F8 |
| **Lint > Show Fixes at Cursor** | Option+Enter | Alt+Enter |
| **Spelling > Next Misspelling** | Cmd+; | F7 |

In Read view, Undo and Redo still work (for example, after you tick a task box) and **Find…**
opens the preview's find bar. **Find and Replace…**, **Lint** and **Next Misspelling** do
nothing there.

## View menu

| Command | macOS | Windows and Linux |
| --- | --- | --- |
| **Edit** (Edit view) | Cmd+1 | Ctrl+1 |
| **Split** (Split view) | Cmd+2 | Ctrl+2 |
| **Read** (Read view) | Cmd+3 | Ctrl+3 |
| **Files** | Shift+Cmd+E | Ctrl+Shift+E |
| **Outline** | Shift+Cmd+O | Ctrl+Shift+O |
| **Split Right** | Cmd+\ | Ctrl+\ |

**Files** and **Outline** show that sidebar view and move focus into it. The other **View**
items have no shortcut.

## Window menu

| Command | macOS | Windows and Linux |
| --- | --- | --- |
| **Show Next Tab** | Shift+Cmd+] or Ctrl+Tab | Ctrl+Tab or Ctrl+Page Down |
| **Show Previous Tab** | Shift+Cmd+[ or Ctrl+Shift+Tab | Ctrl+Shift+Tab or Ctrl+Page Up |
| **Focus Next Area** | F6 | F6 |
| **Focus Previous Area** | Shift+F6 | Shift+F6 |
| **Minimize** | Cmd+M | – |

F6 and Shift+F6 move focus between the toolbar, sidebar, document and status bar. On a Mac
laptop whose top keys control brightness and sound, press Fn+F6. See
[Accessibility](Accessibility).

The tab items in the **Window** menu, such as **Pin Tab** and **Copy Path**, and the **Help**
menu have no shortcut. On Linux, the **Window** menu has no **Minimize** or **Maximize**.

## Tabs

These keys are the same on every system.

| Action | Key |
| --- | --- |
| Close the focused tab (a pinned tab stays open) | Delete or Backspace |
| Stop dragging a tab | Escape |

## Formatting in the editor

In Edit or Split view, with the cursor in the editor. They match the formatting bar.

| Command | macOS | Windows and Linux |
| --- | --- | --- |
| Bold | Cmd+B | Ctrl+B |
| Italic | Cmd+I | Ctrl+I |
| Link | Cmd+K | Ctrl+K |
| Heading: none, #, ##, ###, then none again | Shift+Cmd+H | Ctrl+Shift+H |
| Bulleted list | Shift+Cmd+8 | Ctrl+Shift+8 |
| Task list | Shift+Cmd+9 | Ctrl+Shift+9 |
| Insert table | Shift+Cmd+T | Ctrl+Shift+T |
| Code block | Shift+Cmd+C | Ctrl+Shift+C |

## Find in the editor

In the find field, Enter goes to the next match and Shift+Enter to the previous one. In the
replace field, Enter replaces the next match. Escape closes the find panel.

| Action | macOS | Windows and Linux |
| --- | --- | --- |
| Next match | Cmd+G or F3 | Ctrl+G or F3 |
| Previous match | Shift+Cmd+G or Shift+F3 | Ctrl+Shift+G or Shift+F3 |

## Lint keys

These keys are the same on every system. For the next problem and the lint card, see the
[Edit menu](#edit-menu).

| Action | Key |
| --- | --- |
| Lint card: run the focused button (**Fix** or **Turn off this rule**) | Enter or Space |
| Lint card: move between its buttons | Tab, Shift+Tab |
| Lint card: close it and go back to the text | Escape |
| Lint list: move between issues | Up, Down |
| Lint list: go to the issue | Enter |
| Lint list: close it and go back to the lint count | Escape |

The lint card opens with focus on its first **Fix**. To open the lint list, click the lint
count in the status bar. See [Lint rules](Lint-Rules).

## Spelling keys

For the next misspelling, see the [Edit menu](#edit-menu).

| Action | macOS | Windows and Linux |
| --- | --- | --- |
| Open the spelling card for the word at the cursor | Option+Enter | Alt+Enter |
| Open the right-click menu for the word at the cursor | – | Menu key or Shift+F10 |

The rest are the same on every system:

| Action | Key |
| --- | --- |
| Spelling card: use the focused suggestion or button | Enter or Space |
| Spelling card: move between its buttons | Tab, Shift+Tab |
| Spelling card: close it and go back to the text | Escape |
| Language in the status bar: open its list | Enter or Space |
| Language list: move between languages | Up, Down |
| Language list: close it | Escape |

The spelling card opens with focus on its first suggestion. If the word also has a lint issue,
the card shows both. See [Spelling](Features#spelling).

## Read view

Cmd+F (Ctrl+F on Windows and Linux) opens the find bar. In the find field, Enter goes to the
next match and Shift+Enter to the previous one. Escape closes the bar. Space ticks or unticks
the focused task box.

## Sidebar

These keys are the same on every system. To show **Files** or **Outline**, see the
[View menu](#view-menu).

| Action | Key |
| --- | --- |
| Sidebar tabs: switch between **Files** and **Outline** | Left, Right, Home, End |
| Outline: move between headings | Up, Down, Home, End |
| Outline: go to the heading | Enter |
| Sidebar edge: widen or narrow by 16 px | Right, Left |

### Files tree

| Action | Key |
| --- | --- |
| Move between rows | Up, Down, Home, End |
| Open a folder, then move to its first item | Right |
| Close a folder, or go to the folder above | Left |
| Open a file, or open or close a folder | Enter |
| Go to the next row whose name starts with the letters you type | Type the letters |
| Rename the file or folder | F2 |
| Name field: make or rename the item | Enter |
| Name field: cancel | Escape |
| Move to the Trash (Recycle Bin on Windows) | Cmd+Backspace or Delete on macOS, Delete on Windows and Linux |
| Open the row's right-click menu | Shift+F10, or the Menu key on Windows and Linux |

On a Mac, Backspace is the key marked **delete** (⌫), and Delete is forward delete (⌦). See
[Sidebar and folders](Sidebar-and-Folders).

## Escape

Escape closes one thing at a time. In the editor, an open find panel closes first, then an open
lint list. On macOS, Escape never takes a window out of full screen.

## Windows and Linux

- **AltGr:** a key pressed with AltGr never runs a menu shortcut, so it types its character.
- **Menu clicks:** a menu click within 1 second of the same shortcut can be dropped. See the
  [known issue](https://github.com/robgaskell/lintel/blob/main/docs/known-issues.md#windows-and-linux-a-menu-click-just-after-its-shortcut-can-be-dropped).
- **Windows:** Lintel turns off WebView2's own keys, such as F5, F12 and the zoom keys, so Ctrl+P
  and Ctrl+F reach only Lintel.
