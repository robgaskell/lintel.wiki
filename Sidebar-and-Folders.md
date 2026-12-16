The sidebar runs down the left of each window. It has two views:

- **Files** shows a folder's Markdown files as a tree.
- **Outline** lists the headings of the active tab.

Each window has its own sidebar and folder. Where this page says Cmd, use Ctrl on Windows
and Linux. For every key, see [Keyboard shortcuts](Keyboard-Shortcuts#sidebar).

![The sidebar in Files, with the active tab's file highlighted and an unsaved file marked ●](images/sidebar-files.png)

## Show, hide and fold the sidebar

- **Switch view:** click **Files** or **Outline** at the top of the sidebar.
- **Go straight to a view:** choose **View > Files** (Shift+Cmd+E) or **View > Outline**
  (Shift+Cmd+O). This shows the sidebar and moves focus into it.
- **Fold it:** click **«** (**Fold Sidebar**). It folds to a strip with **Files**,
  **Outline** and **»** (**Unfold Sidebar**) buttons.
- **Hide it:** untick **View > Show Sidebar**, or click **Sidebar** on the toolbar.

![The sidebar folded to a strip with Files, Outline and » buttons](images/sidebar-folded.png)

### Resize the sidebar

Drag its right edge, from 160 to 480 px. Double-click the edge to go back to 210 px. The
tabs always keep at least 320 px.

From the keyboard, press Tab until the edge has focus, then Left or Right Arrow. Each press
changes the width by 16 px.

## Outline

![Outline view, with the current heading marked](images/sidebar-outline.png)

- Click a heading to go to it, or use Up, Down, Home, End and Enter.
- The heading you are reading is marked as you scroll.
- Hover over a long heading to see all of it.

## Open a folder

- Choose **File > Open Folder…**.
- In Files with no folder open, click **Open Folder…** or a folder under **Recent folders**.
- Choose a folder from **File > Open Recent**. Folders come after files and end in `/`
  (`\` on Windows).
- Run `lintel ~/notes`. Add files to open them too: `lintel ~/notes ~/notes/plan.md`.
- Drop a folder onto a Lintel window.

The folder replaces the window's open folder. Your tabs stay open. A window holds one
folder: if you give more, Lintel opens the first, and the status bar says how many it
skipped.

![Files with no folder open: the Open Folder… button and Recent folders](images/sidebar-no-folder.png)

To close the folder, choose **File > Close Folder**. Your tabs stay open.

### Recent folders

With no folder open, Files shows **Recent folders**. This list and **File > Open Recent**
show up to 5 folders.

- **Fewer folders:** set **Settings > Files > Recent files to show** below 5, and both lists
  show that many. At 0, both are gone.
- **Clear the lists:** choose **File > Open Recent > Clear Menu**. This clears recent files
  too.
- **Moved or deleted folders** drop off the lists.

## The Files tree

Files shows Markdown files (`.md` or `.markdown`) and the folders that hold them. Folders
come first, then files, in name order: `chapter-2.md` comes before `chapter-10.md`.

It hides names that start with a dot (such as `.git`), `node_modules`, and links to
folders. It shows up to 5,000 items.

The active tab's file is highlighted. A file with unsaved changes shows ● after its name.

![The Files view in the dark theme](images/sidebar-files-dark.png)

- Click a file to open it. If it is open in another window, that window comes to the front.
- Click a folder to open or close it.

### Use the tree with the keyboard

Press F6 until focus is in the sidebar, or choose **View > Files**. For the keys, see
[Files tree keys](Keyboard-Shortcuts#files-tree).

## Make a new file or folder

1. In the Files header, click **New File** or **New Folder**.
2. Type a name. Lintel adds `.md` to a file name with no extension.
3. Press Enter, or Escape to cancel. If you click somewhere else, Lintel makes the item only
   if the name can be used.

A new file opens in a tab.

The header buttons make the item at the top of the folder. A row's right-click menu makes it
inside that folder, or next to that file.

![New File's name field in the Files tree](images/files-new-file.png)

### Names Lintel refuses

Lintel says why under the field. A name cannot:

- be empty, `.` or `..`;
- contain `/`, `\`, `<`, `>`, `:`, `"`, `|`, `?`, `*` or control characters;
- end in a space or a dot;
- be a name Windows keeps for itself, such as `CON`;
- start with a dot, or be `node_modules`, because Files hides those;
- be taken by an item already there;
- be longer than 255 bytes (255 plain English letters, fewer in some other scripts).

A new file's name must end in `.md` or `.markdown`.

## Rename a file or folder

1. Select the row and press F2, or choose **Rename…** from its right-click menu.
2. Type the new name and press Enter, or Escape to cancel.

The [name rules](#names-lintel-refuses) apply. A change of case alone, such as `todo.md`
to `Todo.md`, is allowed. Open tabs follow the new name in every window, with their unsaved
changes. To use the name of a file open in a tab, close that tab first.

![The rename field, with the name before .md selected](images/files-rename.png)

## Move a file or folder to the Trash

1. Select the row and press Delete (or Cmd+Backspace on macOS), or choose **Move to Trash**
   from its right-click menu. On Windows it is **Move to Recycle Bin**.
2. Lintel asks first, and warns if a file has unsaved changes.
3. Choose **Move to Trash**, or **Cancel**. Enter and Escape both cancel.

Lintel cannot undo this. To get an item back, restore it from the Trash or Recycle Bin.
Lintel never deletes anything for good.

The item's tabs close in this window. In other windows they stay open, marked
**Deleted on disk**.

![The prompt to move a folder to the Trash, with the number of Markdown files it holds](images/trash-prompt.png)

## Right-click menus

Right-click a file or folder for:

- **Open** (files only);
- **Open to the Side** (files only), which opens the file in a new group to the right;
- **New File**, **New Folder**, **Rename…** and **Move to Trash**;
- **Reveal in Finder** (macOS), **Show in Explorer** (Windows) or **Show in Folder** (Linux);
- **Copy Path**.

![A file's right-click menu, from Open to Copy Path](images/files-row-menu.png)

Right-click the header, or below the list, for **New File**, **New Folder** and
**Collapse All**, which closes every folder.

![The right-click menu below the Files list](images/files-header-menu.png)

From the keyboard, press Shift+F10, or the Menu key on Windows and Linux. The menu opens at
the mouse pointer.

## When files change outside Lintel

Files updates by itself, except in these folders:

- **A network path**, such as `\\server\share`, updates when you come back to its window.
- **A folder too large to watch** updates when you come back to its window. On Linux, many
  sub-folders can cause this, even hidden ones such as `.git`.
- **Other network folders**, such as NFS, or SMB under `/Volumes` on macOS, may not update.
  Close and open a folder in the tree to refresh it. For the top level, close the folder
  and open it again.

See [network folders in the known issues](https://github.com/robgaskell/lintel/blob/main/docs/known-issues.md#network-folders-that-are-not-unc-paths-may-not-update).

## What Lintel keeps when you restart

Each window keeps its folder, and its sidebar view, width and state: shown, folded or
hidden. If the folder has gone, the status bar says so.
