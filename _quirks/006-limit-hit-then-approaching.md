---
number: 6
pinned: true
title: "\"You've hit your usage limit\" — followed by: \"Approaching rate limits\""
tagline: "In OpenAI's terminal agent, a red line says you've hit your usage limit. Directly beneath it, a prompt warns that you're approaching your rate limits and suggests a cheaper model. The warning arrives after the event it was meant to warn about."
quirk_line: "The warning arrives after the thing it warns about."
vendor: "OpenAI"
---

In red: **"You've hit your usage limit."** Upgrade, buy credits, or try again at 5:14 AM.

Directly beneath it, a menu: **"Approaching rate limits."** *Switch to a cheaper model for lower
credit usage?*

![A terminal session: "You've hit your usage limit" in red, and directly below it a prompt titled "Approaching rate limits" offering to switch to a cheaper model, keep the current model, or keep it and never show the reminder again](/images/quirks/006-limit-hit-then-approaching.jpg)

The order is backwards. *Approaching* is a warning: it exists so you can act before the limit. Shown
after you've hit the limit, it's a smoke alarm going off once the house has burned down, with an
offer of a cheaper match.

## The remedy offered isn't one

The suggestion is to switch to a smaller model "for lower credit usage". That was useful advice an
hour earlier, when there were credits left to use less of. At this point the limit has already been
reached. The prompt doesn't say whether switching would let you carry on, or would just mean
spending less of nothing.

And the third option is the best line on the screen: **"Keep current model (never show again)"** —
*hide future rate limit reminders*. You can switch off the warning permanently, from the moment it
proved it arrives too late to help.

## Why it's here

Two parts of the product, each correct on its own terms. The limit checker knows you've hit the
limit. The reminder knows you've been close to it. Nobody made the reminder check whether the limit
had already gone, so it fires on schedule, one step behind reality, onto the same screen.
