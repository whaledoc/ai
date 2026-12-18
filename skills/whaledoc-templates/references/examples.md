# Complete examples

Each example imports with nothing left out. Start from the closest one. Data is shown as JSON.

## An offer letter: fields, formats and a condition

```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="utf-8"><title>Offer letter</title></head>
<body>
<p style="text-align: right">{{@now | date:"MMM d, yyyy"}}</p>
<h1>Offer of employment</h1>
<p>Dear {{candidate.firstName}} {{candidate.lastName}},</p>
<p>We are pleased to offer you the position of <strong>{{jobTitle}}</strong> at Doe Consulting, starting on {{startDate | date:"MMM d, yyyy"}}.</p>
<p>Your yearly salary will be {{salary | currency:"USD"}}, paid monthly.</p>
<p>{{#if signingBonus}}</p>
<p>You will also receive a signing bonus of {{signingBonus | currency:"USD"}} with your first salary.</p>
<p>{{/if}}</p>
<p>{{#if remote}}You can work from home.{{else}}You will work at our office in {{officeCity}}.{{/if}}</p>
<h2>Next steps</h2>
<ol><li>Sign this letter.</li><li>Send it to <a href="mailto:jane.doe@example.com">jane.doe@example.com</a> by {{replyBy | date:"MMM d, yyyy"}}.</li></ol>
<p>Kind regards,</p>
<p>Jane Doe<br>Doe Consulting</p>
</body>
</html>
```

Data:

```json
{"candidate": {"firstName": "John", "lastName": "Doe"}, "jobTitle": "Analyst", "startDate": "2027-02-01",
 "salary": 62000, "signingBonus": 2000, "remote": "no", "officeCity": "Boston", "replyBy": "2027-01-15"}
```

## An invoice: the logo, a repeating table row and a total

```html
<div data-picture="image" data-name="@workspace.logo" data-width="160" data-height="60" data-align="left">{{@workspace.logo | image:"160x60"}}</div>
<h1>Invoice {{invoiceNumber}}</h1>
<p>Date: {{invoiceDate | date:"MMM d, yyyy"}}<br>Due: {{dueDate | date:"MMM d, yyyy"}}</p>
<p><strong>Bill to</strong><br>{{customer.name}}<br>{{customer.street}}<br>{{customer.city}}</p>
<table>
<thead><tr><th>Description</th><th>Quantity</th><th><p style="text-align: right">Price</p></th><th><p style="text-align: right">Amount</p></th></tr></thead>
<tbody>
<tr><td>{{#each items}}{{description}}</td><td>{{quantity}}</td><td><p style="text-align: right">{{price | currency:"EUR"}}</p></td><td><p style="text-align: right">{{amount | currency:"EUR"}}{{/each}}</p></td></tr>
<tr><td colspan="3" data-shading="#F3F4F6"><strong>Total</strong></td><td data-shading="#F3F4F6"><p style="text-align: right"><strong>{{total | currency:"EUR"}}</strong></p></td></tr>
</tbody>
</table>
<p>{{#if note}}</p>
<p><em>{{note}}</em></p>
<p>{{/if}}</p>
<p>Doe Consulting, <a href="https://example.com">example.com</a></p>
<p style="text-align: right"><span style="font-size: 9pt; color: #6B7280">Page <span data-page-field="page"></span> of <span data-page-field="pages"></span></span></p>
```

Data:

```json
{"invoiceNumber": "2027-001", "invoiceDate": "2027-01-10", "dueDate": "2027-02-09",
 "customer": {"name": "John Doe", "street": "1 Main Street", "city": "Springfield"},
 "items": [{"description": "Consulting", "quantity": 10, "price": 120, "amount": 1200}],
 "total": 1200, "note": "Thank you for your business."}
```

## A certificate: fonts, colours and a QR code

```html
<h1 style="text-align: center">Certificate of completion</h1>
<p style="text-align: center"><span style="font-size: 14pt">This certifies that</span></p>
<p style="text-align: center"><span style="font-family: Montserrat; font-size: 28pt; color: #1D4ED8">{{participant}}</span></p>
<p style="text-align: center">completed the course <em>{{course}}</em> on {{completedOn | date:"MMMM d, yyyy"}}.</p>
<div data-picture="qrcode" data-name="verifyUrl" data-width="120" data-height="120" data-align="center">{{verifyUrl | qrcode:"120x120"}}</div>
<p style="text-align: center">Jane Doe, Doe Consulting</p>
```

Data:

```json
{"participant": "John Doe", "course": "Writing templates", "completedOn": "2027-03-05",
 "verifyUrl": "https://example.com/verify/123"}
```
