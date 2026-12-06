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

**Open Recent**, **Export as PDF…**, **Export as HTML…** and **Export as Word…** have no
shortcut. See [Export and print](Export-and-Print).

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
| **Spelling > Next Misspelling** | Cmd+; | F7 |

Undo and Redo work in Read view too, for example after you tick a task box. In Read view,
**Find…** opens the preview's find bar, and **Find and Replace…** and **Next Misspelling**
do nothing.

## View menu

| Command | macOS | Windows and Linux |
| --- | --- | --- |
| **Edit** (Edit view) | Cmd+1 | Ctrl+1 |
| **Split** (Split view) | Cmd+2 | Ctrl+2 |
| **Read** (Read view) | Cmd+3 | Ctrl+3 |
| **Split Right** | Cmd+\ | Ctrl+\ |

**Show Outline**, **Show Toolbar** and **Split Down** have no shortcut.

## Window menu

| Command | macOS | Windows and Linux |
| --- | --- | --- |
| **Show Next Tab** | Shift+Cmd+] or Ctrl+Tab | Ctrl+Tab or Ctrl+Page Down |
| **Show Previous Tab** | Shift+Cmd+[ or Ctrl+Shift+Tab | Ctrl+Shift+Tab or Ctrl+Page Up |
| **Minimize** | Cmd+M | – |

On Linux the **Window** menu has only the two tab commands.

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
| Open the lint card for the issue at the cursor | Option+Enter | Alt+Enter |
| In the lint card: run the focused button (**Fix** or **Turn off this rule**) | Enter | Enter |
| In the lint card: move between its buttons | Tab, Shift+Tab | Tab, Shift+Tab |
| In the lint card: close it and go back to the text | Escape | Escape |
| In the lint list: move between issues | Up, Down | Up, Down |
| In the lint list: go to the issue | Enter | Enter |
| Close the lint list | Escape | Escape |

The lint card opens with focus on its first **Fix** button. To open the lint list, click
the lint count in the status bar. See [Lint rules](Lint-Rules).

## Spelling keys

| Action | macOS | Windows and Linux |
| --- | --- | --- |
| Go to the next misspelt word and open its card | Cmd+; | F7 |
| Open the spelling card for the word at the cursor | Option+Enter | Alt+Enter |
| Open the right-click menu for the word at the cursor | – | Menu key or Shift+F10 |
| In the spelling card: use the focused suggestion or button | Enter | Enter |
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

## Outline and tabs

| Action | macOS | Windows and Linux |
| --- | --- | --- |
| Outline: move between headings | Up, Down, Home, End | Up, Down, Home, End |
| Outline: go to the heading | Enter | Enter |
| Close the focused tab (not a pinned tab) | Delete or Backspace | Delete or Backspace |
| Stop dragging a tab | Escape | Escape |

## What Escape does

Escape closes one thing at a time, in this order:

1. In the editor, an open find panel closes first.
2. Next, an open lint list closes. Your selection in the editor stays.
3. Otherwise the editor handles Escape as usual.

Outside the editor, Escape closes the lint list. In the lint card and the Read find bar,
Escape closes only that card or bar. On macOS, Escape never takes a window out of full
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
