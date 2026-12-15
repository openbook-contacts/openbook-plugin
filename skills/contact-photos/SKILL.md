---
name: contact-photos
description: "Change the contact photo on the person's own iPhones, iPads and Macs, the small picture in lists, search, Recents and Messages, for one contact or every contact in one call: Openbook's, the contact's own photo, nothing of Openbook's, or a photo of their own choosing with each contact's initials on top, and how a card's circle looks, its color, initials style, font, circle and the color outside it."
---

# Contact photos on phones

Use this when someone wants the small picture their phone shows for a contact changed, for one contact, a group or all of them: Openbook's put back, the contact's own photo, nothing of Openbook's, a photo of their own choosing, maybe with each contact's initials on top, or the look of the cards: their color, their initials, the circle or the color outside it.

The pictures that fill the screen, the contact poster with its QR code and the call poster, are set apart from the contact photo: `posters` says how.

## What a contact photo is

The contact photo is the small picture an iPhone, iPad or Mac shows for a contact in Contacts' list, search, Recents and Messages: a circle for a person, and a rounded square for a company or a group card. It never carries a QR code, which is on the contact poster on an iPhone or iPad with the latest iOS. iPads, Macs and older iPhones show no posters, so there a card shows its photo alone, and its share links are how it's shared.

- **What the person sets shows only on their own phones.** Anyone who sees a contact can set its contact photo, with no edit access, and nobody else sees it or is told.
- **On their phones,** what they set for a contact shows first; else, where that contact's person has a QR Card and they see their card, that person's own; else Openbook's: the contact's own photo where they see it, or their initials in the card's look.
- **The contact's own photo** is something else: a field of the contact, which `update_contact` and `add_contact` change for everyone who sees it, with edit access. `change_contact_photo` never touches it.

`contact_photo`, with one `contact` from `search_contacts`, says what its contact photo, contact poster and call poster are on their phones, who set each, the person, its own person with their QR Card, or Openbook, and what changes them. Where iOS shows cards of one name in Openbook's accounts as one contact, like a contact in Private Contacts and in a group, it also says which card's photo the phone shows. Say it back in its own words.

## Changing it, for the person alone

Confirm once, then one `change_contact_photo` call, for exactly one of: `contacts`, up to 5,000 contact IDs; `groups`, up to 100 group IDs, every contact of those groups the person sees on their phones; or `all_contacts: true`, every contact they see on their phones. Then exactly one of:

- `show: "openbook"`, Openbook's: the contact's own photo where they see it, or their initials in the card's look, with its QR code on its contact poster.
- `show: "their_photo"`, the contact's own photo, with no QR code anywhere on the card.
- `show: "from_your_phone"`, nothing of Openbook's, so the phone shows the photo the person gave them before Openbook, or their initials.
- A photo of the person's own choosing: `photo`, base64 or an https link, or several as `photos`, up to 20, spread across the contacts with `spread: "random"` or `spread: "in_order"`. `initials: true` draws each contact's initials over it. It shows on their phones in place of the rest until `show` picks another. Openbook finds faces itself; give `face` only with one photo, to point at one face among several. Any photo works; a square one at least 600 pixels across is sharpest.

A contact they uploaded to their Private Contacts keeps its QR code on its contact poster until they have their QR Card. Say only that taking it off comes with their QR Card, never a price.

It answers with how many contacts it set, the first 10 by name, how many `more`, and `skipped`, each left out with why: read that back, and don't fetch the rest. Their phones show it from their next sync. `keep_contact_photos` in `update_settings` keeps contacts' own photos on every card instead.

**“Use this photo as the background of all my contact photos, with their initials on top”** is one call: `change_contact_photo` with `all_contacts: true`, the photo and `initials: true`. Never list contacts first, never look at the photo to find a face, and never call once per contact.

## How the circle looks

Where a card has no photo, its circle shows the contact's initials in a style and font, on a circle in the card's color, White until it's picked; past the circle is the outside color, which iOS paints the screen behind an opened contact from. `contact_photo` says where each card's look comes from:

- **One of the person's groups:** the group's `color`, `style`, `font`, `circle` and `outside`, through `manage_groups` `update`, for people with How it looks, for everyone who sees the group's cards. Show `preview_qr_photo` with them first.
- **Several of the person's groups:** their Default ones, `default_color`, `default_style`, `default_font`, `default_circle` and `default_outside`, through `update_settings`, for them alone.
- **Their Private Contacts or a Missing Group:** their own card's, through `update_my_card`. Private Contacts wears it until the group gets a look of its own through `manage_groups`.
- **Someone with their QR Card:** that person's own contact photo, which only they change, unless the person set one for that contact.

`outside` takes a hex code like #1C1C1E, or null for the card's own color. Openbook steers a color iOS would show as gray a little off it, as it does the card's own color, and refuses colors phones couldn't scan, saying why.

## Their own card

`my_card` shows their own card and `update_my_card` changes it: its color, style, font, circle, `outside` and their photo, which is their own contact photo. `set_posters` with `my_card: true` sets their own posters (`posters`). All of it always shows on their own phones, and on other people's phones only while they have their QR Card, earned or upgraded to, which `my_card` says. Original photo (`original_photo`), their poster with no code, and Openbook on your poster off (`openbook_on_photo` false), no Openbook logo under the code, come with it too. Say what comes with their QR Card, never a price.
