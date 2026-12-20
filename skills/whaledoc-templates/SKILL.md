---
name: whaledoc-templates
description: Write and change WhaleDoc document templates that come out in the WhaleDoc editor exactly as written. Use when the user wants a WhaleDoc template (an invoice, contract, offer letter, certificate, report or any document filled from their data), wants an existing WhaleDoc template changed, asks how WhaleDoc placeholders work ({{name}}, {{#if}}, {{#each}}, filters such as date and currency, names starting with @), or asks why a WhaleDoc template looks different from what they expected.
---

# WhaleDoc templates

A WhaleDoc template is a document with `{{placeholders}}`. WhaleDoc fills it from the user's data and makes one
document per row or record. You write the template as HTML and send it through WhaleDoc's MCP server. WhaleDoc
imports it into its template editor, where the user can open and change it.

The editor holds less than a web page does. The import keeps what the editor supports and drops the rest, often
without telling you. A template written like a web page looks different once the user opens it. This skill lists
what is kept. **Write only what this skill lists, and the template comes out as written.**

Reference files, read them when the template needs the detail:
- `references/page-and-layout.md`: every element, style, table and picture rule, and all that is dropped.
- `references/fonts.md`: the 102 fonts a template can use, and which suit what.
- `references/placeholders.md`: the full placeholder syntax, formats, conditions, loops and reserved names.
- `references/examples.md`: three complete templates with their data (offer letter, invoice, certificate).

When the WhaleDoc MCP server is connected, call `get_template_format` before writing. It returns the newest version
of these rules. Where it differs from this skill, follow `get_template_format`.

## 1. Before you write

1. **Get the data first.** Ask for a sample of the user's data (a JSON record, a spreadsheet's column names), or read
   the file they gave. Placeholders carry the user's own field names, never names you made up. With no data yet,
   propose the fields and get a yes before writing.
2. **Know the document.** What is it (invoice, letter, contract) and who reads it? Ask when it isn't clear.
3. **Check what exists.** When the user may mean a template they already have, list the workspace's templates and
   change that one (section 9) instead of making a second.
4. **Know the data's shape.** A list of items (invoice lines) needs JSON data. A spreadsheet gives one flat row per
   document and can't feed a repeating row.

## 2. The page

Without a page setup the template is A4, portrait, with margins of 25.4 mm and no header or footer. To set the page,
put one script element anywhere in the HTML:

```html
<script type="application/json" id="whaledoc-page-setup">
{"size": "A4", "orientation": "PORTRAIT", "margins": {"topMm": 25, "rightMm": 20, "bottomMm": 25, "leftMm": 20},
 "header": "<p style=\"text-align: right\">Doe Consulting</p>",
 "footer": "<p>Page <span data-page-field=\"page\"></span> of <span data-page-field=\"pages\"></span></p>"}
</script>
```

- `size`: `A4` or `LETTER`. `orientation`: `PORTRAIT` or `LANDSCAPE`. `margins`: all four, each 0 to 80 (mm).
  All three are required.
- `header` and `footer` are HTML as a JSON string, written by the same rules as the body. Placeholders work in them.
- **Margins exist only here.** `margin` and `padding` in a style are dropped.
- A page break: `<div data-page-break></div>`.
- Page numbers: `<span data-page-field="page"></span>` and `<span data-page-field="pages"></span>`.
- `<header>` and `<footer>` elements never become the page's header or footer. Use the page setup.

## 3. Text and fonts

Text without a style is Arial 11 pt in dark grey (`#111827`). Styles go **inline**, in the `style` attribute. A
`<style>` block, a stylesheet, `class` and `id` are all dropped.

| What | Write | Never |
|---|---|---|
| Font | `font-family: Montserrat`. The first name must be one of the 102 fonts in `references/fonts.md`, such as Arial, Times New Roman, Inter or Lora | Any other font, or a list starting with one (`Helvetica, Arial`) |
| Size | Points: `font-size: 12pt`, `10.5pt` | `px`, `em`, `rem`, `%` |
| Colour | `color: #1D4ED8`, `rgb(29, 78, 216)` | Colour names (`red`, `navy`) |
| Bold, italic | `<strong>`, `<em>`, or `font-weight: bold`, `font-style: italic` | |
| Underline, strike | `<u>`, `<s>` | |
| Highlight | `<mark data-color="#FEF08A">`, or `background-color` on a `span` | `background` on a paragraph or cell |
| Line spacing | `line-height: 1.5` or `150%` on `p`, `h1` to `h3` | `px`, `em` |
| Headings | `h1`, `h2`, `h3` | `h4` to `h6` (they become `h3`) |
| Link | `<a href="https://…">`, also `mailto:` and `tel:` | A link whose address is a placeholder |
| Line break | `<br>` inside a paragraph | |

`color`, `font-size` and `font-family` go on a `span`, or on `p` and `h1` to `h3`. A dropped font, size or colour
gives no warning: the text simply stays Arial 11 pt dark grey.

## 4. Alignment and layout

- **Alignment:** `text-align: left`, `center`, `right` or `justify` on `p`, `h1` to `h3`. Nowhere else.
- **In a table cell or list item:** these take no style. Put a paragraph inside:
  `<td><p style="text-align: right">{{total}}</p></td>`.
- **Side by side** (an address beside a logo, two signature blocks): a table with `data-borders="none"`. There are
  no floating boxes, no placed boxes, no text columns and no flexbox or grid.
- **Space between blocks:** an empty paragraph or the line spacing. `margin` and `padding` are dropped.
- **Lines and boxes:** `<hr>` and `border` on text are dropped. A table's own borders are the only lines.

## 5. Tables and lists

- A table fills the width between the margins. Columns share it equally unless given widths in pixels:
  `<col width="120">`, or `width="120"` on the first row's cells. Percentages and CSS widths count as no width.
- Every table has thin grey borders. `<table data-borders="none">` has none.
- Shade a cell with `data-shading="#F3F4F6"`. `background-color` on a cell is dropped.
- `colspan` and `rowspan` merge cells.
- **A row of only `<th>` cells at the top repeats on each new page.** Use it for the column titles of a long table.
- Lists: `<ul>` and `<ol>` with `<li>`, at most two levels. `<ol start="4">` starts the numbering at 4.

## 6. Placeholders

Write tags as plain text: `<p>Dear {{firstName}},</p>`.

- **A value:** `{{name}}`, `{{customer.address.city}}`. A name may hold spaces, as a spreadsheet column does.
- **A tag stays whole in one piece of text, on one line.** `<strong>{{name}}</strong>` is a bold value.
  `{{<strong>name</strong>}}` is never read as a tag.
- A value takes the formatting around its tag.

Formats, written as filters after `|`. Arguments are quoted and separated by colons:

| For | Write |
|---|---|
| Text | `{{name \| upper}}`, `{{name \| lower}}`, `{{name \| trim}}` |
| A missing or empty value | `{{note \| default:"None"}}` |
| A number | `{{qty \| number}}`, `{{qty \| number:"#,##0.00"}}`, `{{qty \| number:"#,##0.00":"de-DE"}}` |
| Money | `{{total \| currency:"EUR"}}`, `{{total \| currency:"EUR":"de-DE"}}`. The code is required, in capitals |
| A date | `{{dueDate \| date:"MMM d, yyyy"}}`, `{{dueDate \| date:"d MMMM yyyy":"de-DE"}}`. The pattern is required |

These are all the text, number and date filters. Never invent another (`capitalize`, `round`, `truncate` and the
like don't exist). Always format money and dates: a raw `1200` or `2027-02-09` reads badly in a document. The data
gives dates as `2027-02-09`.

- **No sums in a template.** `{{quantity * price}}` doesn't work. Totals and amounts come from the data: ask the
  user to include them.
- **Colons between arguments, never commas.** `{{total | currency:"EUR","de-DE"}}` is an error.
- **Language.** Without a language argument, numbers, money and dates follow the workspace's language.
- **Every field is required.** A document is refused when its data lacks a field the template uses, also one
  used only in `{{#if}}`. Give a field that may be missing a `default`: `{{note | default:""}}`.

**Conditions:** `{{#if paid}}…{{/if}}`, `{{#if total > 1000}}…{{else if total > 100}}…{{else}}…{{/if}}`,
`{{#unless paid}}…{{/unless}}`. Text is quoted: `{{#if status == "paid"}}`. An empty value, `false`, `no` and `0`
are false.

Around whole paragraphs, put each tag **alone in its own paragraph**. These tag lines are removed from the
documents and leave no empty line:

```html
<p>{{#if bonus}}</p>
<p>You will also receive a bonus of {{bonus | currency:"USD"}}.</p>
<p>{{/if}}</p>
```

Inside one paragraph: `<p>{{#if remote}}You work from home.{{else}}You work at our office.{{/if}}</p>`.

**Repeating rows:** `{{#each items}}` at the start of the row's first cell, `{{/each}}` at the end of its last cell.
The row repeats once per item, and inside it names are the item's own. A value from outside the item needs
`{{../invoiceNumber}}`: a plain `{{invoiceNumber}}` inside the loop is a missing value.

```html
<tr><td>{{#each items}}{{description}}</td><td>{{quantity}}</td><td>{{amount | currency:"EUR"}}{{/each}}</td></tr>
```

Never write numbered placeholders (`{{item1}}`, `{{item2}}`) for a list. Lists and paragraphs repeat too
(`references/placeholders.md`).

## 7. Reserved placeholders

Names starting with `@` are filled in by WhaleDoc, never from the user's data. Never use `@` for a data field.

| Tag | Gives |
|---|---|
| `{{@now}}` | The day the document is made, written in the workspace's language. With a pattern: `{{@now \| date:"d MMMM yyyy"}}` |
| `{{@workspace.name}}` | The workspace's name. Also `@workspace.description` |
| `{{@workspace.logo}}` | The workspace's logo, as a picture (section 8) |
| `{{@user.fullName}}`, `{{@user.email}}` | The person who started the generation. A missing value when it was started through the API |
| `{{@doc.filename}}`, `{{@doc.templateName}}` | The document's file name and its template's name |
| `{{@number}}`, `{{@index}}` | Inside `{{#each}}`: the item's position, from 1 and from 0 |
| `{{@first}}`, `{{@last}}` | Inside `{{#each}}`: true on the first and the last item |

`@now` is the only date WhaleDoc fills in. There is no `@today`.

## 8. Pictures

- **The same in every document** (a logo, a signature): `<img src="…" width="160">` alone in its own `<p>`. `src` is
  a public `https://` address or a `data:` picture. Size in pixels through `width` and `height`. It always stands
  on a line of its own, left-aligned. For a centred or right-aligned logo, put it in a table cell or use the
  workspace logo box below.
- **From the data** (a photo per person): a box of a fixed size holding its tag, never an `<img>`:
  ```html
  <div data-picture="image" data-name="photo" data-width="200" data-height="100" data-align="left">{{photo | image:"200x100"}}</div>
  ```
- **The workspace logo:** the same box with `data-name="@workspace.logo"` and `{{@workspace.logo | image:"160x60"}}`.
- **QR codes and barcodes:** `data-picture="qrcode"` or `"barcode"` (`references/placeholders.md`).
- A picture box is a block of its own: between paragraphs, in a table cell or in a list item, never inside a `<p>`.
- No inline `<svg>`, no `<canvas>`, no pictures from private or local addresses.

## 9. The steps

1. Call `get_template_format` and read it.
2. Write the HTML by these rules. Start from the closest example in `references/examples.md`.
3. Run the check in section 11 against your HTML.
4. Send it with `create_template` (`name`, `html`).
5. Read the answer:
   - `notKept`: what the import left out or changed, one sentence each.
   - `problems`: placeholder mistakes (a misspelt filter, a block that never closes).
   - `placeholders`: the fields the template expects.
6. Fix each thing in `notKept` and `problems` with something this skill lists, and send the HTML again with
   `update_template_draft` (`templateId`, `revision`, `html`). Repeat until both are empty, or until what is left
   can't be done in the editor.
7. **An empty `notKept` doesn't mean nothing was dropped.** Unlisted styles, fonts, sizes and classes go without a
   sentence. Step 3 is the only check for those.
8. **Never publish without the user's yes.** The template is a draft until `publish_template_draft`. Generations
   use the published version.

**Changing a template:** read it with `get_template_html`, change only what was asked, and send it with
`update_template_draft` and the `revision` you read. Keep fixed-picture `div`s exactly as you received them. When
the save is refused because the draft changed meanwhile, read it again and redo your change. Never overwrite the
user's own edits. Templates uploaded as Word or ODT files can't be changed this way. Tell the user that such a
template is changed in Word and uploaded again in the app.

## 10. Mistakes to avoid

- **Web-page habits.** `<style>` blocks, classes, `margin`, `padding`, `border`, `float`, `position`, `display`,
  flexbox and grid are all dropped.
- **Wrong units.** `font-size: 16px` is dropped. Write `12pt`.
- **Fonts not in `references/fonts.md`.** Helvetica, Calibri, Georgia and system fonts are dropped.
- **Colour names.** Write the code.
- **Other template languages.** WhaleDoc is not Jinja or Liquid: no `{% for %}`, `{% if %}` or `{{ x|filter(arg) }}`.
  Blocks are `{{#if}}` and `{{#each}}`, and filter arguments follow a colon.
- **`{{#each items as item}}`** is refused. Inside the loop, write the item's own names, or name the item with
  `{{#each items as |item|}}`.
- **An outside value inside a loop** without `../`.
- **Sums and arithmetic** in a tag.
- **A tag split by formatting**, or an `{{#if}}` in one table cell with its `{{/if}}` in another.
- **A styled table cell.** Put a styled paragraph inside the cell.
- **Dividing lines.** `<hr>` is left out.
- **Invented features.** Write only what this skill, its reference files or `get_template_format` show. For
  anything else, tell the user you can't confirm it is supported and offer the closest thing that is.

## 11. Check before sending

Go through your HTML once:

1. Every style is inline, and each property is one of: `text-align`, `color`, `font-size`, `font-family`,
   `font-weight`, `font-style`, `text-decoration`, `background-color`, `line-height`.
2. Every font is in `references/fonts.md`, every size is in points, every colour is a code.
3. Margins, header and footer are in the page setup, nowhere else.
4. Side-by-side content is a table without borders.
5. Alignment in cells and list items is on a paragraph inside them.
6. Every placeholder name is a field of the user's data, spelt as in the data, or a reserved `@` name from section 7.
7. Every money and date value has its filter. Every `currency` has a code, every `date` a pattern.
8. Every `{{#if}}`, `{{#unless}}` and `{{#each}}` closes, in the same place it opened. Values from outside a loop
   are written with `../`.
9. Lists of items repeat with `{{#each}}`, and the data is JSON.
10. Pictures from the data are picture boxes with their tag inside. Fixed pictures use public addresses.
11. Headings stop at `h3`, lists at two levels.

## 12. Report back

After the template is saved, tell the user:

1. **The link** to open it in the editor (`appLinks.editor`).
2. **The fields it expects**, from `placeholders`, for the user to match against their data.
3. **What differs from what they asked**, in plain words, with what you used in its place ("The editor has no
   floating boxes. The logo sits in a two-column header."). Describe the template as it was saved, not as you first
   wrote it.
4. **That it is a draft**, and ask whether to publish it. After publishing, offer a test document from their sample
   data. The sample must hold every field the template uses.

Keep it short. Never say only "Done".
