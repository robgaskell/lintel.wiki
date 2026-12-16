You can print a document, save it as a PDF, or export it as an HTML file or a Word file.
All four commands are in the **File** menu and work on the document in the active tab.

## Print

1. Open the document you want to print.
2. Choose **File > Print…**, or press **Cmd+P** on macOS or **Ctrl+P** on Windows and Linux.
3. Choose your printer and options in the print dialog, then print.

### What prints

Lintel always prints the document as Read mode shows it, whatever mode the tab is in. In
Edit, Read or Split, you get the formatted document, not the Markdown source. The window's
toolbar, sidebar, tabs and status bar do not print.

- **Colours.** Lintel prints in its light colours, even when the app uses the dark theme.
  It uses your reading font, text size and light colours from **Settings > Appearance**.
- **Diagrams.** Mermaid diagrams print drawn, in the light theme. Lintel waits for them to
  finish drawing before the print dialog opens. A wide diagram is made smaller to fit the
  page.
- **Maths** prints as drawn in the page. A formula on its own line is not split across
  two pages.
- **Images.** Images from your computer print. Lintel waits for them to load first.
  Images from the web print only if Lintel may load them: see **Remote images** in
  **Settings > Appearance**. Otherwise a box with the image's alt text and
  "Image not available" prints in their place.
- **Front matter** prints as the card Read mode shows.
- **Tables** wider than the page print in full.
- **Links** print underlined.
- **Task lists** print with their boxes ticked or not, as in the document.
- **Find highlights** do not print.

### Page layout

- Pages have margins of 18 mm at the top and bottom and 16 mm at the sides.
- Code blocks, tables, quotes, images, diagrams and front matter are kept whole on one
  page where they fit.
- A heading stays on the same page as the text that follows it.

On Windows, the print dialog may add a header and footer that show `tauri.localhost`.
Turn off the headers and footers option in the dialog to remove them.

## Export as PDF

Lintel makes a PDF through your system's print dialog.

1. Choose **File > Export as PDF…**.
2. Lintel shows a message that names the PDF option for your system. Close the message.
3. In the print dialog:
   - on macOS, choose **PDF > Save as PDF**;
   - on Windows, choose **Microsoft Print to PDF**;
   - on Linux, choose **Print to File**, then PDF.
4. Choose where to save the file.

The PDF looks the same as a printed copy. Everything under [What prints](#what-prints)
applies.

## Export as HTML

1. Choose **File > Export as HTML…**.
2. Choose a name and folder. Lintel suggests the document's own name with `.html` in place
   of `.md`, in the same folder.
3. Choose **Save**.

### What the HTML file contains

The file is one page that looks like Read mode. You can open it in any web browser or send
it to someone.

- **Styles** are inside the file. It needs no other files.
- **Colours** are always the light ones. The file names your reading font; a computer
  without that font shows another one.
- **Code blocks** keep their syntax colours.
- **Diagrams** are drawn into the page as SVG, in the light theme. A wide diagram is made
  smaller to fit the page. Screen readers read each diagram as one image, named by its
  `accTitle:` line. See [Accessibility](Accessibility#diagrams-formulas-and-images).
- **Maths** is drawn, with its fonts inside the file. This makes a file with maths about
  370 KB larger.
- **Images from your computer** are copied into the file, so they still show when you move
  or send it. An image Lintel cannot find shows as a box with its alt text and
  "Image not available".
- **Images from the web** are not downloaded. Each becomes a link that shows the image's
  alt text, or its address if it has none.
- **Front matter** shows as the card Read mode shows.
- **Task lists** show their boxes, but you cannot tick them.
- **Links** are underlined. Links to headings in the same document work.
- **Tables** wider than the page scroll sideways in a box of their own.
- **The page title** is the document's name without `.md`.

The file loads nothing from the internet and has no scripts.

## Export as Word

1. Choose **File > Export as Word…**.
2. Choose a name and folder. Lintel suggests the document's own name with `.docx` in place
   of `.md`, in the same folder.
3. Choose **Save**.

### What the Word file contains

- **Text** keeps its headings, lists, tables, quotes, bold, italic, strikethrough and
  footnotes.
- **Code** is set in Consolas on a shaded background, without syntax colours.
- **Task lists** show ☐ for an open task and ☑ for a done one.
- **Diagrams** become PNG pictures, drawn in the light theme at twice their size so they
  stay sharp. A wide diagram is shrunk to fit the page. If a diagram cannot be drawn, its
  Mermaid code appears instead.
- **Maths** becomes Word equations you can edit. A formula Word cannot read appears as
  its source text.
- **Images from your computer** are copied into the file. SVG and WebP images become PNG.
- **Images from the web** are not downloaded. Each shows as its alt text.
- **Front matter** is left out.
- **Links to headings** in the same document become links to those headings in Word.
- **The document title** is the document's name without `.md`.

Some diagrams look different in Word from the preview. For example, journey diagrams may
lose their labels. See the
[known issues](https://github.com/robgaskell/lintel/blob/main/docs/known-issues.md#word-export).

## In all exports

### Maths

Print, PDF, HTML and Word all show maths. In a few rare layouts Word reads a formula
differently from the page; see the
[known issues](https://github.com/robgaskell/lintel/blob/main/docs/known-issues.md#word-export).

### Untitled documents

An untitled document has no folder, so Lintel cannot find images given by a relative path,
such as `images/chart.png`. After the export, Lintel says: "Save the document first to
embed its local images." In HTML, each such image shows as a box with its alt text and
"Image not available". In Word, it shows as its alt text. Save the document, then export again.

### A file that is open in Lintel

You cannot export over a file that is open in a Lintel tab. Lintel says: "That file is open
in Lintel. Choose another name." Choose a different name, or close that tab first.

## What Lintel removes for safety

Exported files are often sent to other people. Lintel removes anything that could make a
reader's computer reach out to another computer without asking.

### Links

In HTML and Word, a link stays a link only if it is:

- a web address starting `http:` or `https:`;
- an email address starting `mailto:`;
- a relative path to another file, such as `notes/plan.md`;
- a link to a heading, such as `#install`.

Any other link keeps its text but is no longer a link. This includes network paths such as
`\\server\share`, `file:` addresses, and addresses with an odd `%` or a quote mark in them.
On Windows, opening a network path can send your sign-in details to another computer. The
[known issues](https://github.com/robgaskell/lintel/blob/main/docs/known-issues.md#exports-some-links-become-plain-text)
list the exact cases.

### Raw HTML in your Markdown

In **HTML export**, Lintel keeps raw HTML but removes:

- `<style>` elements and `style` attributes;
- any attribute that could load something from elsewhere, such as `srcset`;
- links that fail the rules above.

In **Word export**, Lintel checks raw HTML as Word will read it:

- unsafe links become plain text;
- if the HTML could be read in two different ways, Lintel keeps only its visible text;
- SVG pictures in raw HTML become PNG pictures.

### The final check on Word files

Before it saves a Word file, Lintel checks the whole file once more. It removes any unsafe
link that is left. If the file would still make Word load something from outside it, Lintel
does not save it and says: "This document would make Word load something from outside the
file, so Lintel did not export it."

## Printing problems

Printing on Linux and some Windows keyboard cases are still being checked. See
[Printing in the known issues](https://github.com/robgaskell/lintel/blob/main/docs/known-issues.md#printing).

For all shortcuts, see [Keyboard shortcuts](Keyboard-Shortcuts).
