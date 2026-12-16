The sidebar runs down the left side of each document window. It has two views:

- **Files** shows a folder you open, as a tree of its Markdown files.
- **Outline** shows the headings of the document in the active tab.

Each window has its own sidebar and can have its own folder open. The sidebar stays when
no document is open.

Where this page says Cmd, use Ctrl on Windows and Linux. For every key, see
[Keyboard shortcuts](Keyboard-Shortcuts#sidebar).

![The sidebar in Files: a folder open, a sub-folder expanded, the active tab's file highlighted and a file with unsaved changes marked ●](images/sidebar-files.png)

## Show, hide and fold the sidebar

- **Switch view.** Click **Files** or **Outline** at the top of the sidebar.
- **Go straight to a view.** Choose **View > Files** (Shift+Cmd+E) or **View > Outline**
  (Shift+Cmd+O). The sidebar shows in that view, even if it was folded or hidden, and
  focus moves into it.
- **Fold it.** Click **«** (**Fold Sidebar**) at the top of the sidebar. It folds to a
  narrow strip with a **Files** button, an **Outline** button and **»**
  (**Unfold Sidebar**). The button for the current view is lit. Click **Files** or
  **Outline** to unfold the sidebar in that view, or **»** to unfold it in the last view.
- **Hide it.** Untick **View > Show Sidebar**, or click **Sidebar** on the toolbar. The
  strip goes too, and your tabs take the whole width. Do the same again to show it.

![The sidebar folded to a narrow strip, with the Files, Outline and » buttons](images/sidebar-folded.png)

### Resize the sidebar

Drag the sidebar's right edge. The sidebar can be 160 to 480 px wide, and Files and Outline
share one width. Double-click the edge to go back to 210 px. In a narrow window the
sidebar gets narrower, so the tabs keep at least 320 px.

To resize it from the keyboard, press Tab until the edge has focus. Then press Right Arrow
to widen it by 16 px, or Left Arrow to narrow it by 16 px.

## Outline

![Outline view, with the document's headings and the current heading marked](images/sidebar-outline.png)

Outline lists the headings of the active tab.

- Click a heading to go to it.
- The heading you are reading is marked as you scroll.
- If a heading is too long to fit, hover over it to see all of it.
- With the keyboard, use Up, Down, Home and End to move between headings, and Enter to go
  to one.

With no tab open, Outline says "Open a document to see its outline." A document with no
headings shows "No headings".

## Open a folder

You can open a folder in any of these ways:

- Choose **File > Open Folder…** and choose the folder.
- In Files, with no folder open, click **Open Folder…**, or a folder under
  **Recent folders**.
- Choose a folder from **File > Open Recent**. Folders come after the recent files, and
  each path ends in `/` (`\` on Windows).
- Run the `lintel` command with a folder, such as `lintel ~/notes`. You can give files with
  it: `lintel ~/notes ~/notes/plan.md` opens the folder and `plan.md`. A file name with no
  folder is taken from the terminal's current folder. If Lintel is already running,
  the folder opens in a Lintel window that is open.
- Drop a folder from Finder, Explorer or your file manager onto a Lintel window.

The folder opens in the sidebar's Files view, in place of any folder that was open in that
window. Your open tabs stay open.

A window opens one folder at a time. If you drop or give more than one, Lintel opens the
first, and the status bar says how many it did not open, such as "Lintel opens one folder
per window. 1 folder was not opened."

When a folder opens from the command line or a drop, your keyboard focus stays where it
was, unless it was in Files. Then it moves to the new folder's tree.

![Files with no folder open: the Open Folder… button and the Recent folders list](images/sidebar-no-folder.png)

### Close a folder

Choose **File > Close Folder**. Files then says "No folder open." Your open tabs stay open.
**Close Folder** is greyed out when the window has no folder open.

### Recent folders

When no folder is open, Files lists the folders you opened last under **Recent folders**.
Each shows its name above its path. On macOS and Linux, a folder inside your home folder
shows as `~/…`. **File > Open Recent** lists the same folders.

- Both lists show up to 5 folders. If **Settings > Files > Recent files to show** is set
  lower than 5, they show that many. At 0, Files shows no list and **File > Open Recent**
  is hidden.
- **File > Open Recent > Clear Menu** clears the recent folders and the recent files.
- A folder that has been moved or deleted leaves the lists.

## The Files tree

### What Files shows

- Markdown files, which are files ending in `.md` or `.markdown`.
- Folders that hold Markdown files somewhere inside them. A folder you make with
  **New Folder** shows even while it is empty.
- Folders first, then files, each in name order. Letter case is ignored, and numbers sort
  as numbers, so `chapter-2.md` comes before `chapter-10.md`.

Files does not show names that start with a dot, such as `.git`, or `node_modules`. It
does not show links to folders. If a folder holds more than 5,000 Markdown files and
folders, Files shows 5,000 of them and then "More items not shown." A folder with no Markdown files says "No
Markdown files in this folder."

### The active file

Files highlights the file in the active tab. It opens the folders above that file and
scrolls it into view. A file with unsaved changes shows ● after its name.

![The Files view in the dark theme, with the active tab's file highlighted and a file with unsaved changes marked ●](images/sidebar-files-dark.png)

### Open files and folders

- Click a file to open it in a tab. If the file is already open in another window, that
  window comes to the front.
- Click a folder, or its arrow, to open or close it.

### Use the tree with the keyboard

Press F6 until focus is in the sidebar, or choose **View > Files**. Each row you move to with
the keyboard shows a ring in the accent colour.

| Action | macOS | Windows and Linux |
| --- | --- | --- |
| Move between rows | Up, Down, Home, End | Up, Down, Home, End |
| Open a folder, then move to its first item | Right | Right |
| Close a folder, or go to the folder above | Left | Left |
| Open a file, or open or close a folder | Enter | Enter |
| Go to the next row whose name starts with the letters you type | Type the letters | Type the letters |
| Rename | F2 | F2 |
| Move to the Trash (Recycle Bin on Windows) | Cmd+Backspace or Delete | Delete |
| Open the row's right-click menu | Shift+F10 | Shift+F10 or the Menu key |

On a Mac keyboard, Backspace is the key marked **delete** (⌫), and Delete is forward
delete (⌦).

## Make a new file or folder

The Files header shows the folder's name and three buttons: **New File**, **New Folder**
and **Collapse All**.

1. Click **New File** or **New Folder**. A field opens in the tree.
2. Type a name. For a file, Lintel adds `.md` to a name that has no extension.
3. Press Enter.

To cancel, press Escape. If you click somewhere else instead, Lintel makes the item when
the name can be used, and makes nothing when it cannot.

A new file opens in a tab. A new folder's row is selected.

The buttons in the header make the item at the top of the open folder. The **New File**
and **New Folder** items in a row's right-click menu make it inside that folder, or next to
that file.

![New File's field in the Files tree, with a name typed in it](images/files-new-file.png)

### Names Lintel refuses

Lintel refuses a name that would not work on every computer, or that is already taken. It
says why under the field. For example, a name cannot:

- be empty, or be `.` or `..`;
- contain `/`, `\`, `<`, `>`, `:`, `"`, `|`, `?` or `*`;
- end in a space or a dot;
- be a name that Windows keeps for itself, such as `CON`;
- start with a dot, or be `node_modules`, because Files hides those names;
- be the name of an item that is already there.

A new file's name must end in `.md` or `.markdown`.

## Rename a file or folder

1. Select the row and press F2, or choose **Rename…** from its right-click menu. The name
   becomes a field. For a file, the part before the extension is selected; for a folder,
   the whole name.
2. Type the new name and press Enter. To cancel, press Escape.

The same name rules apply as for a new file or folder. You can change only the letter case,
such as `todo.md` to `Todo.md`.

Open tabs follow the new name, with any unsaved changes, in every window. This includes
tabs of files inside a folder you rename.

Lintel refuses to rename an item to the name of a file that is still open in a tab. Close
that tab first, or choose another name.

![The rename field on a row in the Files tree, with the name before .md selected](images/files-rename.png)

## Move a file or folder to the Trash

1. Select the row and press Delete, or Cmd+Backspace on macOS. Or choose
   **Move to Trash** from its right-click menu. On Windows it is **Move to Recycle Bin**.
2. Lintel asks first, for example "Move “plan.md” to the Trash?". For a folder, the prompt
   says how many Markdown files it holds. If a file is open with unsaved changes, the prompt
   says that its tab will close and the changes will be lost.
3. Choose **Move to Trash** (**Move to Recycle Bin** on Windows), or **Cancel**.

**Cancel** has focus when the prompt opens, so Enter and Escape both cancel.

Lintel never deletes anything for good. If the move fails, Lintel says why, and the item
stays where it was.

The item's tabs close in the window you used. In other windows they stay open, marked
**Deleted on disk**, with their text kept.

Lintel cannot undo a move to the Trash. To get an item back, restore it from the Trash or
the Recycle Bin.

![The prompt that asks whether to move a folder to the Trash, with the number of Markdown files it holds](images/trash-prompt.png)

## Right-click menus

Right-click a file or folder for these items:

- **Open** opens the file in a tab.
- **Open to the Side** opens the file in a new group to the right of the active group. If
  the file is already open in this window, you get a second view of it.
- **New File** and **New Folder**.
- **Rename…**
- **Move to Trash** (**Move to Recycle Bin** on Windows).
- **Reveal in Finder** on macOS, **Show in Explorer** on Windows, or **Show in Folder** on
  Linux, which shows the item in your file manager.
- **Copy Path** copies the item's full path.

**Open** and **Open to the Side** are greyed out for a folder.

![The right-click menu of a file in the Files tree, from Open to Copy Path](images/files-row-menu.png)

Right-click the Files header, or the space below the list, for **New File**,
**New Folder** and **Collapse All**. **Collapse All** closes every folder in the tree.

![The right-click menu of the empty space below the Files list: New File, New Folder and Collapse All](images/files-header-menu.png)

To open a row's menu from the keyboard, press Shift+F10, or the Menu key on Windows and
Linux. The menu opens at the mouse pointer, not next to the row.

## When files change outside Lintel

Files updates by itself when another app adds, renames or deletes files or folders in the
open folder. Every window with that folder open updates.

Some folders do not update by themselves:

- **A folder opened by a network path**, such as `\\server\share`, updates each time you
  come back to its window.
- **A folder too large to watch** updates each time you come back to its window. The status
  bar says "This folder is too large to watch. Lintel updates the list when you return to
  the window." On Linux this can happen to a folder with many sub-folders, including
  folders Files does not show, such as `.git` and `node_modules`.
- **Some other network folders**, such as NFS, or SMB under `/Volumes` on macOS, may not
  update at all. Close and open a folder in the tree to see its latest contents. For items
  at the top of the open folder, choose **File > Close Folder** and open the folder again.

If the open folder itself is deleted, Files says "This folder is no longer there." with
**Open Folder…** and **Close Folder** buttons.

For more, see the
[known issues](https://github.com/robgaskell/lintel/blob/main/docs/known-issues.md#network-folders-that-are-not-unc-paths-may-not-update).

## What Lintel keeps when you restart

When you quit and reopen Lintel, each window keeps:

- its open folder;
- whether the sidebar shows, and whether it is folded;
- its view, Files or Outline;
- its width.

A window that had a folder open but no tabs comes back too. If its folder has been moved or
deleted, the status bar says, for example, "The folder notes from last session was not
found.", and Files says "No folder open."

If you update from Lintel 0.3.0 or earlier, the sidebar keeps the outline's width, and
whether it was folded or hidden.
