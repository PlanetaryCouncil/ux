---
number: 5
title: "17% of your weekly limit used — you've used 57% of your weekly limit"
tagline: "Claude's Settings page says 17% of the weekly limit is gone. The banner under the chat, on screen at the same moment, says 57%. Same account, same week, same window."
quirk_line: "17% in Settings. 57% in the banner. Visible together."
vendor: "Anthropic"
---

Open Settings → Usage: **"17% of your weekly limit used."** A tidy bar, a breakdown (Claude Code
15%, Chats 2%), the day of the week marked: day 5 of 7.

Look below the dialog, at the banner above the reply box: **"You've used 57% of your weekly
limit"**, with a *Get more usage* button beside it.

![Claude's Usage settings showing "17% of your weekly limit used", above a chat banner reading "You've used 57% of your weekly limit"](/images/quirks/005-claude-usage-17-vs-57.webp)

Both numbers are on screen together, and both claim to be the same number.

## The arithmetic doesn't help

A holiday promotion is running — the page carries **2x** badges and a note that usage goes *"2x as
far"* until 3 January — so the obvious suspect is one view counting the doubled allowance and the
other the normal one. But that doesn't reconcile them either: 17% doubled is 34%, and 57% halved is
28.5%. Neither number becomes the other under the one transformation the screen itself advertises.

So the user is left with three readings and no way to choose: the limit is mostly unused, more than
half gone, or something else that neither figure states. The one of the two that comes with a
**Get more usage** button is the larger one.

## Why it's here

Quirk 003 was Anthropic's update banner saying a model *works best with* the new app while the
model picker showed it unusable. This is the same structure: two components, each with their own
idea of a fact, meeting on one screen — and the person reading it is the only one who notices.

It's also the most fitting entry on this site: a contradiction about quota, in the product used to
write every page here. Even the AI that helps build the catalogue of UX failures ships one.
