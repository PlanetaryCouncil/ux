---
number: 6
title: "Fill this in if it's different. It isn't. \"This field is required.\""
tagline: "Stripe asks for your business name only \"if it's different from the legal name\". It's the same, so you leave it blank, as instructed. Red error: this field is required."
quirk_line: "The hint says \"only if\". The error says \"always\"."
vendor: "Stripe"
---

Setting up a Stripe account, you reach a field called **Business name**. The hint underneath
says what it's for: *"The operating name of your company, if it's different from the legal
name."*

Yours isn't different. So you do what the sentence tells you and leave it empty.

![Stripe's "Business name" field, left empty. The hint above it reads "The operating name of your company, if it's different from the legal name." The error below it reads "This field is required."](/images/quirks/006-stripe-business-name-required.png)

*"This field is required."*

The hint and the error are one text box apart, and they can't both be true. If the field is
required, the "if" is wrong. If the "if" is right, the error is wrong. The person who followed
the instructions is the one who gets the red text.

## Same screen, second one

The same screen also insisted on a **VAT number**. Plenty of legitimate businesses don't have
one. In the UK, for example, registration only becomes compulsory once
[taxable turnover passes £90,000](https://www.gov.uk/how-vat-works/vat-thresholds); below that
it's generally a choice. A form that demands the number without an *"I'm not VAT registered"*
option is asking some of its users for something that doesn't exist.

*(The VAT field is as reported by the person filling in the form; it isn't in the screenshot.
Stripe's requirements vary by country and business type, so yours may look different.)*

## The fix

- **Business name:** accept the blank and use the legal name. Or pre-fill the legal name and let
  people edit it. Or, at the very least, change the hint: *"The name you trade under. If it's the
  same as your legal name, enter that again."*
- **VAT number:** add a *"Not VAT registered"* checkbox.

## Why it's here

Stripe is a company people cite when they want an example of good design. That's what makes this
worth logging: the hint is clear and the error is clear, and nobody read them together. Filling
in the form once, with a business whose two names match, would have caught it.
