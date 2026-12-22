---
name: my-qr-card
description: "The person's own card in Openbook, My Card: see and fill in what's on it and who sees each detail, change its color, initials, circle and photo, what a scan of its code offers and its link, change their name, add the shortcut that puts their code on an iPhone's My Card, and explain Founding Member, Silver and Gold, which nobody picks."
---

# My Card

Use this when the person asks about their own card: what others see of them, their photo, its color, their name, or what Founding Member, Silver or Gold are. Other people's cards on their phones are `contact-photos`; their own posters are `posters` (`set_posters` with `my_card: true`).

## 1. Read it first

`my_card` shows the card as it stands: each detail they filled in (job title, company, more numbers and emails, addresses, websites, birthday, profiles, a note) with its `id`, its label and who sees it, `everyone` who has their card or only `shared`, the people they share their contact with; `photo_to`, who sees their photo; its `color` and `color_picked`; `style`, `circle` and the rest of its look; `qr_card`, whether they have Contact Posters (`earned`, `upgraded` or `none`); `founding_member` or `metal`; `groups` with `on_card`; `link`, which its QR code opens; and `page`, My Card on the web.

**What others see depends on Contact Posters.** With them, each detail and their photo show live on the cards other people have of them, at their phones' next sync (`details_shown_to_others`, `photo_shown`). Without them, their details show only on their own card, others' cards of them show what each directory has, and their photo is kept for their own previews. Say what comes with Contact Posters, never a price.

## 2. Change it

Gather what they want, confirm what goes on it and who sees each, then one `update_my_card` call. Everything is checked first, and a refusal changes nothing.

- **Details:** `add` (each with a `type`, `label`, `value` and `to`), `change` by `id`, `remove` by `id`. Numbers, emails, addresses and a birthday start as `shared`, the rest `everyone`. Their own mobile number and primary email are already on it, never a detail.
- **Photo:** `photo`, a JPEG or PNG as base64 or an https link, or null for their initials; `photo_face` says where the face is, so the circle centers it. `photo_to` sets who sees it.
- **Its look:** `color`, a hex code, the one color they pick, refused where it would pass for Silver or Gold or where phones couldn't scan the card; with no photo, the initials' `style`, `font`, `font_weight`, `italic` and `letter_spacing`, and the `circle` behind them (Aurora until they pick another); `outside`, the color past the circle on iPhones, iPads and Macs. Null puts each back.
- **With Contact Posters only:** `original_photo`, their photo on their poster with no code, and `openbook_on_photo` false, no Openbook logo under the code. A refusal says why.
- **What a scan offers:** `groups`, each with `on_card`, whether a scan of their code can request to join it; `contact_on_card_codes`, whether a scan of a contact's card on their phone, or of their Private Contacts' code, can request their contact too.
- **A new link:** `new_link: true` makes a new link and code. The old ones stop working at once for everyone they gave them to, while contacts already saved stay saved: confirm that plainly first.

## 3. Their name

`change_name` with `name` changes the name people see on their requests, invites and notes, and on copies of their own contact they shared. A new mobile number or email is Manage Account's alone (`account_page` in `my_access`), with a code to each: send them there, and never ask for a code in chat.

## 4. Their code on an iPhone's My Card

`my_card_shortcut` gives Add My Card to Openbook, an Apple shortcut (`shortcut_url`, with `steps`). Run on their iPhone, it opens the contact picker; they pick their own My Card, and a page in Safari puts it in Openbook • My Contact, where iOS links it to My Card, which then shows their card's code. Openbook sees only the one contact picked, kept 30 minutes without its photo.

## 5. Founding Member, Silver and Gold

Nobody picks these, and nobody buys them. **Silver** and **Gold** come to an owner's own card once 10 or 50 people join a directory they own; **Founding Member**, in Black Gold, comes from an email group (`founding-member`). Each wears its metal in place of the color and initials' look they picked, and always shows once it's theirs. Never promise one.

An app watching Openbook for them hears “Your card changed” when their card becomes one (`what` `founding_member`, `silver` or `gold`), with a `link` to their card; nothing needs doing. Openbook also tells them itself, by email and the other ways they chose. It's part of watching Openbook for them (`watch-openbook`).

## What not to do

- Never put a detail on their card, or change who sees one, without their yes.
- Never quote a price for Contact Posters, or say what anything on it costs or doesn't.
- Never say QR Card, the old name of Contact Posters, and never call one poster or photo Contact Posters: that names what a person earns or upgrades to.
