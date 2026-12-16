# FAQ

For what each feature does, see [Features](Features).

## Why does my computer warn me the first time I open Lintel?

Lintel's installers are not signed by Apple or Microsoft. Get past the warning once:

- **macOS:** open Lintel and close the message. In **System Settings > Privacy & Security**,
  click **Open Anyway** next to the message about Lintel, then confirm.
- **Windows:** at "Windows protected your PC", click **More info**, then **Run anyway**.

See the [install steps in the README](https://github.com/robgaskell/lintel#install).

## Does Lintel send any data?

No telemetry. Lintel uses the network only for:

- **Update checks,** which send nothing about you or your files. Turn them off in
  [Settings > Updates](Updating#settings--updates).
- **Web images,** once you allow them. To block them for good, set **Settings > Appearance >
  Remote images** to **Always block**.

Spelling is checked on your computer.

## Where are my settings and my dictionary?

In this folder:

- **macOS:** `~/Library/Application Support/com.robgaskell.lintel`
- **Windows:** `%APPDATA%\com.robgaskell.lintel`
- **Linux:** `~/.local/share/com.robgaskell.lintel`, but `dictionary.txt` is in
  `~/.config/com.robgaskell.lintel`

It holds:

- **`settings.json`:** change it in the Settings window, not by hand. One wrong value resets its
  whole group: see the
  [known issue on damaged settings files](https://github.com/robgaskell/lintel/blob/main/docs/known-issues.md#a-damaged-settings-file-is-replaced-with-defaults).
- **`session.json`:** the windows, tabs and folders to reopen.
- **`recent.json`:** recent files and folders.
- **`dictionary.txt`:** words you added, one per line. To remove one, click **Remove** next to
  it in **Settings > Spelling**.

## Can Lintel be my default app for Markdown files?

Yes: choose **Settings > Files > Make Lintel the default**. On Windows, this opens the Default
apps page: choose Lintel there for `.md` and `.markdown`. The Windows installer only adds Lintel
to **Open with** for these files.

## How do I turn off a lint rule, or all lint?

In **Settings > Lint**, untick one rule, or **Lint documents with markdownlint** for all. A
`.markdownlint` file in the document's folder overrides Settings. See [Lint rules](Lint-Rules).

## Which languages can Lintel check spelling in?

English (UK) and English (US), not German yet. **Automatic**, the default in **Settings >
Spelling**, follows your system language. See [Spelling](Features#spelling).

## Which languages is Lintel in?

English and German. Choose in **Settings > Appearance > Language**. Some text stays in English:
see [Interface language](Features#interface-language).

## Can Lintel open a folder?

Yes, one per window: choose **File > Open Folder…**, or drop a folder on a window. Its Markdown
files show in the sidebar's **Files** view. See [Sidebar and folders](Sidebar-and-Folders).

## Can Lintel delete files?

No. **Move to Trash** in **Files** moves an item to the Trash (Recycle Bin on Windows), and
leaves it in place if that fails. See
[Move a file or folder to the Trash](Sidebar-and-Folders#move-a-file-or-folder-to-the-trash).

## Can I use Lintel with the keyboard or a screen reader?

Yes. F6 moves focus between the areas of a window, and screen readers read the names of its
parts. See [Accessibility](Accessibility), including what is not done yet.

## Which Markdown flavour does Lintel use?

CommonMark, through markdown-it, plus tables, task lists, front matter, diagrams, maths and
more. See [Rendering](Features#rendering).

## Does Lintel save automatically?

No. Choose **File > Save** or press Cmd+S (Ctrl+S on Windows and Linux). A dot on the tab shows
unsaved changes. Lintel asks about them when you close a tab or quit. Some ways of quitting skip
the question, such as from the Dock on macOS or a Windows shutdown: see the
[known issues](https://github.com/robgaskell/lintel/blob/main/docs/known-issues.md). On
restart, Lintel reopens your saved files, but not untitled documents.

## What if another app changes a file I have open?

Lintel shows the new version. If you have unsaved edits, it asks which to keep. See
[Live reload](Features#live-reload).

## Can I open files that are not Markdown?

Yes, if they are UTF-8 text: drop the file on a Lintel window. **File > Open…** lists only `.md`
and `.markdown` on macOS, and only names with a dot on Linux. **Files** lists only `.md` and
`.markdown`.

## Why do my images not show?

- **Web images** are blocked until you click **Load images**.
- **On Windows,** images on network drives, or with a drive-letter path such as
  `C:\pictures\chart.png`, do not show. Use a path relative to the document, such as
  `pictures/chart.png`.

For the rest, see the [known issues](https://github.com/robgaskell/lintel/blob/main/docs/known-issues.md).

## How do I uninstall Lintel?

See [Uninstall in the README](https://github.com/robgaskell/lintel#uninstall), which also says
how to remove your settings and the `lintel` command.
