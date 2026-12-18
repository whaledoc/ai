# The page, text, tables and pictures: every rule

Contents: the document, the page setup, elements that are kept, styles, changed or unwrapped, lists, tables, page
numbers, fixed pictures, not supported.

## The document

- **A full HTML document or a body fragment.** Only the body is read. `<head>` and everything in it is ignored.
- **Encoding:** UTF-8.
- **Size:** after the import the body holds at most 5,000,000 characters.
- **Text is spaced as a browser shows it.** A line break and the indent around it become one space, and runs of
  spaces become one space. Indenting the source is fine. `&nbsp;` stays. Use `<br>` for a line break inside a
  paragraph.
- **The page.** Without a page setup, a template is A4, portrait, with margins of 25.4 mm on every side and no
  header or footer.

## The page setup

One script element, anywhere in the file, sets the page, header and footer:

```html
<script type="application/json" id="whaledoc-page-setup">
{"size": "A4", "orientation": "PORTRAIT", "margins": {"topMm": 25, "rightMm": 20, "bottomMm": 25, "leftMm": 20},
 "header": "<p style=\"text-align: right\">Doe Consulting</p>", "footer": "<p>Page <span data-page-field=\"page\"></span></p>"}
</script>
```

- `size`: `A4` or `LETTER`. `orientation`: `PORTRAIT` or `LANDSCAPE`. `margins`: `topMm`, `rightMm`, `bottomMm`,
  `leftMm`, each 0 to 80. All three are required.
- `header` and `footer`: HTML written by these same rules, as a JSON string. A missing one is empty. What they lose
  in the import is listed as "In the header: …" or "In the footer: …".
- Placeholders work in the header and footer as in the body.
- A setup that can't be read (not JSON, a margin out of range, an unknown size) is left out with a sentence, and the
  template uses the default page.

## Elements that are kept

| Element | Kept attributes | Becomes |
|---|---|---|
| `p` | `style`, `data-line-spacing` | a paragraph |
| `h1`, `h2`, `h3` | `style`, `data-line-spacing` | a heading, level 1 to 3 |
| `strong`, `b` | none | bold |
| `em`, `i` | none | italic |
| `u` | none | underlined |
| `s`, `strike`, `del` | none | struck through |
| `mark` | `data-color` | highlighted: the colour in `data-color`, yellow without one |
| `span` | `style`, `data-placeholder`, `data-page-field` | styled text, a placeholder or a page number |
| `br` | none | a line break inside the paragraph |
| `a` | `href` (`https:`, `http:`, `mailto:`, `tel:`) | a link, drawn blue and underlined |
| `ul`, `li` | none | bulleted lists, two levels |
| `ol` | `start` (a whole number from 1) | a numbered list, two levels |
| `table` | `data-borders` (`none` only) | a table |
| `thead`, `tbody`, `tr` | none | rows |
| `col` | `width` (px) | a column's width |
| `td`, `th` | `colspan`, `rowspan`, `data-shading`, `colwidth`, `width` (px) | a cell. `th` is bold, and a row of `th` repeats at the top of each new page |
| `div` | `data-page-break` | a page break: `<div data-page-break></div>` |
| `div` | `data-picture`, `data-name`, `data-barcode`, `data-width`, `data-height`, `data-align`, `data-wrap` | an image, QR code or barcode placeholder |
| `img` | `src`, `width`, `height` | a picture that is the same in every document |

Every other attribute is dropped without a sentence (`class`, `id`, `width` on a table, `align`, `bgcolor`).

## Styles

Only these properties are read, in the `style` attribute. Everything else is dropped without a sentence.

| Property | Where | Accepted values |
|---|---|---|
| `text-align` | `p`, `h1` to `h3` | `left` (the default), `center`, `right`, `justify` |
| `color` | `span`, or `p` and `h1` to `h3` | `#rgb`, `#rrggbb`, `#rrggbbaa`, `rgb(r, g, b)`, `rgba(r, g, b, a)`. Colour names are dropped |
| `font-size` | as `color` | points only: `12pt`, `10.5pt`. `px`, `em` and `%` are dropped |
| `font-family` | as `color` | the first name must be one of Arial, Times New Roman, Roboto, Open Sans, Lato, Montserrat, Inter, Poppins |
| `font-weight` | `span`, or a block's text | `bold`, `bolder` or 700 and up becomes bold |
| `font-style` | as `font-weight` | `italic` or `oblique` becomes italic |
| `text-decoration` | as `font-weight` | `underline` and `line-through` |
| `background-color` | `span`, `mark` | the highlight colour. On `mark`, `data-color` wins |
| `line-height` | `p`, `h1` to `h3` | a number (`1.5`) or a percentage (`150%`). `px` and `em` are dropped |

Text without a style is Arial 11 pt in dark grey (`#111827`). `data-line-spacing` (above 0, at most 10, 1.15 by
default) is the editor's own form of `line-height`. Cells, list items and lists take no style: put a
`<p style="text-align: right">` inside the cell or item.

## Changed or unwrapped

- `h4`, `h5`, `h6` become level 3 headings, with a sentence.
- `blockquote`, `pre`, `figcaption`, `dt`, `dd`, `legend`, `summary` become plain paragraphs. A table's `<caption>`
  is lost: write it as a paragraph above the table.
- A `div` holding only text becomes a paragraph. A `div` holding blocks gives way to them.
- `section`, `article`, `main`, `header`, `footer`, `nav`, `aside`, `figure`, `form`, `font`, `small`, `big`, `sub`,
  `sup`, `code` and every other element not listed give way to their contents, which stay.
- A third list level and deeper moves up to the second level, with a sentence.
- A link to anything but a web, email or phone address becomes its text, with a sentence.
- Form fields become their text, with a sentence.

## Lists

`<ul>` and `<ol>` with `<li>`, nested at most two levels (a `<ul>` or `<ol>` inside an `<li>`). An item may hold
several paragraphs: `<li><p>First line</p><p>Second line</p></li>`. Only the first has the bullet or number.
Numbering starts at 1, or at `<ol start="4">`.

## Tables

- Rows go in `<thead>`, `<tbody>` or straight in `<table>`. Up to 63 columns.
- Every table fills the width between the margins. Its columns share it equally, unless widths are given in pixels:
  `colwidth="120"` on the first row's cells, `width="120"` on them, or `<col width="120">`. Columns without a width
  share what is left. When every column has a width, the table is as wide as they add up to, and a table wider than
  the page shrinks to fit. Percentages and CSS widths count as no width.
- Every table has thin grey borders. `<table data-borders="none">` has none.
- `colspan` and `rowspan` merge cells.
- `data-shading="#f3f4f6"` fills a cell. `background-color` on a cell is dropped.
- A row made only of `<th>` cells at the top repeats on each new page.
- A cell holds text or blocks: `<td>Text</td>`, `<td><p>…</p><ul>…</ul></td>`.

**Two columns side by side:**

```html
<table data-borders="none">
<tr>
<td><p><strong>Doe Consulting</strong><br>1 Main Street<br>Springfield</p></td>
<td><p style="text-align: right">Invoice {{invoiceNumber}}<br>{{invoiceDate | date:"MMM d, yyyy"}}</p></td>
</tr>
</table>
```

## Page numbers

`<span data-page-field="page"></span>` prints the page's number, `<span data-page-field="pages"></span>` the number
of pages:
`<p>Page <span data-page-field="page"></span> of <span data-page-field="pages"></span></p>`.
They work in the body and in the header and footer.

## Fixed pictures

A picture that is the same in every document (a logo, a signature) is an `<img>`.

- `src` is a public `https://` or `http://` address, or a `data:` picture (`data:image/png;base64,…`).
- An address is fetched once, when the template is made. At most 20 addresses per template. Private and local
  addresses are refused.
- At most 50 `data:` pictures per template.
- Each picture is at most 5 MB and 10,000 px on a side. PNG, JPEG, GIF (its first frame), WebP and SVG are read.
- Size: `width` and `height` in pixels. One side keeps the proportions. Without either, the picture keeps its own
  size, at most 600 px wide. `style="width: …"` and percentages are ignored.
- Each picture stands on a line of its own, left-aligned. Best: an `<img>` alone in its own `<p>`.
- A picture that can't be kept is left out with a sentence saying why.
- When changing a template, the editor's own fixed pictures come back as
  `<div data-picture="fixed" data-picture-id="…">`. Keep these `div`s as you received them.

Pictures the data sends are picture boxes (`placeholders.md`), never `<img>`.

## Not supported

| Written | What happens | Sentence in `notKept` |
|---|---|---|
| `<style>`, `<link rel="stylesheet">` | left out. Write styles inline | yes, once |
| `<script>` (other than the page setup), `<noscript>`, `<template>`, `<meta>`, `<title>` | left out | no |
| `<img>` with a relative, `cid:` or `blob:` address, inline `<svg>`, `<canvas>` | left out | yes |
| `<video>`, `<audio>`, `<iframe>`, `<object>`, `<embed>` | left out | yes |
| `<input>`, `<select>`, `<textarea>`, `<button>` | their text | yes |
| `<hr>` | left out | yes |
| `h4` to `h6`, a third list level | moved to level 3 and to the second level | yes |
| comments `<!-- -->` | left out | no |
| `class`, `id` and other attributes, and style properties such as `margin`, `padding`, `border`, `background`, `width`, `float`, `position`, `columns`, `display` | dropped: no floating or placed boxes, text columns, text boxes or borders on text | **no** |
| fonts not on the list, sizes not in points, colour names | dropped: the text keeps Arial 11 pt dark grey | **no** |
| a link whose address is a placeholder (`href="{{url}}"`) | becomes its text | yes |

The rows marked **no** are the ones to watch: the answer reports nothing, and the template looks different from
what you wrote.
