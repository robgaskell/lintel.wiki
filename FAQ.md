# FAQ

Answers to questions new users often ask. For what each feature does, see
[Features](Features).

## Why does my computer warn me the first time I open Lintel?

Lintel's installers are not signed by Apple or Microsoft, so macOS and Windows cannot check
who made them. You need to get past the warning once:

- **macOS**: open Lintel and close the message. Open
  **System Settings > Privacy & Security**. Near the bottom, next to the message about
  Lintel, click **Open Anyway**, then confirm.
- **Windows**: when Windows shows "Windows protected your PC", click **More info**, then
  **Run anyway**.

The [README](https://github.com/robgaskell/lintel#install) has the full install steps.

## Does Lintel send any data?

No telemetry. Lintel reaches the network for two things only:

- the update check, which carries nothing about you or your files;
- web images, and only when you choose to load them.

To stop the update check, open Settings, go to **Updates**, and turn off
**Check for updates automatically**. See [Updating](Updating).

Web images are blocked until you click **Load images** or **Always load**. To block them for
good, open Settings, go to **Appearance**, and set **Remote images** to **Always block**.

Spelling is checked on your computer, with dictionaries built into Lintel. Your text is not
sent anywhere.

## Where are my settings stored?

In a file called `settings.json`, in this folder:

- **macOS**: `~/Library/Application Support/com.robgaskell.lintel`
- **Windows**: `%APPDATA%\com.robgaskell.lintel`
- **Linux**: `~/.local/share/com.robgaskell.lintel`

The same folder holds `session.json` (the windows, tabs and folders to reopen) and
`recent.json` (your recent files and folders).

Use the Settings window rather than editing `settings.json` by hand. If one value in the
file is wrong, Lintel resets the whole group that value belongs to. See the
[known issues](https://github.com/robgaskell/lintel/blob/main/docs/known-issues.md#a-damaged-settings-file-is-replaced-with-defaults).

## Can Lintel be my default app for Markdown files?

Yes. Open Settings, go to **Files**, and choose **Make Lintel the default**.

- On macOS and Linux, Lintel becomes the default for Markdown files at once.
- On Windows, Lintel opens the Default apps page of Windows Settings. Choose Lintel for
  `.md` and `.markdown` files there.

The Windows installer adds Lintel to **Open with** for `.md` and `.markdown` files, but it
does not change your default app.

## How do I turn off a lint rule, or all lint?

Open Settings and go to **Lint**.

- To turn off all lint, turn off **Lint documents with markdownlint**.
- To turn off one rule, turn off its switch in the list.

A document in a folder with a `.markdownlint` file uses that file's rules instead. See
[Lint rules](Lint-Rules).

## Which languages can Lintel check spelling in?

English (UK) and English (US). Choose the default in Settings > **Spelling**, or a
language for one document from the status bar. See [Spelling](Features#spelling).

To turn spelling off, open Settings, go to **Spelling**, and turn off **Check spelling**.

Lintel's menus and labels are in German too, but there is no German spelling dictionary
yet.

## Which languages is Lintel in?

English and German. Open Settings, go to **Appearance**, and choose a **Language**:
**Match system**, **English** or **Deutsch**. Lintel changes language at once, with no
restart. **Match system** follows your computer's language, and uses English if Lintel does
not have it. Some text stays in English; see
[Interface language](Features#interface-language).

## Can Lintel open a folder?

Yes. Choose **File > Open Folder…**, or run `lintel ~/notes` from a terminal, or drop a
folder on a Lintel window. The folder shows in the sidebar's **Files** view, as a tree of
its Markdown files. From there you can open files, make new files and folders, rename them
and move them to the Trash. See [Sidebar and folders](Sidebar-and-Folders).

Each window can have one folder open. Lintel reopens it when you restart.

## Can Lintel delete files?

No. **Move to Trash** in the sidebar's Files view moves a file or folder to the Trash, or
the Recycle Bin on Windows, after it asks you. If the move fails, the item stays where it
was. To get an item back, restore it from the Trash or Recycle Bin. See
[Sidebar and folders](Sidebar-and-Folders#move-a-file-or-folder-to-the-trash).

## Can I use Lintel with the keyboard or a screen reader?

Yes. F6 moves focus between the toolbar, the sidebar, the document and the status bar.
Editors, pages, tabs, the outline and the Files tree have names that screen readers read.
See [Accessibility](Accessibility) for what works and what is not done yet.

## Where are the words I added to the dictionary?

In a file called `dictionary.txt`, one word per line, in this folder:

- **macOS**: `~/Library/Application Support/com.robgaskell.lintel`
- **Windows**: `%APPDATA%\com.robgaskell.lintel`
- **Linux**: `~/.config/com.robgaskell.lintel`

To remove a word, open Settings, go to **Spelling**, and click **Remove** next to it.

## Which Markdown flavour does Lintel use?

Lintel renders Markdown with markdown-it, which follows CommonMark. On top of that it shows
tables, strikethrough, task lists, bare web addresses as links, YAML front matter, Mermaid
diagrams and code highlighting. It also shows HTML in your document, but removes scripts,
styles, forms and frames. See [Features](Features#rendering).

## Does Lintel save automatically?

No. Lintel saves a document only when you choose **File > Save** or press Cmd+S (Ctrl+S on
Windows and Linux). A dot on the tab shows unsaved changes.

When you close a tab or quit, Lintel asks about unsaved changes. Some ways of quitting skip
that question, such as quitting from the Dock on macOS, or shutting down on Windows. See the
[known issues](https://github.com/robgaskell/lintel/blob/main/docs/known-issues.md).

When you reopen Lintel, it reopens your saved files in the same windows and tabs. It does
not reopen untitled documents.

## What happens if another app changes a file I have open?

If you have no unsaved edits, Lintel shows the new version. If you do, Lintel keeps your
edits and lets you choose **Keep my edits** or **Load disk version**. See
[Features](Features#live-reload).

## Can I open files that are not Markdown?

Yes, if they are UTF-8 text files. Drop the file on a Lintel window.

On macOS, the **File > Open…** dialog lists only `.md` and `.markdown` files. On Linux, its
"All files" filter lists only names with a dot in them. In both cases, drop the file on the
window instead.

The sidebar's **Files** view lists only `.md` and `.markdown` files.

## Why do my images not show?

Check these first:

- **Web images** are blocked until you click **Load images**.
- **Paths with a drive letter**, such as `C:\pictures\chart.png`, do not work on Windows.
  Use a path relative to the document, such as `pictures/chart.png`.
- **Images on network drives** do not show on Windows.

The [known issues](https://github.com/robgaskell/lintel/blob/main/docs/known-issues.md)
list the rest.

## How do I uninstall Lintel?

See [Uninstall in the README](https://github.com/robgaskell/lintel#uninstall). It also
lists the folders to delete if you want to remove your settings, and how to remove the
`lintel` command.
