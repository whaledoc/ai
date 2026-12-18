# Placeholders: the full syntax

Contents: writing tags, values, formats, conditions, repeating content, reserved names, pictures from the data,
QR codes and barcodes, problems.

## Writing tags

Write tags as plain text: `<p>Dear {{firstName}},</p>`. The import turns each one into the editor's placeholder,
`<span data-placeholder="firstName">{{firstName}}</span>`, which is also accepted as written.

- A tag must be whole in one piece of text, on one line: `<strong>{{name}}</strong>` is a bold value, while
  `{{<strong>name</strong>}}` is never read as a tag.
- A value takes the formatting around its tag.
- `\{{` prints a literal `{{`.
- `{{! note }}` is a comment, left out of documents.
- `{{{name}}}` is the same as `{{name}}`.
- Text inside a tag is kept as written, and a date pattern's spaces stay.

## Values

- `{{name}}`
- `{{customer.address.city}}` reads inside an object.
- A name may hold spaces, as a spreadsheet column does: `{{First name}}`.
- Use the user's own field names, spelt and cased as in their data.

## Formats

Filters follow `|`. Arguments are quoted and separated by colons. An argument without quotes is a name from the
data: `{{price | currency:code}}` reads the currency from the field `code`.

| Filter | Examples | Notes |
|---|---|---|
| `upper`, `lower`, `trim` | `{{name \| upper}}` | |
| `default` | `{{note \| default:"None"}}` | Printed when the value is missing or empty. The only way to make a field optional |
| `number` | `{{qty \| number}}`, `{{qty \| number:"#,##0.00"}}`, `{{qty \| number:"#,##0.00":"de-DE"}}` | Pattern, then language |
| `currency` | `{{total \| currency:"EUR"}}`, `{{total \| currency:"EUR":"de-DE"}}` | The code is required, in capitals |
| `date` | `{{dueDate \| date:"MMM d, yyyy"}}`, `{{dueDate \| date:"d MMMM yyyy":"de-DE"}}` | The pattern is required. Data gives dates as `2026-10-30` |
| `image`, `qrcode`, `barcode` | Below | Written inside a picture box |

There are no other filters.

- **Colons between arguments, never commas.** A comma is an error.
- **No arithmetic.** `{{quantity * price}}` and sums don't work. Totals come from the data.
- **Language.** Without a language argument, `number`, `currency`, `date` and `@now` follow the workspace's
  language.
- **Required fields.** A document is refused when its data lacks a field the template uses, also one used only in
  a condition. `default` makes a field optional.

Date patterns: `d` day, `dd` day with two digits, `MMM` short month (Oct), `MMMM` full month (October), `MM` month as
two digits, `yyyy` year, `HH:mm` time on the 24-hour clock. Use `HH:mm` only on a value that holds a time: on a
plain date such as `2027-02-09` the document fails. Prefer a pattern with the month's name: `10/11/2027` reads
differently in the US and in Europe.

## Conditions

```
{{#if paid}}…{{/if}}
{{#if total > 1000}}…{{else if total > 100}}…{{else}}…{{/if}}
{{#unless paid}}…{{/unless}}
```

- Comparisons: `==`, `!=`, `<`, `<=`, `>`, `>=`, `&&` (or `and`), `||` (or `or`), parentheses.
- Text is quoted: `{{#if status == "paid"}}`.
- An empty value, `false`, `no` and `0` are false.

**Around whole paragraphs:** each tag alone in its own paragraph. These tag lines are removed from documents,
leaving no empty line.

```html
<p>{{#if bonus}}</p>
<p>You will also receive a bonus of {{bonus | currency:"USD"}}.</p>
<p>{{/if}}</p>
```

**Inside one paragraph:**
`<p>{{#if remote}}You work from home.{{else}}You work at our office.{{/if}}</p>`

All tags of one block sit in the same place: the body, or one table cell. An `{{#if}}` in one cell and its `{{/if}}`
in another is a problem. The one exception is a loop that repeats a table row (below).

## Repeating content

Lists of items (`{{#each items}}`) need JSON data. Inside the loop, names are the item's own: `{{description}}`, or
`{{this}}` for an item that is plain text.

| Inside a loop | Gives |
|---|---|
| `{{@number}}` | The item's position, from 1 |
| `{{@index}}` | The item's position, from 0 |
| `{{@first}}`, `{{@last}}` | True on the first and the last item |
| `{{../name}}` | A value outside the item |
| `{{@root.name}}` | A value from the top of the data |

- **A table row:** `{{#each items}}` at the start of the row's first cell, `{{/each}}` at the end of its last cell.
  The row repeats once per item.
  ```html
  <tr><td>{{#each items}}{{description}}</td><td>{{quantity}}</td><td>{{amount | currency:"EUR"}}{{/each}}</td></tr>
  ```
- **List items:** the tags in list items of their own. The tag items are removed and the items between them repeat.
  ```html
  <ul><li>{{#each services}}</li><li>{{this}}</li><li>{{/each}}</li></ul>
  ```
- **Paragraphs:** the tags in paragraphs of their own, as for a condition.

**No fallback to the outside.** Inside a loop a plain name is read from the item only. `{{invoiceNumber}}` inside
`{{#each items}}` is a missing value: write `{{../invoiceNumber}}`.

More forms:
- `{{#each items as |item|}}` names the item: `{{item.description}}`. `{{#each items as item}}` is refused.
- `{{#each items}}…{{else}}…{{/each}}`: the part after `{{else}}` is printed when the list is empty.
- `{{#with customer}}…{{/with}}` reads names from `customer` inside the block.
- `{{@key}}` is the name of each entry when `{{#each}}` walks an object.

## Reserved names

Names starting with `@` come from WhaleDoc, never from the data.

| Tag | Gives |
|---|---|
| `{{@now}}` | The day the document is made, in the workspace's language and time zone ("Nov 1, 2026" in US English). With a pattern: `{{@now \| date:"d MMMM yyyy, HH:mm"}}` |
| `{{@workspace.name}}` | The workspace's name |
| `{{@workspace.description}}` | The workspace's description |
| `{{@workspace.logo}}` | The workspace's logo, in a picture box (below) |
| `{{@user.fullName}}`, `{{@user.email}}` | The person who started the generation. A missing value when it was started through the API |
| `{{@doc.filename}}` | The document's file name |
| `{{@doc.templateName}}` | The template's name |

`@now` is the only date WhaleDoc fills in. There is no `@today`.

## Pictures from the data

A picture filled in from the data is a `div` holding its tag, at a fixed box size in pixels (96 per inch). The
value's picture is fitted inside the box, keeping its proportions.

```html
<div data-picture="image" data-name="photo" data-width="200" data-height="100" data-align="left">{{photo | image:"200x100"}}</div>
```

- The tag inside the `div` is required: without it the box stays empty in every document. Keep its name and size the
  same as `data-name`, `data-width` and `data-height`.
- `data-width` and `data-height`: whole pixels. Without them the box is 200 × 100. A box wider than the page
  shrinks to fit.
- `data-align`: `left` (the default), `center` or `right`. `data-wrap="true"` puts the text beside a left or right
  picture.
- The value in the data is the picture's web address.
- The workspace logo: `data-name="@workspace.logo"` and the tag `{{@workspace.logo | image:"160x60"}}`.
- A picture box is a block of its own: put the `div` between paragraphs, in a list item or in a table cell, never
  inside a `<p>`.

## QR codes and barcodes

```html
<div data-picture="qrcode" data-name="verifyUrl" data-width="150" data-height="150" data-align="center">{{verifyUrl | qrcode:"150x150"}}</div>
<div data-picture="barcode" data-name="sku" data-barcode="code128" data-width="300" data-height="100" data-align="left">{{sku | barcode:"code128":"300x100"}}</div>
```

- A QR code draws its value, often a web address.
- A barcode draws its digits or text. `data-barcode`: `code128`, `ean13` or `upc`.

## Problems

Placeholder mistakes come back in the answer's `problems`, not in `notKept`: a misspelt filter, a block that never
closes, a `currency` without a code, a reserved name that doesn't exist. Fix each one and send the template again.
