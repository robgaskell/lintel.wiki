Print a document, or save it as PDF, HTML or Word, from the **File** menu. Each command works on
the active tab.

## Print

Choose **File > Print…**, or press Cmd+P (Ctrl+P on Windows and Linux).

On Windows, the print dialog may add `tauri.localhost` to each page: turn off its headers and
footers. See [Printing in the known issues](https://github.com/robgaskell/lintel/blob/main/docs/known-issues.md#printing).

### What prints

The document prints as Read view shows it, from any view, without the toolbar, sidebar, tabs
or status bar.

- **Colours:** always light, with your reading font and text size.
- **Diagrams:** drawn in the light theme, and shrunk to fit if wide. The print dialog opens
  once they are drawn.
- **Maths:** drawn. A formula on its own line is not split across pages.
- **Images:** yours print once loaded. Web images print if **Settings > Appearance > Remote
  images** lets them load; if not, a box with the alt text and "Image not available" prints.
- **Front matter:** the card Read view shows.
- **Wide tables:** print in full.
- **Links:** underlined.
- **Task boxes:** ticked or not, as in the document.
- **Find highlights:** do not print.

### Page layout

Margins are 18 mm at the top and bottom, and 16 mm at the sides. Code blocks, tables, quotes,
images, diagrams and front matter stay on one page where they fit. Headings stay with the text
after them.

## Export as PDF

1. Choose **File > Export as PDF…**. Close the message, which names the PDF option for your
   system.
2. In the print dialog, choose **PDF > Save as PDF** on macOS, **Microsoft Print to PDF** on
   Windows, or **Print to File**, then PDF, on Linux.
3. Choose where to save it.

The PDF matches a printed copy: see [What prints](#what-prints).

## Export as HTML or Word

Choose **File > Export as HTML…** or **File > Export as Word…**, then **Save**. Lintel suggests
the document's name and folder, ending in `.html` or `.docx`.

In both formats:

- **Diagrams** use the light theme, and shrink to fit if wide.
- **Images from your computer** are copied in. **Web images** are not downloaded.
- **Links to headings** in the document work.
- **The title** is the document's name without `.md`.

### HTML

You get one page that looks like Read view. It needs no other files, loads nothing from the
internet and has no scripts.

- **Colours:** always light, in your reading font if the reader's computer has it.
- **Code blocks:** keep their syntax colours.
- **Diagrams:** SVG. Screen readers read each one's
  [`accTitle:` name](Accessibility#diagrams-formulas-and-images).
- **Maths:** drawn, with its fonts inside, which adds about 370 KB.
- **Missing images:** a box with the alt text and "Image not available".
- **Web images:** links showing their alt text or address.
- **Front matter:** the card Read view shows.
- **Links:** underlined.
- **Task boxes:** cannot be ticked.
- **Wide tables:** scroll sideways in their own box.

### Word

- **Text:** keeps headings, lists, tables, quotes, bold, italic, strikethrough and footnotes.
- **Code:** Consolas on a shaded background, without syntax colours.
- **Task boxes:** ☐ for open, ☑ for done.
- **Diagrams:** PNG, drawn at twice their size to stay sharp. One that cannot be drawn shows its
  Mermaid code.
- **Maths:** Word equations you can edit. One Word cannot read shows as source text.
- **Images:** SVG and WebP become PNG. A missing image or a web image shows as its alt text.
- **Front matter:** left out.

Some diagrams look different in Word, and journey diagrams may lose their labels. Rarely, Word
reads a formula differently. See the
[Word export known issues](https://github.com/robgaskell/lintel/blob/main/docs/known-issues.md#word-export).

## If an export goes wrong

- **"Save the document first to embed its local images.":** an untitled document has no
  folder, so Lintel cannot find images with a relative path. Save it, then export again.
- **"That file is open in Lintel. Choose another name.":** choose another name, or close the
  tab that has the file open.

## What Lintel removes for safety

Lintel removes anything that could make the reader's computer contact another one without asking.

### Links

In HTML and Word, a link stays a link only if it is:

- **a web address** starting `http:` or `https:`;
- **an email address** starting `mailto:`;
- **a relative path**, such as `notes/plan.md`;
- **a link to a heading**, such as `#install`.

Other links become plain text. These include network paths such as `\\server\share`, `file:`
addresses, and addresses with an odd `%` or a quote mark. On Windows, opening a network path can
send your sign-in details. See
[links in exports](https://github.com/robgaskell/lintel/blob/main/docs/known-issues.md#exports-some-links-become-plain-text)
for the exact cases.

### Raw HTML in your Markdown

**HTML export** keeps raw HTML, but removes:

- `<style>` elements and `style` attributes;
- attributes that could load something from elsewhere, such as `srcset`;
- links that fail the rules above.

**Word export** turns unsafe links into plain text and SVG pictures into PNG. If HTML could be
read two ways, Lintel keeps only its visible text. A last check of the whole file removes
any unsafe link left. If Word would still load something from outside the file, Lintel
does not export it, and says why.
