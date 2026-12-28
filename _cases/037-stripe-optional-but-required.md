---
number: 37
micro: true
micro_line: "≈0.13 lifetimes / year, plus the stress"
title: "Stripe: \"if it's different\". It isn't. \"This field is required.\""
tagline: "Follow the hint and you get a red error. Then a \"Past due\" badge over a VAT ID you may not have, with a warning about disruptions. This is the account you get paid through. That isn't confusing, it's frightening."
difficulty: easy
platforms: [Web]
facts:
  - label: "Businesses on Stripe, directly or via platforms"
    value: "5 million+"
    source: "Stripe annual letter, 2025"
    url: "https://stripe.com/newsroom/news/stripe-2025-update"
  - label: "Volume processed in 2025"
    value: "$1.9 trillion"
    source: "Stripe annual letter, 2025"
    url: "https://stripe.com/newsroom/news/stripe-2025-update"
  - label: "Turnover at which UK VAT registration becomes compulsory"
    value: "£90,000"
    source: "GOV.UK"
    url: "https://www.gov.uk/how-vat-works/vat-thresholds"
  - label: "Global life expectancy"
    value: "73 years"
    source: "World Bank, 2023"
    url: "https://data.worldbank.org/indicator/SP.DYN.LE00.IN"
assumptions:
  - label: "Businesses that hit a contradictory or unanswerable field in a year"
    low: "1%"
    headline: "5%"
    high: "15%"
    note: "A guess. We have a sample of one."
  - label: "Time lost each"
    low: "5 min"
    headline: "20 min"
    high: "2 h"
    note: "Rereading, searching the help pages, writing to support. Time spent worrying is not counted."
owner: "Stripe (Dashboard, account onboarding and verification)"
channel: "support.stripe.com/contact"
---

Stripe asks for a **Business name**. The hint says what it's for: *"The operating name of your
company, if it's different from the legal name."*

Mine isn't different. So I did what the sentence says and left it empty.

![Stripe's "Business name" field, left empty. The hint above it reads "The operating name of your company, if it's different from the legal name." The error below it reads "This field is required."](/images/037-stripe-business-name-required.png)

*"This field is required."* The hint and the error are one text box apart, and they can't both be
true. The person who followed the instructions is the one who gets the red text.

## Then it asks for a number I don't have to have

![Stripe's Account status page. "Update your business information" carries a red "Past due" badge. The text reads "We're missing information about your business. Provide some additional business information to avoid disruptions to capabilities." Below it: "Business VAT ID — Missing", and a Start button.](/images/037-stripe-vat-past-due.png)

**Business VAT ID: Missing. Past due.**

I'm not required to have a VAT number. Many legitimate businesses aren't: in the UK, for example,
registration generally becomes compulsory only above £90,000 of taxable turnover. But nothing on
this page says *"not VAT registered? Tell us here."* It says *missing*, as if I'd forgotten it,
and *past due*, as if I were late.

## This is stressful

I'm stressed out by this. I'm worried they will cut me off and I will lose the ability to accept
payments. The error message itself is what causes the stress.

It isn't only on that settings page, either. There's an orange banner across the top of the
dashboard:

![An orange banner across the top of the Stripe dashboard: "Action required. We need some information for your account. Provide it to keep capabilities enabled."](/images/037-stripe-action-required-banner.png)

*"Action required. Provide it to keep capabilities enabled."* In other words: or we switch
something off. It doesn't say what information, which capabilities, or by when.

The status page is no clearer: *"to avoid disruptions to capabilities."* Which capabilities? Disrupted how?
By what date? The page doesn't say, so I have to imagine it, and what I imagine is my income
stopping. It isn't a silly fear either. Stripe's own help pages say
[payouts may be paused](https://support.stripe.com/express/questions/what-does-it-mean-that-my-payouts-are-paused-or-my-payments-are-blocked)
when required information is missing.

So one form tells me off for following its instructions, and one page threatens me over a number
I may not be able to give. Being confused is annoying. Being confused about whether you'll still
get paid is something else.

## Not a quirk. Bad usability.

This was first filed here under *Quirks*, the section for small absurdities. That was the wrong
place. A quirk makes you smile. This makes you worry about your business.

And this is Stripe: a big company, in business for many years, moving $1.9 trillion a year, and
often held up as the example of good design. From them, it's bizarre.

I am a data sample of one. But here is what it does to that one: it reduces my trust in the
entire company. If they get this wrong, on a screen where a business is told it's past due, what
else is wrong where I can't see it? It comes across as if they just do not care. Maybe they do.
The screen doesn't show it.

## The math

<p class="equation">5M businesses <span class="op">×</span> 5% <span class="op">×</span> 20 min <span class="eq">=</span> <span class="out">~0.13 lifetimes / year</span></p>

Small, because this counts minutes. It doesn't count the stress, or the trust, and those are
the real cost here.

## The fix

1. **Business name:** accept the blank and use the legal name. Or pre-fill it. Or change the hint:
   *"The name you trade under. If it's the same as your legal name, enter that again."*
2. **VAT ID:** add *"I'm not VAT registered"* as an answer, visible before you press Start.
3. **The warning:** say what will happen, to what, and when. *"Payments keep working. Payouts
   pause on 14 January unless you answer this."* If nothing is about to be switched off, say that
   instead.

<div class="todo" markdown="1">
**What we know and don't.** All three screenshots are from one real account, December 2026. Stripe's
requirements vary by country and business type, so yours may look different. We haven't confirmed
whether a "not registered" option appears later in the VAT flow. If it does, the status page
should say so. The dates in the example wording above are made up.
</div>

## Difficulty to fix: easy

> I followed the instructions and got an error. Then I was told I'm late with a number I don't
> have to have. All I want to know is whether I'll still get paid.
