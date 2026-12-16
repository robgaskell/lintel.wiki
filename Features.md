# Features

This page explains what Lintel does, one area at a time. For key combinations, see
[Keyboard shortcuts](Keyboard-Shortcuts). For problems we know about, see the
[known issues](https://github.com/robgaskell/lintel/blob/main/docs/known-issues.md).

Where this page says Cmd, use Ctrl on Windows and Linux.

## Edit, Read and Split

![A document in Split: Markdown on the left, the rendered page with a pie chart on the right, and the sidebar in Outline](images/split-light.png)

Each tab shows its document in one of three modes:

- **Edit** shows the Markdown source.
- **Read** shows the rendered page.
- **Split** shows the source and the rendered page side by side.

To change mode, click **Edit**, **Split** or **Read** at the top of the pane, or choose
them from the **View** menu. New tabs open in Split. To change that, open Settings, go to
**Editor**, and choose a **Default mode for new tabs**.

In Split, the source and the page scroll together.

The status bar shows the line, column, word count and save state in Edit and Split. In
Read it shows the word count and the reading time, such as "4 min read".

## Two views of one document

![One document shown in two groups in Read, each scrolled to a different section](images/split-two-views-read.png)

**Split Right** and **Split Down** open a second view of the same document, even when only
one tab is open. You find them in the **View** menu, in the tab's right-click menu and on
the toolbar.

- Both views edit one document. Text you type in one shows at once in the other.
- The views share one undo history and one save.
- Each view keeps its own cursor and scroll position.
- Closing one view does not ask about unsaved changes. Closing the last view does.

This lets you read one part of a long document while you edit another.

![One document shown in two groups in Edit, each at a different section](images/split-two-views-edit.png)

## Tabs, groups and windows

Each file opens in its own tab. Tabs sit in groups, and a window can hold several groups.

To arrange tabs, drag them:

1. Drag a tab along its strip to change its place.
2. Drag a tab to the edge of the document. A shaded area shows where the new group will go.
   Release, and the tab opens in a new group on that side.
3. Drag a tab onto another group's tab strip to move it into that group.
4. Drag a tab out of the window to open it in a new window where you release it.
5. Drag a tab onto another Lintel window to move it there, with its unsaved edits.

A group never shows two views of the same document.

Right-click a tab for these items: **Close**, **Close Others**,
**Close Tabs to the Left**, **Close Tabs to the Right**, **Close All**, **Copy Contents**,
**Copy Path**, **Split Right**, **Split Down**, **Open in New Window**, **Pin Tab**, and an
item that shows the file in your file manager. That last item is **Reveal in Finder** on
macOS, **Show in Explorer** on Windows, and **Show in Folder** on Linux.

The **Window** menu has some of these items too, for the active tab, so you can reach them
from the keyboard. An item that does not apply is greyed out.

- **Copy Contents** copies the text as it is now, including unsaved edits.
- **Pin Tab** keeps a tab at the left of its group and hides its close mark.
  **Close Others** and **Close All** leave pinned tabs open. Choose **Unpin Tab** to undo it.
- When a tab moves to another window, its undo history and scroll position stay behind.

The window's title names the active tab, such as "notes.md — Lintel".

### Session restore

When you quit and reopen Lintel, it reopens your windows, groups, tabs and views as you
left them. Each view comes back at its own scroll position, with its mode and pin. Each
window's sidebar comes back with its open folder, its view (Files or Outline), its width,
and whether it was folded or hidden.

Lintel reopens files that are saved on disk. Untitled documents are not reopened. If a file has gone, the status bar says so, for
example "1 file from last session was not found".

### Opening files

- **File > Open…** and **File > Open Recent**.
- Drop files from Finder, Explorer or your file manager onto a window.
- In an empty window, click **Open a file**, **create one**, or a file in the **Recent** list.
- Click a file in the sidebar's **Files** view. See [Sidebar and folders](Sidebar-and-Folders).
- Use the `lintel` command (see below).

Lintel opens UTF-8 text files only. If you open another kind of file, Lintel says
"Lintel opens UTF-8 text files only."

## Sidebar

![The sidebar in Outline view, with the document's headings and the current one marked](images/sidebar-outline.png)

The sidebar runs down the left side of each window. It has two views:

- **Files** shows a folder you open, as a tree of its Markdown files. You can open, make,
  rename and move files and folders to the Trash from there.
- **Outline** lists the headings of the active tab. Click a heading to go to it. The
  heading you are reading is marked as you scroll.

To open a folder, choose **File > Open Folder…**. **View > Files** (Shift+Cmd+E) and
**View > Outline** (Shift+Cmd+O) show the sidebar in that view. To fold the sidebar to a
narrow strip, click **«** at its top. To hide it, untick **View > Show Sidebar**, or click
**Sidebar** on the toolbar.

For all of it, see [Sidebar and folders](Sidebar-and-Folders).

## Toolbar

A toolbar runs across the top of each document window. It has **New**, **Open**, **Save**,
**Undo**, **Redo**, **Split Right**, **Split Down** and **Sidebar**. Hover over a button to
see its name, and its shortcut if it has one.

In Edit and Split, each pane also has formatting buttons: **Bold**, **Italic**,
**Heading**, **Link**, **Bulleted list**, **Task list**, **Insert table** and
**Code block**. **Heading** steps the line through `#`, `##`, `###` and back to plain text.
These buttons show their shortcut when you hover over them too, such as "Bold (⌘B)".

To hide the toolbar and the formatting buttons in every window, untick
**View > Show Toolbar**. The **Edit**, **Split** and **Read** switch stays.

Right-click in the editor for **Undo**, **Redo**, **Cut**, **Copy**, **Paste**,
**Select All**, **Bold**, **Italic** and **Link**.

## Lint

Lintel checks your Markdown with markdownlint as you type. It underlines each issue and
shows a count, such as "3 lint warnings", in the status bar.

- Click the count to open the lint list. It shows every issue by line, with **Fix** and
  **Fix all**.
- Click **Fix all** in the status bar to fix every issue that has a fix.
- Put the cursor on an issue and press Option+Enter on macOS, or Alt+Enter on Windows and
  Linux, to see its fixes. This is **Edit > Lint > Show Fixes at Cursor**.
- Choose **Edit > Lint > Next Lint Problem** to go to the next issue and open its card.
  Press Cmd+' on macOS, or F8 on Windows and Linux.

You can turn rules on and off in Settings, or with a `.markdownlint` file. For the rules,
the settings and the config files Lintel reads, see [Lint rules](Lint-Rules).

## Spelling

![The spelling card for a misspelt word, with suggestions, Add to Dictionary and Ignore](images/spelling-card.png)

Lintel checks your spelling in English (UK) or English (US) as you type, in Edit and Split.
A misspelt word gets a wavy underline in its own colour, so you can tell it from a lint
underline.

To fix a word:

- **Right-click it.** The menu shows up to five suggestions, then **Add to Dictionary** and
  **Ignore**.
- **Or put the cursor in it and press Option+Enter** on macOS, or Alt+Enter on Windows and
  Linux. A card opens with the same choices. If the word also has a lint issue, the card
  shows both.
- **Edit > Spelling > Next Misspelling** goes to the next misspelt word and opens its card.
  Press Cmd+; on macOS, or F7 on Windows and Linux.

**Add to Dictionary** saves the word for good, in every document and every window.
**Ignore** stops marking the word in this document until you close it.

Lintel does not check code, maths, web addresses, link targets, HTML or front matter.

### The document's language

![The language list in the status bar, with English (UK), English (US) and Use the app default](images/spelling-language.png)

The status bar shows the language Lintel checks the document in, such as **English (UK)**.
Click it to choose another language for this document. Lintel writes your choice into the
document's front matter as `lang: en-US`, and adds a front matter block if the document has
none. One Undo takes the change back. **Use the app default** removes the `lang:` line.

If a document already has a `lang:` value Lintel does not know, such as `lang: fr`, the
status bar says so and Lintel checks the document in your default language. Your `lang:`
line is left as it is.

The front matter card in Read view, print and export leaves out `lang`.

### Spelling settings

![Settings, Spelling section](images/settings-spelling.png)

Open Settings and go to **Spelling** to:

- turn **Check spelling** off or on;
- choose the default **Language**: **Automatic** follows your system's language, or choose
  English (UK) or English (US);
- see **Your words**, the words you have added, and remove any of them.

Spelling is checked on your computer. Your text is not sent anywhere.

## Rendering

Read and Split show the rendered page.

- **Mermaid diagrams.** A fenced code block marked `mermaid` shows as a diagram. If the
  diagram has an error, Lintel shows the error instead. Diagrams follow the light or dark
  theme. A diagram wider than the page shows at full size, and you can scroll it sideways.
  To give a diagram a name for screen readers, add an `accTitle:` line. See
  [Accessibility](Accessibility#diagrams-formulas-and-images).
- **Maths.** Write a formula between dollar signs, such as `$E = mc^2$`. Two dollar signs
  on lines of their own, or a fenced code block marked `math`, make a formula on its own
  line. The rules follow GitHub's: `costs $5 and $10` stays text, and `\$` is a dollar
  sign. A formula with an error shows its source and the error instead. Some formulas are
  too long or too deep to draw safely; see the
  [known issues](https://github.com/robgaskell/lintel/blob/main/docs/known-issues.md).
- **Code highlighting.** Fenced code blocks are coloured for Bash, CSS, diff, Go, INI and
  TOML, JavaScript, JSON, Markdown, Python, Rust, shell, SQL, TypeScript, HTML and XML, and
  YAML. Other languages show as plain code.
- **Front matter.** A YAML block between `---` lines at the top of the file shows as a
  **Front matter** card above the page. A list of plain values shows as small labels. If
  the YAML has an error, the card shows the error and its line. The card leaves out `lang`,
  the document's spelling language.
- **Tables, strikethrough and web addresses.** A bare web address becomes a link. A table
  wider than the page scrolls sideways in a box of its own.
- **Task lists.** `- [ ]` and `- [x]` show as boxes.
- **Collapsible sections.** HTML `<details>` and `<summary>` show as a section you can open
  and close.
- **HTML.** Lintel shows HTML in your document, but removes anything that could change the
  app or run code, such as scripts, styles, forms and frames.

### Links in the page

Links are underlined.

- A web or email link opens in your browser or email app.
- A link to a heading, such as `[Setup](#setup)`, scrolls to that heading.
- A link to another `.md` or `.markdown` file opens that file in a Lintel tab.

### Ticking tasks in Read view

![Read view with ticked tasks, and the find bar showing the current match and how many matches there are](images/read-find-tasks.png)

In Read, or in Split's page, click a task box to tick or untick it. You can also focus the
box and press Space. The document changes to `- [x]` or `- [ ]`.

This marks the document as changed but does not save it. One Undo puts it back.

## Find

Choose **Edit > Find…**, or press Cmd+F.

- **In Edit and Split**, the editor's find panel opens. It has **match case**, **regexp**
  and **whole word** options. To replace text, choose **Edit > Find and Replace…**.
- **In Read**, a find bar opens over the page. It shows how many matches there are and
  highlights each one, with the current match stronger. Press Enter for the next match and
  Shift+Enter for the previous one. Press Escape to close it.

The current match has a brighter colour and a second sign: an outline in the editor, and an
outline or an underline in Read.

Find in Read ignores letter case. It matches across bold and italic text. It skips the
hidden part of a closed `<details>` section and searches only its summary. It does not
find text inside a formula, and a match never runs across one.

## Images

Lintel shows images that are stored next to your document, using paths such as
`images/photo.png`.

To add an image, drop the image file onto the editor. Lintel inserts a link to it on that
line, such as `![photo](images/photo.png)`. If you drop it on the rendered page instead, the
link goes at the editor's cursor. The path is relative to the document's folder. For an
untitled document, the path is the full path, so save the document first.

If Lintel cannot show an image, it shows the image's alt text with the reason under it,
such as "Save the document to show relative images."

### Web images

![The bar that says web images were blocked, with Load images and Always load, and the blocked image shown as its alt text](images/remote-images.png)

Images from the web are blocked at first, to protect your privacy. A bar says "This
document has remote images. They were blocked to protect your privacy." Then:

- Click **Load images** to load them for this document.
- Click **Always load** to load web images in every document from now on.
- Click **×** to keep them blocked.

To change this later, open Settings, go to **Appearance**, and choose **Remote images**:
**Ask**, **Always load** or **Always block**.

## Live reload

![The bar shown when a file changes on disk while you have unsaved edits](images/conflict-bar.png)

Lintel watches the files you have open. If another app changes one:

- **If you have no unsaved edits**, Lintel shows the new version. The status bar says, for
  example, "notes.md reloaded from disk". A tab you cannot see shows **Updated**.
- **If you have unsaved edits**, Lintel keeps them. The tab shows **Changed on disk**, and
  a bar says the file "changed on disk while you have unsaved edits". Choose
  **Keep my edits** or **Load disk version**. Loading the disk version is one edit, so one
  Undo brings your text back.
- **If the file is deleted**, the tab keeps its text and shows **Deleted on disk**. Save it
  to write the file again.

## Themes and colours

![A document in Split in the dark theme, with a pie chart on the rendered page](images/split-dark.png)

Open Settings and go to **Appearance**.

- **Theme**: **Light**, **Dark** or **Match system**. Lintel starts with Match system.
- **Accent colour**: **Blue**, **Teal**, **Violet**, **Orange** or **Pink**.
- **Custom…** opens a **Light palette** and a **Dark palette**. In each you can set
  **Background**, **Text**, **Accent**, **Link** and **Code background**. If some colours
  are hard to tell apart, Lintel says which in plain words, such as "The accent colour is
  too faint on the page." You can still save any colours. **Restore default colours** puts
  the palette back.
- **Reading font**: **System**, **Georgia**, **Charter** or **Iowan Old Style**.
- **Editor font**: **System mono**, **Menlo**, **JetBrains Mono** or **Cascadia Code**.
- **Text size**: 12 to 24 px. Lintel starts at 16 px.

A **Preview** shows the result as you choose.

![Settings, Appearance section, in the dark theme](images/settings-appearance.png)

## Interface language

![Lintel with its menus and labels in German, and the Files view open](images/interface-de.png)

Lintel's menus, labels, dialogs and messages are in English and German.

To choose the language:

1. Open Settings and go to **Appearance**.
2. Under **Language**, choose **Match system**, **English** or **Deutsch**.

Lintel changes language at once, in every window, with no restart. **Match system**
follows your computer's language. If Lintel does not have that language, it uses English.

![Settings, Appearance section, with the Language list open: Match system, English and Deutsch](images/settings-language.png)

Some text stays in English whichever language you choose. This includes markdownlint's
detail in square brackets on a lint warning, error messages from the maths and diagram
libraries, and some items macOS adds to the menus. Spelling is still checked in English
only. For the full list, see
[What stays in English](https://github.com/robgaskell/lintel/blob/main/docs/known-issues.md#what-stays-in-english).

## The `lintel` command

`lintel notes.md` opens `notes.md` from a terminal. If Lintel is already running, the file
opens in a new tab.

`lintel ~/notes` opens the folder `notes` in the sidebar's Files view. You can give a
folder and files together. See [Sidebar and folders](Sidebar-and-Folders#open-a-folder).

To add the command, open Settings, go to **Files**, and choose
**Install command-line tool**. If the folder it uses is not on your PATH, Lintel tells you
which folder to add. For more, see the
[README](https://github.com/robgaskell/lintel#the-lintel-command).

## Settings

![Settings, Appearance section, in the light theme](images/settings-appearance-light.png)

On macOS, choose **Lintel > Settings…**. On Windows and Linux, choose **File > Settings…**.
Or press Cmd+, on macOS and Ctrl+, on Windows and Linux.

Settings has six sections.

- **Appearance**: theme, accent colour, custom palettes, fonts, **Language**, text size
  and **Remote images**. See [Themes and colours](#themes-and-colours) and
  [Interface language](#interface-language).
- **Editor**: **Default mode for new tabs**, which is Edit, Split or Read.
- **Files**:
  - **Recent files to show**, from 0 to 20. It sets how many recent files Lintel lists,
    and how many recent folders, up to 5. 0 hides **File > Open Recent**.
  - **Install command-line tool** adds the `lintel` command.
  - **Make Lintel the default** opens `.md` and `.markdown` files in Lintel. On Windows
    this opens the Default apps page of Windows Settings, where you choose Lintel.
- **Lint**: **Lint documents with markdownlint** turns lint on and off. Below it, each
  rule has its own checkbox. See [Lint rules](Lint-Rules).
- **Spelling**: **Check spelling**, the default **Language**, and **Your words**. See
  [Spelling](#spelling-settings).
- **Updates**: the version, **Check for updates automatically**, **Check now**, and
  **Restart now** when an update is ready. See [Updating](Updating).

## Print and export

**File** has **Print…**, **Export as PDF…**, **Export as HTML…** and **Export as Word…**.
See [Export and print](Export-and-Print).
