---
name: notifications
description: "Choose how Openbook reaches the person and see what's waiting: for requests to them, answers and group news, which ways each comes (a connected app, reminders, notifications, texts, banners in Contacts) and when its email does; whether a connected app goes first; the weekly What you missed email; one group's news; putting a request off for a day; banners on each iPhone, iPad or Mac; and which app is watching Openbook for them."
---

# How Openbook reaches you

Every setting here is the person's own. Read it with `my_access` and change it with `update_settings`, each field given and the rest left as they are. Say what will change in plain words and confirm before changing any. Openbook's website has the same choices on Manage Account, so nothing here needs a page.

## What comes, and in what order

One thing to hear about is one notice, however many ways it goes. There are three kinds, each with its own choices in `reach`:

- `requests`, Requests to you: someone asking for a contact's number or email, looking for someone through them, suggesting a change, or waiting for their approval.
- `answers`, Answers: someone sharing what they asked for, or saying no.
- `groups`, Group news: a group shared with them, a group that's full, a plan or a payment to join, and their Contact Posters.

A notice climbs in this order, and stops as soon as the person opens it or it's answered:

1. **Email**, every time, at once, where everyone starts. It has no off: when nothing else could reach someone, the email still goes.
2. **A connected app watching Openbook for them**, at once. While one watches, their phones wait a while so the app can handle it and tell them itself.
3. **Phones:** a reminder in their Openbook list in Reminders, a notification, and a text if they turned texts on. Group news goes to phones only when there's something to do, like a payment to finish.
4. **Banners in Contacts:** something still waiting after a day shows at the top of Contacts on their iPhone, iPad or Mac, naming nobody in the list.
5. **One follow-up** two days on for a request still waiting, by email and to the app alone, never the phones again.

Openbook's team sets each wait. The person picks the ways.

## Each kind's ways and its email

`update_settings` `reach` with one or more kinds, each taking:

- `ways`, every way it comes, all of them each time: `apps`, `reminders`, `notifications`, `text` and `banners`. A way left out is off for that kind. `text` only works once they turned texts on (`texts`, below).
- `email`, when its email comes: `always`, at once and every time; `unseen`, only once they haven't seen it for a while; `digest`, once a day with everything new.

Read `reach` from `my_access` first and send back every way they keep, since `ways` replaces the list. Turning `apps` off for every kind also ends what their apps watch Openbook for.

Good answers to common asks:

- “Fewer emails”: `email: "unseen"` for `answers` and `groups`, or `digest` for a kind they'd rather read once a day. Suggest keeping `requests` on `always`, since someone is waiting on them.
- “Nothing on my phone for group news”: `groups` with `ways` left to `apps` alone.
- “Stop the banner in Contacts”: take `banners` out of that kind's `ways`, or turn banners off on one device (below).

## Let a connected app go first

`reach` `agent_first`: true, where everyone starts, has their phones wait while an app watching Openbook takes a notice; false sends their phones at the same time. It changes nothing while no app watches.

## Catching up here

Nothing arrives here by itself, so check when the person opens a conversation about Openbook: `my_setup` for what's left to set up, `my_access` for what's waiting (below), `whats_new` for what happened and `my_agenda` for what's on, and the answer-requests skill goes through what waits. `watching` lists any other app that watches Openbook for them (the watch-openbook skill).

## What's waiting

`my_access` carries `waiting` when there's something: how many `requests` and `approvals` wait on them, how many answers they haven't seen (`answers_unseen`), and `since`, the oldest's day. The first Openbook result of a conversation carries it too. Mention it once, in a sentence, and offer to go through it with the answer-requests skill. Reading it marks nothing as seen.

## What you missed

`reach` `what_you_missed`: true, where everyone starts, sends one email a week, only when something is still open or unseen: what waits with how long it has waited, then the answers and news they haven't seen. False turns it off. A kind whose email comes `unseen` or `digest` is left out of it, and someone on `digest` for every kind gets none, since their daily email carries the same.

## One group's news

`update_settings` `group_reminders_events` with the `group` and `news: false` quiets Group news about that one group. A payment to finish or room that opened in it still reaches them, and requests to them and answers are never quieted by it. `news: true` puts it back, and `my_access` says `news` on every group. The same entry holds how that group's reminders and events reach them: `on_phones`, `in_apps`, `alert_before_events`, `day_before_alert`, `morning_email` and `change_notices`.

## Put a request off

`review_requests` with `action: "snooze"`, the `request` and `hours` (1 to 72, a day if left out) puts one request off: it leaves their phones and the top of Contacts now and comes back to their phones when the time is up. The request stays waiting and can be answered any time, and the person who asked is told nothing. `waiting_requests` says `snoozed_until` on one that's put off. Offer it when the person says “not now” or “remind me tomorrow”, never by yourself.

## Banners on one device

`my_devices` says, for each iPhone, iPad or Mac, `banners_in_contacts`, its switch, and `banner`, the banner at the top of its Contacts now. Its words name nobody, so say what's waiting from `waiting_requests`. `update_device` turns the switch on or off for one device. The person takes one banner down with Dismiss on its card, and it comes back only when something new is waiting.

## Texts

`update_settings` `texts: true` only when the person asks for texts themselves, after telling them that how often varies, that message and data rates may apply, and that they can reply STOP to stop and HELP for help. Texts wait out the night, 10 pm to 8 am where Openbook knows their time zone. `texts: false` turns them off.

## When an email can't arrive

If `my_access` says `email_bounced` or `email_marked_spam`, Openbook stopped emailing their address and reaches them the other ways at once. Give them `emails_page`, where they confirm a new address, which starts the emails again.

## Birthdays and each group's day

Birthdays have their own ways, group by group, in `update_settings` `birthdays`, and `upcoming_birthdays` lists the ones coming (the birthdays skill); a group's morning email of its events and reminders is `morning_email` in `group_reminders_events` (the group-reminders skill).

## What not to do

- Never turn a way on that the person didn't ask for, and never turn texts on for them.
- Never say a price. None of these settings costs anything.
- Never tell the person who else was or wasn't told about something.
