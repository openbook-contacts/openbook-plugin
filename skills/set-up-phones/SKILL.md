---
name: set-up-phones
description: "Put Openbook on the person's iPhone, iPad, Mac or Android phone with its setup link, list and remove their devices, choose which groups show in Contacts or only in search, and work out why a group or contact isn't on their phone."
---

# Openbook on phones

## Adding a device

1. `add_to_device` with `platform`: `iphone` (also for an iPad), `mac` or `android`. It returns the setup steps' link for that platform, which asks them to sign in on that device first, so it only ever adds a device to their own account.
2. Give the link as a link to open on that device itself.
   - iPhone or iPad: open it in Safari, sign in, tap to download the profile, then in Settings tap Profile Downloaded and Install. Their groups appear in Contacts, under Lists, in four accounts (below).
   - Mac: open it in Safari, sign in and install the profile from System Settings. The profile it downloads signs in as them, so it's never for sending, and it can go in the Trash once installed.
   - Android: open it on the phone, sign in and tap Android under Add a phone or Mac.
3. Each device signs in as them, so a Mac's profile file is never for sending to anyone else.

## Where groups show on an iPhone, iPad or Mac

One profile adds four accounts, each listed under Lists in Contacts:

- **Openbook • Groups**: every group they're in, whoever owns it: an organization's, like “Riverside FC • Parents”, their own by its name alone, like “Book Club”, and one someone else made, like “Maya’s Private Contacts”; each organization's Missing Group, for its owners, and their own; any group they asked to join and are waiting on; and the Openbook card.
- **Openbook • By Request**: contacts other people shared with them, and the ones they requested from a scan that still wait, as cards with no groups. It's there even while it's empty.
- **Openbook • Private Contacts**: everything they added with Find people through contacts, once they show it, as cards with no groups, and always the card Phone and Messages show for its number.
- **Openbook • My Contact**: one group, My Contact, with their own card alone. On an iPhone they tap their name at the top of Contacts, then Add to List and “My Contact”, and My Card wears their card; `my_card_shortcut` gives a shortcut that does it.

Each contact's card there is a person, named as the contact is, with its groups as its company, each by its name alone, like “Coaches, Parents”, and a group's directory too, like “Riverside FC • Parents”, only where another of their directories has a group of that name. Its photo is the contact's photo, or their initials, with no QR code; for people who can invite to the group, an iPhone with the latest iOS shows a small QR code on the card's poster, the full-screen picture behind the name. Contacts links a card to a contact of the same name in another account, like iCloud, so that person shows once.

The same profile adds an Openbook account in Notes, which holds no email: a folder for each group they show in Contacts that has a group note, or where they hold Notes (the group-notes skill). A device set up before it has no such account until Openbook is installed again from their Devices page.

A phone or Mac whose profile is from before these four accounts shows only a group in each account, which says to reinstall from the Devices page on Openbook's website: `my_devices` marks it `needs_reinstall`, and the user opens their Devices page on that device and taps Reinstall, which puts the four accounts in place of what's there. Android shows every group in one list of labels.

## Seeing and removing devices

`my_devices` lists their phones, iPads and Macs, when each last synced, and for an iPhone, iPad or Mac whether it `needs_reinstall` (above). `remove_device` takes Openbook off one: its Openbook contacts leave it at its next sync, and the browser it was set up in is signed out of Openbook's pages.

## Which groups show

Each person picks, per group, with `update_settings` `groups` (each a `group` ID from `my_access` and `shown`):

- `in_contacts`: the group and its contacts' cards, shown as “Riverside FC • Parents”, or for a group of a person's own by its name alone, “Book Club”.
- `only_in_search`: off their phones; on an iPhone or iPad, searching in Contacts still finds its contacts.
- Their own groups in Personal take the same two. Each group of their own they create starts in Contacts, and Private Contacts starts only in search; `personal_groups` shows them all or keeps them all only in search at once. By Request takes neither: what people shared with them always shows, in Openbook • By Request on an iPhone, iPad or Mac.

Other settings: `groups_on_cards`, whether cards show a contact's groups as its company, like “Riverside FC • Coaches” on an iPhone, iPad or Mac or “Acme Corp • Coaches” on Android (on by default; false leaves the contact's own company), and `keep_contact_photos`, contacts' own photos on cards instead of a group's QR code.

## When something's missing

- A group isn't there: check its `shown` in `my_access`; Private Contacts starts hidden, and a group of their own may have been hidden; a lookup-only group never shows on phones. On an iPhone, look under Openbook • Groups.
- A contact isn't there: they see contacts only through groups that show on phones; `search_contacts` finds them in the app either way.
- Changes reach phones at their next sync; `my_devices` says when each last synced.
