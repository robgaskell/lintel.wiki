# Features

What Lintel does, one area at a time. For keys, see [Keyboard shortcuts](Keyboard-Shortcuts). For problems we know about, see the [known issues](https://github.com/robgaskell/lintel/blob/main/docs/known-issues.md).

On this page: [Edit, Read and Split](#edit-read-and-split) · [Two views of one document](#two-views-of-one-document) · [Tabs, groups and windows](#tabs-groups-and-windows) · [Sidebar](#sidebar) · [Toolbar](#toolbar) · [Lint](#lint) · [Spelling](#spelling) · [Rendering](#rendering) · [Find](#find) · [Images](#images) · [Live reload](#live-reload) · [Themes and colours](#themes-and-colours) · [Interface language](#interface-language) · [The lintel command](#the-lintel-command) · [Settings](#settings) · [Print and export](#print-and-export)

## Edit, Read and Split

![A document in Split: Markdown on the left, the rendered page with a pie chart on the right, and the sidebar in Outline](images/split-light.png)

Each tab has three modes:

- **Edit** shows the Markdown source.
- **Read** shows the rendered page.
- **Split** shows both side by side, scrolling together.

Switch with the buttons at the top of the pane or the **View** menu. New tabs open in Split; to change this, go to **Settings > Editor > Default mode for new tabs**.

The status bar shows the line, column, word count and save state. In Read it shows the word count and reading time.

## Two views of one document

![One document in two groups in Read, each at a different section](images/split-two-views-read.png)

To read one part of a document while you edit another, choose **Split Right** or **Split Down** in the **View** menu, the tab's right-click menu or the toolbar.

Both views edit the same text, with one undo history and one save. Each keeps its own cursor and scroll position. Only closing the last view asks about unsaved changes.

![One document in two groups in Edit, each at a different section](images/split-two-views-edit.png)

## Tabs, groups and windows

Each file opens in a tab. Tabs sit in groups, and a window can hold several groups. Drag a tab:

- **Along its strip** to reorder it.
- **To the edge of the document** to open a new group on that side.
- **Onto another group's tabs** to move it there.
- **Out of the window** to open it in a new window.
- **Onto another Lintel window** to move it with its unsaved edits, but not its undo history.

Right-click a tab to close tabs, copy its contents or path, split it, open it in a new window, show it in your file manager, or pin it. A pinned tab stays at the left, and **Close Others** and **Close All** leave it open. The **Window** menu has some of these items too.

### Session restore

When you reopen Lintel, it brings back your windows, groups, tabs and views, each with its scroll position, mode and pin. The sidebar comes back too; see [Sidebar and folders](Sidebar-and-Folders#what-lintel-keeps-when-you-restart). Untitled documents are not reopened.

### Opening files

- **File > Open…** or **File > Open Recent**.
- **Drop files** onto a window.
- **In an empty window**, click **Open a file**, **create one**, or a recent file.
- **In the sidebar's Files view**, click a file.
- **From a terminal**, use [the `lintel` command](#the-lintel-command).

Lintel opens UTF-8 text files only.

## Sidebar

![The sidebar in Outline view, with the document's headings and the current one marked](images/sidebar-outline.png)

The sidebar has two views:

- **Files** shows a folder you open with **File > Open Folder…**. You can open, make, rename and trash files there.
- **Outline** lists the active tab's headings. Click one to go to it.

Choose **View > Files** or **View > Outline** to show it. Click **«** to fold it, or untick **View > Show Sidebar** to hide it. See [Sidebar and folders](Sidebar-and-Folders).

## Toolbar

The toolbar has **New**, **Open**, **Save**, **Undo**, **Redo**, **Split Right**, **Split Down** and **Sidebar**. In Edit and Split, each pane adds **Bold**, **Italic**, **Heading**, **Link**, **Bulleted list**, **Task list**, **Insert table** and **Code block**. **Heading** steps through `#`, `##`, `###` and plain text.

Hover over a button to see its shortcut. To hide the toolbar, untick **View > Show Toolbar**.

Right-click in the editor for editing and formatting commands.

## Lint

Lintel checks your Markdown with markdownlint as you type. It underlines each issue and counts them in the status bar. Click the count to see and fix them. See [Lint rules](Lint-Rules).

## Spelling

![The spelling card for a misspelt word, with suggestions, Add to Dictionary and Ignore](images/spelling-card.png)

Lintel checks spelling in English (UK) or English (US) as you type, in Edit and Split. It skips code, maths, web addresses, link targets, HTML and front matter. Your text never leaves your computer.

To fix a misspelt word, do one of these:

- **Right-click it** for up to five suggestions.
- **Press Option+Enter** (Alt+Enter on Windows and Linux) with the cursor in it.
- **Choose Edit > Spelling > Next Misspelling** to go to the next one.

**Add to Dictionary** saves the word for every document. **Ignore** skips it in this document until you close it.

### The document's language

![The language list in the status bar, with English (UK), English (US) and Use the app default](images/spelling-language.png)

To check one document in another language, click the language in the status bar. Lintel writes your choice into the front matter, such as `lang: en-US`. **Use the app default** removes it. If Lintel does not know a `lang:` value, such as `lang: fr`, it uses your default.

### Spelling settings

![Settings, Spelling section](images/settings-spelling.png)

In **Settings > Spelling** you can turn **Check spelling** off, remove words from **Your words**, and set the **Language** for documents without a `lang:` line. **Automatic**, the default, follows your system language.

## Rendering

Read and Split show:

- **Mermaid diagrams** from a code block marked `mermaid`. To name one for screen readers, add an `accTitle:` line; see [Accessibility](Accessibility#diagrams-formulas-and-images).
- **Maths** between dollar signs, such as `$E = mc^2$`. For a formula on its own line, use `$$` on lines of their own or a code block marked `math`. `costs $5 and $10` stays text, and `\$` is a dollar sign.
- **Code highlighting** for Bash, CSS, diff, Go, INI and TOML, JavaScript, JSON, Markdown, Python, Rust, shell, SQL, TypeScript, HTML and XML, and YAML.
- **Front matter**, a YAML block between `---` lines at the top, as a card above the page.
- **Tables, strikethrough and task lists.** A bare web address becomes a link.
- **Collapsible sections** from HTML `<details>` and `<summary>`.
- **HTML**, without scripts, styles, forms, frames or anything else that could change the app or run code.

A diagram, formula or YAML block with an error shows the error. Wide tables and diagrams scroll sideways.

Web links open in your browser, and email links in your email app. A link to a heading scrolls to it. A link to a `.md` or `.markdown` file opens it in a Lintel tab.

### Ticking tasks in Read view

![Read view with ticked tasks, and the find bar showing the current match and the match count](images/read-find-tasks.png)

In Read, or Split's page, click a task box or press Space on it. The source changes to `- [x]` or `- [ ]`. Lintel does not save it, and one Undo puts it back.

## Find

Choose **Edit > Find…**. In Edit and Split, this opens the editor's find panel; to replace text, choose **Edit > Find and Replace…**. In Read, it opens a find bar.

Find in Read ignores case and matches across bold and italic. It searches only the summary of a closed `<details>` section, and never inside a formula.

## Images

To add an image, drop the file onto the editor. Lintel inserts a link with a path relative to the document, such as `images/photo.png`. Save a new document first, or the path is the full path.

If an image cannot show, Lintel shows its alt text and the reason.

### Web images

![The bar that says web images were blocked, with Load images and Always load, and the blocked image shown as its alt text](images/remote-images.png)

Lintel blocks web images at first, to protect your privacy. Click **Load images** for this document, or **Always load** for every document. To change this later, go to **Settings > Appearance > Remote images**.

## Live reload

![The bar shown when a file changes on disk while you have unsaved edits](images/conflict-bar.png)

If another app changes an open file:

- **With no unsaved edits**, Lintel shows the new version. A tab you cannot see shows **Updated**.
- **With unsaved edits**, the tab shows **Changed on disk**. Choose **Keep my edits** or **Load disk version**. One Undo brings your text back.
- **If the file is deleted**, the tab keeps its text and shows **Deleted on disk**. Save to write it again.

## Themes and colours

![A document in Split in the dark theme, with a pie chart on the rendered page](images/split-dark.png)

In **Settings > Appearance**:

- **Theme**: **Light**, **Dark** or **Match system** (the default).
- **Accent colour**: **Blue**, **Teal**, **Violet**, **Orange** or **Pink**.
- **Custom…**: set **Background**, **Text**, **Accent**, **Link** and **Code background** for light and dark. Lintel warns if colours are hard to tell apart.
- **Reading font**: **System**, **Georgia**, **Charter** or **Iowan Old Style**.
- **Editor font**: **System mono**, **Menlo**, **JetBrains Mono** or **Cascadia Code**.
- **Text size**: 12 to 24 px. The default is 16 px.

![Settings, Appearance section, in the dark theme](images/settings-appearance.png)

## Interface language

![Lintel with its menus and labels in German, and the Files view open](images/interface-de.png)

Lintel comes in English and German. Choose in **Settings > Appearance > Language**. The change is instant. **Match system** uses English if Lintel lacks your computer's language.

![Settings, Appearance section, with the Language list open: Match system, English and Deutsch](images/settings-language.png)

Some text stays in English, such as error messages from the maths and diagram libraries. Spelling is checked in English only. See [What stays in English](https://github.com/robgaskell/lintel/blob/main/docs/known-issues.md#what-stays-in-english).

## The `lintel` command

- `lintel notes.md` opens a file from a terminal, in a new tab if Lintel is running.
- `lintel ~/notes` opens a folder in the sidebar. See [Sidebar and folders](Sidebar-and-Folders#open-a-folder).

To install it, go to **Settings > Files > Install command-line tool**. If its folder is not on your PATH, Lintel tells you what to add.

## Settings

![Settings, Appearance section, in the light theme](images/settings-appearance-light.png)

Open Settings with Cmd+, or **Lintel > Settings…** on macOS, or Ctrl+, or **File > Settings…** on Windows and Linux. Most settings are described above. Under **Files**:

- **Recent files to show** sets 0 to 20 recent files, and up to 5 recent folders. 0 hides **File > Open Recent**.
- **Make Lintel the default** opens `.md` and `.markdown` files in Lintel. On Windows, it opens Windows Settings, where you choose Lintel.

For **Lint**, see [Lint rules](Lint-Rules). For **Updates**, see [Updating](Updating).

## Print and export

The **File** menu has **Print…**, **Export as PDF…**, **Export as HTML…** and **Export as Word…**. See [Export and print](Export-and-Print).
