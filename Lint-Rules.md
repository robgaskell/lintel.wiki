Lintel checks your Markdown as you type, using [markdownlint](https://github.com/DavidAnson/markdownlint)
0.42.2, and underlines each issue. It does not lint documents over 1,000,000 bytes (about 1 MB).

## Fix issues

The status bar shows how many issues there are, such as "3 lint warnings".

### The lint card

![The lint card for an issue, with Fix and Turn off this rule](images/lint-card.png)

Hover over an underline, or put the cursor on it and press Option+Enter (Alt+Enter on Windows
and Linux). The card shows the rule, what is wrong, and where the rule comes from: "Rule from
Lintel settings" or "Rule set by" a file. It offers **Fix** when Lintel can fix the issue, and
**Turn off this rule** when the rule comes from Settings.

### Go to the next problem

Choose **Edit > Lint > Next Lint Problem**, or press Cmd+' (F8 on Windows and Linux). The
cursor moves to the next problem, wrapping round at the end, and opens its lint card. If there
is nowhere to go, the status bar says why:

- **"No more lint problems":** the document has none.
- **"Lint is off":** lint is turned off in Settings.
- **"This document was not linted":** the document is too large, or lint failed.
- **"Lint has not finished":** try again in a moment.

**Edit > Lint > Show Fixes at Cursor** does the same as Option+Enter.

### The lint list

![The lint list above the status bar, with Fix all and a Fix button for each issue](images/lint-list.png)

Click the lint count in the status bar. The header shows how many issues there are and how
many Lintel can fix.

- **Go to an issue:** click its row, or press Enter on it. The list stays open.
- **Fix one issue:** choose **Fix** on its row.
- **Close the list:** press Escape or choose ×. Focus goes back to the lint count.

### Fix all

**Fix all**, in the status bar or the list header, fixes every issue Lintel can fix. If two
fixes would change the same text, Lintel makes only one. Each **Fix** or **Fix all** is one
Undo step: press Cmd+Z (Ctrl+Z on Windows and Linux).

## Turn rules on or off in Settings

![Settings, Lint section, with a checkbox for each rule](images/settings-lint.png)

1. Open **Settings > Lint**. See [Settings](Features#settings).
2. Untick **Lint documents with markdownlint** to stop all linting, or untick one rule under
   **Rules**, such as **MD013 line-length**.

**Turn off this rule** on the lint card unticks the same checkbox. To set a rule's options,
such as MD013's line length, use a `.markdownlint` file.

## Use a .markdownlint file

A `.markdownlint` file sets the rules for every document in its folder and the folders below,
so everyone on a project uses the same rules. For example, save this as `.markdownlint.json` to
turn off line length, use `-` for bullets and allow two HTML elements:

```json
{
  "default": true,
  "MD013": false,
  "ul-style": { "style": "dash" },
  "no-inline-html": { "allowed_elements": ["details", "summary"] }
}
```

Name a rule by its ID or its name, in any letter case. For every option, see
[markdownlint's rule pages](https://github.com/DavidAnson/markdownlint/tree/v0.42.2/doc).

### File names

If a folder has more than one of these, Lintel uses the first:

1. `.markdownlint.json`
2. `.markdownlint.jsonc`
3. `.markdownlint.yaml`
4. `.markdownlint.yml`

- **Format:** UTF-8, at most 1 MB. JSON may contain comments and trailing commas.
- **Not read:** `.markdownlint-cli2.*`, `.markdownlintrc`, and `.markdownlint.cjs` and `.mjs`
  files, which would run code.
- **`extends` is ignored:** the status bar says so, such as ".markdownlint.json: extends is not
  followed".

### Which file applies

Lintel looks in the document's folder, then each folder above, and uses the nearest file. It
stops after the first folder holding a `.git` folder or file, so a file above a Git project
does not apply to it.

- **The file replaces Settings,** with no mixing. **Lint documents with markdownlint** still
  turns all linting off.
- **New documents you have not saved** use Settings.
- **If Lintel cannot read the file,** it uses Settings, and the status bar shows "Lint config
  error" and the file name. Click it, or press Enter on it, to see why. Press Escape to close.

### When changes take effect

- **Save the file**, in Lintel or another app: Lintel lints open documents again.
- **Delete the file:** Lintel uses the next file up, or Settings.
- **Add a file:** Lintel finds it when you next switch to a Lintel window or open a document. It
  also looks when you save a document under a new name, or save a `.markdownlint` file in Lintel.
- **Change Settings:** takes effect at once.

## The rules

All 53 rules are on by default. **Fix: Yes** means Lintel can fix some of that rule's issues.
Click a rule's ID for its options.

| ID | Name | What it checks | Fix |
| --- | --- | --- | --- |
| [MD001](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md001.md) | heading-increment | Heading levels go up one at a time: no `####` after `##` | No |
| [MD003](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md003.md) | heading-style | One heading style, such as `#` or underlined | No |
| [MD004](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md004.md) | ul-style | One bullet marker: `-`, `*` or `+` | Yes |
| [MD005](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md005.md) | list-indent | Same indent for list items at the same level | Yes |
| [MD007](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md007.md) | ul-indent | Same indent for nested bulleted lists (2 spaces unless you set it) | Yes |
| [MD009](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md009.md) | no-trailing-spaces | No spaces at line ends | Yes |
| [MD010](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md010.md) | no-hard-tabs | No tabs; use spaces | Yes |
| [MD011](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md011.md) | no-reversed-links | No reversed links, such as `(text)[url]` | Yes |
| [MD012](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md012.md) | no-multiple-blanks | At most one blank line in a row | Yes |
| [MD013](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md013.md) | line-length | Lines at most 80 characters, unless you set another length | No |
| [MD014](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md014.md) | commands-show-output | `$` before shell commands only when output is shown | Yes |
| [MD018](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md018.md) | no-missing-space-atx | A space after a heading's `#` | Yes |
| [MD019](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md019.md) | no-multiple-space-atx | Only one space after a heading's `#` | Yes |
| [MD020](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md020.md) | no-missing-space-closed-atx | A space inside the `#` marks of a closed heading, such as `# Title #` | Yes |
| [MD021](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md021.md) | no-multiple-space-closed-atx | Only one space inside the `#` marks of a closed heading | Yes |
| [MD022](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md022.md) | blanks-around-headings | A blank line above and below each heading | Yes |
| [MD023](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md023.md) | heading-start-left | Headings start at the beginning of the line | Yes |
| [MD024](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md024.md) | no-duplicate-heading | No two headings with the same text | No |
| [MD025](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md025.md) | single-title (also single-h1) | Only one top-level heading | No |
| [MD026](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md026.md) | no-trailing-punctuation | No punctuation such as `.` or `:` at the end of headings | Yes |
| [MD027](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md027.md) | no-multiple-space-blockquote | Only one space after a block quote's `>` | Yes |
| [MD028](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md028.md) | no-blanks-blockquote | No blank line inside a block quote | No |
| [MD029](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md029.md) | ol-prefix | One numbering style, such as `1. 2. 3.` | Yes |
| [MD030](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md030.md) | list-marker-space | One space after a list marker | Yes |
| [MD031](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md031.md) | blanks-around-fences | A blank line above and below each fenced code block | Yes |
| [MD032](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md032.md) | blanks-around-lists | A blank line above and below each list | Yes |
| [MD033](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md033.md) | no-inline-html | No HTML in the Markdown | No |
| [MD034](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md034.md) | no-bare-urls | No bare web addresses: use `<` and `>` or a link | Yes |
| [MD035](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md035.md) | hr-style | One horizontal rule style, such as `---` | No |
| [MD036](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md036.md) | no-emphasis-as-heading | No bold or italic line used as a heading | No |
| [MD037](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md037.md) | no-space-in-emphasis | No spaces just inside `*` or `_` markers | Yes |
| [MD038](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md038.md) | no-space-in-code | No extra spaces just inside backticks | Yes |
| [MD039](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md039.md) | no-space-in-links | No spaces just inside link text brackets | Yes |
| [MD040](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md040.md) | fenced-code-language | Fenced code blocks name their language, such as ` ```js ` | No |
| [MD041](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md041.md) | first-line-heading (also first-line-h1) | The file starts with a top-level heading | No |
| [MD042](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md042.md) | no-empty-links | No empty links, such as `()` or `(#)` | No |
| [MD043](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md043.md) | required-headings | Headings follow a structure you set. Checks nothing until you set `headings` | No |
| [MD044](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md044.md) | proper-names | Names you list have the right capitals. Checks nothing until you set `names` | Yes |
| [MD045](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md045.md) | no-alt-text | Images have alternative text | No |
| [MD046](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md046.md) | code-block-style | One code block style: fenced or indented | No |
| [MD047](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md047.md) | single-trailing-newline | The file ends with one line break | Yes |
| [MD048](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md048.md) | code-fence-style | One code fence mark: ` ``` ` or `~~~` | No |
| [MD049](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md049.md) | emphasis-style | One italic marker: `*` or `_` | Yes |
| [MD050](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md050.md) | strong-style | One bold marker: `**` or `__` | Yes |
| [MD051](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md051.md) | link-fragments | Links to `#a-heading` point to a heading that exists | Yes |
| [MD052](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md052.md) | reference-links-images | Reference links and images use a defined label | No |
| [MD053](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md053.md) | link-image-reference-definitions | Every reference definition is used | Yes |
| [MD054](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md054.md) | link-image-style | Only the link and image styles you allow. All are allowed unless you set it | Yes |
| [MD055](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md055.md) | table-pipe-style | Table rows all start and end with `\|` in the same way | No |
| [MD056](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md056.md) | table-column-count | Each table row has as many cells as the header row | No |
| [MD058](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md058.md) | blanks-around-tables | A blank line above and below each table | Yes |
| [MD059](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md059.md) | descriptive-link-text | Link text says where the link goes, not "click here" or "link" | No |
| [MD060](https://github.com/DavidAnson/markdownlint/blob/v0.42.2/doc/md060.md) | table-column-style | One spacing style for a table's `\|` marks | Yes |

For every lint key, see [Keyboard shortcuts](Keyboard-Shortcuts#lint-keys).
