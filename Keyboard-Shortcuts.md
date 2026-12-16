This page lists every keyboard shortcut in Lintel. Each table shows the macOS key and the
Windows and Linux key side by side. For what each command does, see [Features](Features).

On macOS, Cmd is the Command key (⌘) and Option is the Option key (⌥). Lintel's menus and
toolbar tooltips show the same keys.

## Lintel menu (macOS only)

On Windows and Linux, **Settings…** and **Exit** are at the end of the **File** menu.

| Command | macOS | Windows and Linux |
| --- | --- | --- |
| **Settings…** | Cmd+, | Ctrl+, |
| **Hide Lintel** | Cmd+H | – |
| **Hide Others** | Option+Cmd+H | – |
| **Quit Lintel** (**Exit** on Windows and Linux) | Cmd+Q | Ctrl+Q |

Lintel asks about unsaved changes before it quits.

## File menu

| Command | macOS | Windows and Linux |
| --- | --- | --- |
| **New** | Cmd+N | Ctrl+N |
| **Open…** | Cmd+O | Ctrl+O |
| **Save** | Cmd+S | Ctrl+S |
| **Save As…** | Shift+Cmd+S | Ctrl+Shift+S |
| **Close Tab** | Cmd+W | Ctrl+W |
| **Print…** | Cmd+P | Ctrl+P |

**Close Tab** closes the active tab. With no tab open, it closes the window. In the
Settings window, it closes Settings.

**Open Folder…**, **Open Recent**, **Close Folder**, **Export as PDF…**,
**Export as HTML…** and **Export as Word…** have no shortcut. See
[Sidebar and folders](Sidebar-and-Folders) and [Export and print](Export-and-Print).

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

Undo and Redo work in Read view too, for example after you tick a task box. In Read view,
**Find…** opens the preview's find bar, and **Find and Replace…**, the **Lint** items and
**Next Misspelling** do nothing.

## View menu

| Command | macOS | Windows and Linux |
| --- | --- | --- |
| **Edit** (Edit view) | Cmd+1 | Ctrl+1 |
| **Split** (Split view) | Cmd+2 | Ctrl+2 |
| **Read** (Read view) | Cmd+3 | Ctrl+3 |
| **Files** | Shift+Cmd+E | Ctrl+Shift+E |
| **Outline** | Shift+Cmd+O | Ctrl+Shift+O |
| **Split Right** | Cmd+\ | Ctrl+\ |

**Files** and **Outline** show the sidebar in that view and move focus into it.
**Show Sidebar**, **Show Toolbar** and **Split Down** have no shortcut.

## Window menu

| Command | macOS | Windows and Linux |
| --- | --- | --- |
| **Show Next Tab** | Shift+Cmd+] or Ctrl+Tab | Ctrl+Tab or Ctrl+Page Down |
| **Show Previous Tab** | Shift+Cmd+[ or Ctrl+Shift+Tab | Ctrl+Shift+Tab or Ctrl+Page Up |
| **Focus Next Area** | F6 | F6 |
| **Focus Previous Area** | Shift+F6 | Shift+F6 |
| **Minimize** | Cmd+M | – |

**Focus Next Area** and **Focus Previous Area** move focus between the toolbar, the
sidebar, the document and the status bar. On a Mac laptop whose top row of keys controls
the brightness and sound, press Fn+F6. See [Accessibility](Accessibility).

The **Window** menu also has items for the active tab, with no shortcut: **Pin Tab**
(**Unpin Tab** on a pinned tab), **Close Other Tabs**, **Close Tabs to the Right**,
**Close All Tabs**, **Open in New Window**, **Copy Path**, and **Reveal in Finder**
(**Show in Explorer** on Windows, **Show in Folder** on Linux).

On Linux the **Window** menu has no **Minimize** or **Maximize**.

## Help menu

The **Help** menu has no shortcuts.

## Formatting in the editor

These work while the cursor is in the editor, in Edit or Split view. They match the
buttons on the formatting bar.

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

Press Cmd+F or Ctrl+F to open the find panel.

| Action | macOS | Windows and Linux |
| --- | --- | --- |
| Next match | Cmd+G or F3, or Enter in the find field | Ctrl+G or F3, or Enter in the find field |
| Previous match | Shift+Cmd+G or Shift+F3, or Shift+Enter in the find field | Ctrl+Shift+G or Shift+F3, or Shift+Enter in the find field |
| Replace the next match | Enter in the replace field | Enter in the replace field |
| Close the find panel | Escape | Escape |

## Lint keys

| Action | macOS | Windows and Linux |
| --- | --- | --- |
| Go to the next lint problem and open its card | Cmd+' | F8 |
| Open the lint card for the issue at the cursor | Option+Enter | Alt+Enter |
| In the lint card: run the focused button (**Fix** or **Turn off this rule**) | Enter or Space | Enter or Space |
| In the lint card: move between its buttons | Tab, Shift+Tab | Tab, Shift+Tab |
| In the lint card: close it and go back to the text | Escape | Escape |
| In the lint list: move between issues | Up, Down | Up, Down |
| In the lint list: go to the issue | Enter | Enter |
| Close the lint list and go back to the lint count | Escape | Escape |

The lint card opens with focus on its first **Fix** button. To open the lint list, click
the lint count in the status bar. See [Lint rules](Lint-Rules).

## Spelling keys

| Action | macOS | Windows and Linux |
| --- | --- | --- |
| Go to the next misspelt word and open its card | Cmd+; | F7 |
| Open the spelling card for the word at the cursor | Option+Enter | Alt+Enter |
| Open the right-click menu for the word at the cursor | – | Menu key or Shift+F10 |
| In the spelling card: use the focused suggestion or button | Enter or Space | Enter or Space |
| In the spelling card: move between its buttons | Tab, Shift+Tab | Tab, Shift+Tab |
| In the spelling card: close it and go back to the text | Escape | Escape |
| Language in the status bar: open its list | Enter or Space | Enter or Space |
| In the language list: move between languages | Up, Down | Up, Down |
| In the language list: close it | Escape | Escape |

Option+Enter or Alt+Enter opens the spelling card when the cursor is in a misspelt word,
and the lint card otherwise. The spelling card opens with focus on its first suggestion.
See [Spelling](Features#spelling).

## Read view

| Action | macOS | Windows and Linux |
| --- | --- | --- |
| Open the find bar | Cmd+F | Ctrl+F |
| Next match | Enter in the find field | Enter in the find field |
| Previous match | Shift+Enter in the find field | Shift+Enter in the find field |
| Close the find bar | Escape | Escape |
| Tick or untick the focused task box | Space | Space |

## Sidebar

| Action | macOS | Windows and Linux |
| --- | --- | --- |
| Show Files and move focus there | Shift+Cmd+E | Ctrl+Shift+E |
| Show Outline and move focus there | Shift+Cmd+O | Ctrl+Shift+O |
| Sidebar tabs: switch between **Files** and **Outline** | Left, Right, Home, End | Left, Right, Home, End |
| Outline: move between headings | Up, Down, Home, End | Up, Down, Home, End |
| Outline: go to the heading | Enter | Enter |
| Sidebar edge: widen or narrow by 16 px | Right, Left | Right, Left |

### Files tree

| Action | macOS | Windows and Linux |
| --- | --- | --- |
| Move between rows | Up, Down, Home, End | Up, Down, Home, End |
| Open a folder, then move to its first item | Right | Right |
| Close a folder, or go to the folder above | Left | Left |
| Open a file, or open or close a folder | Enter | Enter |
| Go to the next row whose name starts with the letters you type | Type the letters | Type the letters |
| Rename the file or folder | F2 | F2 |
| In the name field: make or rename the item | Enter | Enter |
| In the name field: cancel | Escape | Escape |
| Move the file or folder to the Trash (Recycle Bin on Windows) | Cmd+Backspace or Delete | Delete |
| Open the row's right-click menu | Shift+F10 | Shift+F10 or the Menu key |

On a Mac keyboard, Backspace is the key marked **delete** (⌫), and Delete is forward
delete (⌦). See [Sidebar and folders](Sidebar-and-Folders).

## Tabs

| Action | macOS | Windows and Linux |
| --- | --- | --- |
| Close the focused tab (not a pinned tab) | Delete or Backspace | Delete or Backspace |
| Stop dragging a tab | Escape | Escape |

## Status bar notices

| Action | macOS | Windows and Linux |
| --- | --- | --- |
| Open the details of a notice with more to say | Enter or Space | Enter or Space |
| Close the details | Escape | Escape |

## What Escape does

Escape closes one thing at a time, in this order:

1. In the editor, an open find panel closes first.
2. Next, an open lint list closes. Your selection in the editor stays.
3. Otherwise the editor handles Escape as usual.

Outside the editor, Escape closes the lint list. In the lint card and the Read find bar,
Escape closes only that card or bar. In the Move to Trash prompt, Escape cancels.

An Escape that closes nothing else also clears a status bar notice. On macOS, Escape never takes a window out of full
screen.

## Standard editing keys

The editor is CodeMirror 6. Its standard keys for moving the cursor, selecting, and
deleting work as usual. See the
[CodeMirror default keymap](https://codemirror.net/docs/ref/#commands.defaultKeymap).

## Platform notes

- Windows: Lintel turns off WebView2's own keys (such as F5, the zoom keys and F12), so
  Ctrl+P and Ctrl+F reach only Lintel. This is not checked on a real machine yet. See
  [known issues](https://github.com/robgaskell/lintel/blob/main/docs/known-issues.md).
- Windows and Linux: a menu click within 1 second of the same shortcut can be dropped. See
  [known issues](https://github.com/robgaskell/lintel/blob/main/docs/known-issues.md).
- Windows and Linux: a key pressed with AltGr never runs a menu shortcut, so it types its
  character as usual.
