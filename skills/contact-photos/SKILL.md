---
name: contact-photos
description: "Change what a contact's card shows as its photo on the person's iPhones, iPads and Macs, as Change contact photo on its card does: its QR code, the contact's own photo or nothing of Openbook's, which card's photo shows where the phone joins cards of one name, uploading a photo, and how a card's circle looks, its color, initials style, font, circle and the color outside it."
---

# Contact photos on phones

Use this when someone wants a contact's picture on their phone changed, a QR code taken off or put back, a photo uploaded for a contact, or the look of the cards changed: their color, their initials, the circle or the color outside it.

## What a card shows now

On an iPhone, iPad or Mac every contact's card is a circle, but for the QR Card of someone who has one, which is square. A circle shows the contact's photo where the person sees it, or their initials, with a small QR code and Openbook on a plate at its foot for a group the person can invite to. Start with `contact_photo`, with the `contact` from `search_contacts`, and say back what it shows in its own words:

- Its photos: where iOS shows cards of one name in Openbook's accounts as one contact, like a contact in Private Contacts and in a group, each card's photo, this contact's first, with its groups and accounts, and which one the phone shows now.
- What each shows: `qr_card`, the card with its QR code; `their_photo`, the contact's own photo with no code; or `no_photo`, nothing of Openbook's, so the phone shows the photo the person gave them before Openbook, or the contact's initials.
- Its choices, which `change_contact_photo` can put on it. A contact they uploaded to their Private Contacts is held: it keeps its QR code until they have their QR Card. Say only that taking it off comes with their QR Card, never a price.
- `can_upload`, whether they can upload a photo of the contact for everyone who sees it.
- Its look, below, and which tool changes it.

## Changing it, for the person alone

Confirm first, then `change_contact_photo` with the `contact` whose photo it's about and one of these:

- `show` `qr_card` or `their_photo`, only where its choices list it. Either becomes the photo the phone shows where it joins cards of one name, and puts back any other card's photo that `from_your_phone` took off.
- `show` `from_your_phone`: every photo of Openbook's comes off the cards joined with it, refused while one of them is held.
- `photo`, a photo of the contact as base64 or an https link, which becomes the contact's photo for everyone who sees it, as `update_contact` would, so it takes edit access. Say that before uploading.

It answers as `contact_photo` does, and their phones show it at their next sync. `keep_contact_photos` in `update_settings` keeps contacts' own photos on every card instead; a contact they uploaded still keeps its code.

## How the circle looks

Where a card has no photo, its circle shows the contact's initials in a style and font, on a circle in the card's color, White until it's picked; past the circle is the outside color, which iOS paints the screen behind an opened contact from. `contact_photo` says where each card's look comes from:

- **One of the person's groups:** the group's `color`, `style`, `font`, `circle` and `outside`, through `manage_groups` `update`, for people with How it looks, for everyone who sees the group's cards. Show `preview_qr_photo` with them first.
- **Several of the person's groups:** their Default ones, `default_color`, `default_style`, `default_font`, `default_circle` and `default_outside`, through `update_settings`, for them alone.
- **Their Private Contacts or a Missing Group:** their own card's, through `update_my_card`. Private Contacts wears it until the group gets a look of its own through `manage_groups`.
- **A QR Card:** square and its person's own, with no circle or outside to change.

`outside` takes a hex code like #1C1C1E, or null for the card's own color. Openbook steers a color iOS would show as gray a little off it, as it does the card's own color, and refuses colors phones couldn't scan, saying why.

## Their own card

`my_card` shows their own card and `update_my_card` changes it: its color, style, font, circle, `outside` and their photo. Their own photo shows to anyone else only with their QR Card, which makes their card square, and `original_photo` and `openbook_on_photo` false come with it too. Say what comes with their QR Card, never a price.
