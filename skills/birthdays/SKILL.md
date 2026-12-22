---
name: birthdays
description: "Birthdays in Openbook: whose are coming up, how each group's birthdays reach the person (on cards, in a calendar, by email, in ChatGPT, Claude or Grok), the birthday calendar's link for other calendar apps, and keeping their own birthday out. Use for anything about birthdays."
---

# Birthdays

## Whose are coming up

`upcoming_birthdays` lists the people the person sees in their groups, soonest first, from today through `days` from now (14 unless set, 0 for today alone), each with when, how many days away and its groups; `group` keeps to one, and `limit` and `cursor` page through. It looks across every group, whichever ways they chose. A birthday comes from the contact as they see it, or else from everyone on Openbook by its mobile number, only for a number they have: the month and day, never the year. Openbook sends nothing to anyone.

## How they reach the person, group by group

`update_settings` `birthdays`, each a `group` from `my_access` and its `ways`, every way at once in place of the ones it had:

- `cards`: on the contacts' cards on their phones, so the iPhone's own Birthdays calendar shows them;
- `calendar`: in Openbook's birthday calendar (below);
- `email`: by email;
- `apps`: in ChatGPT, Claude or Grok.

Their own Private Contacts starts on cards, in the calendar and in apps, and every other group off. `my_access` shows each group's. Confirm before changing.

## In another calendar app

`birthday_calendar_link` gives the link to their birthday calendar: every birthday from the groups with `calendar` on, one yearly event each with a reminder that morning. `calendar_link` opens it in Calendar on an iPhone, iPad or Mac, and `link` is for Google Calendar, Outlook or any other. Anyone with it sees those birthdays, so give it only to the person. `new_birthday_calendar_link` makes a new one and stops the old one everywhere, after a yes.

## Share your birthday

`update_settings` `share_my_birthday` false keeps theirs out: nobody who has their number gets it from Openbook. True shares its month and day again, never the year. Their own birthday is filled in on My Card (`update_my_card`).

## On the day

Nothing arrives here by itself, so `upcoming_birthdays` with `days` 0, or `my_agenda`, says whose is today when a conversation opens. An app like ChatGPT can watch for birthdays on the day (the watch-openbook skill).

## What not to do

- Never send anyone a message for a birthday unless the person asks and writes or approves it.
- Never say a birthday's year, or a birthday the person doesn't see.
