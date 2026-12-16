Lintel checks your Markdown as you type and underlines what it finds. This page lists the
rules, shows how to turn them on or off, and explains **Fix** and **Fix all**.

## What does the checking

Lintel uses [markdownlint](https://github.com/DavidAnson/markdownlint) version 0.42.2. It
has 53 rules. Each rule has an ID,
such as `MD013`, and a name, such as `line-length`.

Lintel does not lint documents over 1,000,000 bytes (about 1 MB), so typing stays quick.

## The rules

Every rule is on by default. In the **Fix** column, "Yes" means Lintel can fix some issues
of that rule. A fix shows only on an issue markdownlint knows how to fix.

For a rule's options and examples, follow its ID to markdownlint's page:
`https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md013.md`, with the rule's
number in place of `013`.

| ID | Name | What it checks | On by default | Fix |
| --- | --- | --- | --- | --- |
| MD001 | heading-increment | Heading levels go up one at a time, so `##` is not followed by `####` | Yes | No |
| MD003 | heading-style | All headings use the same style, such as `#` or underlined | Yes | No |
| MD004 | ul-style | Bulleted lists use the same marker: `-`, `*` or `+` | Yes | Yes |
| MD005 | list-indent | List items at the same level have the same indent | Yes | Yes |
| MD007 | ul-indent | Nested bulleted lists are indented by the same amount (2 spaces unless you set it) | Yes | Yes |
| MD009 | no-trailing-spaces | No spaces at the end of a line | Yes | Yes |
| MD010 | no-hard-tabs | No tab characters; use spaces | Yes | Yes |
| MD011 | no-reversed-links | No links written the wrong way round, as `(text)[url]` | Yes | Yes |
| MD012 | no-multiple-blanks | No more than one blank line in a row | Yes | Yes |
| MD013 | line-length | Lines are no longer than 80 characters unless you set another length | Yes | No |
| MD014 | commands-show-output | Shell commands start with `$` only when the output is shown too | Yes | Yes |
| MD018 | no-missing-space-atx | A space after the `#` of a heading | Yes | Yes |
| MD019 | no-multiple-space-atx | Only one space after the `#` of a heading | Yes | Yes |
| MD020 | no-missing-space-closed-atx | A space inside the `#` marks of a closed heading, such as `# Title #` | Yes | Yes |
| MD021 | no-multiple-space-closed-atx | Only one space inside the `#` marks of a closed heading | Yes | Yes |
| MD022 | blanks-around-headings | A blank line above and below each heading | Yes | Yes |
| MD023 | heading-start-left | Headings start at the beginning of the line | Yes | Yes |
| MD024 | no-duplicate-heading | No two headings with the same text | Yes | No |
| MD025 | single-title (also single-h1) | Only one top-level heading | Yes | No |
| MD026 | no-trailing-punctuation | Headings do not end with punctuation such as `.` or `:` | Yes | Yes |
| MD027 | no-multiple-space-blockquote | Only one space after the `>` of a block quote | Yes | Yes |
| MD028 | no-blanks-blockquote | No blank line inside a block quote | Yes | No |
| MD029 | ol-prefix | Numbered lists follow one numbering style, such as `1. 2. 3.` | Yes | Yes |
| MD030 | list-marker-space | One space after a list marker | Yes | Yes |
| MD031 | blanks-around-fences | A blank line above and below each fenced code block | Yes | Yes |
| MD032 | blanks-around-lists | A blank line above and below each list | Yes | Yes |
| MD033 | no-inline-html | No HTML in the Markdown | Yes | No |
| MD034 | no-bare-urls | Web addresses are inside `<` and `>` or a link, not bare | Yes | Yes |
| MD035 | hr-style | Horizontal rules all use the same style, such as `---` | Yes | No |
| MD036 | no-emphasis-as-heading | No line of bold or italic text used as a heading | Yes | No |
| MD037 | no-space-in-emphasis | No spaces just inside `*` or `_` markers | Yes | Yes |
| MD038 | no-space-in-code | No extra spaces just inside backticks | Yes | Yes |
| MD039 | no-space-in-links | No spaces just inside the brackets of link text | Yes | Yes |
| MD040 | fenced-code-language | Fenced code blocks name their language, such as ` ```js ` | Yes | No |
| MD041 | first-line-heading (also first-line-h1) | The file starts with a top-level heading | Yes | No |
| MD042 | no-empty-links | Links go somewhere, not to `()` or `(#)` | Yes | No |
| MD043 | required-headings | Headings follow a structure you set. Checks nothing until you set `headings` | Yes | No |
| MD044 | proper-names | Names you list have the right capital letters. Checks nothing until you set `names` | Yes | Yes |
| MD045 | no-alt-text | Images have alternative text | Yes | No |
| MD046 | code-block-style | Code blocks all use the same style: fenced or indented | Yes | No |
| MD047 | single-trailing-newline | The file ends with one line break | Yes | Yes |
| MD048 | code-fence-style | Code fences all use the same marks: ` ``` ` or `~~~` | Yes | No |
| MD049 | emphasis-style | Italic text always uses the same marker: `*` or `_` | Yes | Yes |
| MD050 | strong-style | Bold text always uses the same marker: `**` or `__` | Yes | Yes |
| MD051 | link-fragments | Links to `#a-heading` point to a heading that exists | Yes | Yes |
| MD052 | reference-links-images | Reference links and images use a label that is defined | Yes | No |
| MD053 | link-image-reference-definitions | Every reference definition is used | Yes | Yes |
| MD054 | link-image-style | Links and images use only the styles you allow. All are allowed unless you set it | Yes | Yes |
| MD055 | table-pipe-style | Table rows all start and end with `\|` in the same way | Yes | No |
| MD056 | table-column-count | Each table row has as many cells as the header row | Yes | No |
| MD058 | blanks-around-tables | A blank line above and below each table | Yes | Yes |
| MD059 | descriptive-link-text | Link text says where the link goes, not "click here" or "link" | Yes | No |
| MD060 | table-column-style | The `\|` marks of a table are spaced in one consistent style | Yes | Yes |

## Turn rules on or off in Settings

![Settings, Lint section, with a checkbox for each rule](images/settings-lint.png)

1. Open Settings: choose **Lintel > Settings…** on macOS, or **File > Settings…** on
   Windows and Linux. Or press Cmd+, (Ctrl+, on Windows and Linux).
2. Choose **Lint**.
3. To stop all linting, untick **Lint documents with markdownlint**.
4. To turn one rule on or off, tick or untick its checkbox under **Rules**. Each checkbox
   shows the rule's ID and name, such as **MD013 line-length**, with its description below.

You can also turn a rule off from the lint card: choose **Turn off this rule**. This
changes the same checkbox in Settings.

Settings can only turn rules on or off. To set a rule's options, such as the line length
for MD013, use a `.markdownlint` file.

## Use a .markdownlint file

A `.markdownlint` file sets the rules for every document in its folder and the folders
below it. You can keep one in a project, so everyone who edits it uses the same rules.

### File names and formats

Lintel reads these files, and checks for them in this order in each folder:

1. `.markdownlint.json`
2. `.markdownlint.jsonc`
3. `.markdownlint.yaml`
4. `.markdownlint.yml`

If a folder has more than one, Lintel uses the first in that list. JSON files may contain
comments and trailing commas. The file must be UTF-8 and no larger than 1 MB.

Lintel does not read `.markdownlint-cli2.*` files, `.markdownlintrc`, or `.markdownlint.cjs`
and `.mjs` files, which would run code. It also ignores an `extends` key. The status bar
then says, for example, ".markdownlint.json: extends is not followed".

### Where Lintel looks

Lintel starts in the document's folder and looks in each folder above it, one at a time.
It uses the first file it finds, so the nearest file wins. It stops after the first
folder that holds a `.git` folder or file, or at the top of the drive. So a file at the
root of a Git project applies to the whole project, and a file above the project does not.

A new document that you have not saved yet uses the rules in Settings.

### Which wins: the file or Settings

When a `.markdownlint` file applies to a document, Lintel uses that file's rules instead
of the rules in Settings. The two are not combined. In that case:

- the lint card says "Rule set by" and the file's name, and does not offer **Turn off this
  rule**
- the **Lint documents with markdownlint** checkbox in Settings still turns all linting off

If Lintel cannot read the file, it uses the rules in Settings instead. The status bar shows
"Lint config error" and the file's name. Click it, or press Enter on it, to see why in a
panel above the status bar. Press Escape to close the panel.

### When changes take effect

- When you edit and save the file, in Lintel or in another app, Lintel lints the open
  documents again with the new rules.
- When you delete the file, Lintel goes back to the next file up, or to Settings.
- When you add a new file, Lintel finds it the next time you switch to a Lintel window. It
  also looks when you open a document, save one under a new name, or save a `.markdownlint`
  file in Lintel.

Changes in Settings take effect at once.

### Example

This `.markdownlint.json` keeps every rule on, turns off the line length check, uses `-`
for bulleted lists, and allows two HTML elements:

```json
{
  "default": true,
  "MD013": false,
  "ul-style": { "style": "dash" },
  "no-inline-html": { "allowed_elements": ["details", "summary"] }
}
```

You can name a rule by its ID or its name, in any letter case. For every option, see
[markdownlint's rule pages](https://github.com/DavidAnson/markdownlint/tree/v0.42.2/doc).

## Fix issues

Lintel underlines each issue in the editor. The status bar shows how many there are, such
as "3 lint warnings".

### The lint card

![The lint card for an issue, with Fix and Turn off this rule](images/lint-card.png)

Hover over an underline, or put the cursor on it and press Option+Enter (Alt+Enter on
Windows and Linux). The lint card shows each issue there, with:

- the rule's ID and name, and what is wrong
- where the rule came from: "Rule from Lintel settings", or "Rule set by" a file
- **Fix**, if Lintel can fix the issue
- **Turn off this rule**, if the rule comes from Settings

### Go to the next problem

Choose **Edit > Lint > Next Lint Problem**, or press Cmd+' on macOS or F8 on Windows and
Linux. The cursor moves to the next problem and its lint card opens. After the last
problem, it goes back to the first.

If there is nowhere to go, the status bar says why:

- "No more lint problems": the document has none.
- "Lint is off": lint is turned off in Settings.
- "This document was not linted": the document is too large, or lint failed.
- "Lint has not finished": try again in a moment.

**Edit > Lint > Show Fixes at Cursor** opens the lint card for the problem at the cursor,
as Option+Enter (Alt+Enter on Windows and Linux) does.

### The lint list

![The lint list above the status bar, with Fix all and a Fix button for each issue](images/lint-list.png)

Click the lint count in the status bar to open the lint list. Its header shows how many
issues there are and how many Lintel can fix. Each row shows the line number, the rule and
the message.

- Click a row, or press Enter on it, to move the cursor to that issue. The list stays open.
- Choose **Fix** on a row to fix that issue.
- Press Escape, or choose the × button, to close the list. Focus goes back to the lint
  count in the status bar.

### Fix and Fix all

**Fix** fixes one issue. **Fix all**, in the status bar or the lint list header, fixes every
issue Lintel can fix in the document. If two fixes would change the same text, Lintel makes
only one of them.

Each **Fix**, and each **Fix all**, is one step in Undo. Press Cmd+Z (Ctrl+Z on Windows and
Linux) to undo it.

For every lint key, see [Keyboard shortcuts](Keyboard-Shortcuts).
