---
name: groups-and-access
description: "Run groups in Openbook: create, rename and delete groups, set what everyone in a group sees (Visible, Request required or Hidden), give people access and group permissions, choose who can invite, set a group's logo, see the activity log, and move a group of the person's own into an organization."
---

# Groups and access

Each part takes its own permission, and owners hold them all. `my_access` says what the person holds in each group.

## Groups

- **Create:** `manage_groups` `create` with the `directory`, a `name` for who's in it, and `rules`. It takes Create groups in that directory; whoever creates a group gets every permission on it. A new group shows only Notes until its rules are set.
- **Its description:** `description`, up to 200 characters on what the group is for, in the person's words, on `create` or `update`. It shows as the Notes of the group's own card on phones, and on its page on the web where it has one. Ask for one in passing when someone makes a group; it's optional.
- **Its poster, from the description:** a group made with a `description` gets its poster and contact photo made by Openbook, for everyone in it, unless the call says `make_poster: false`. Ask first what it should show, with the questions `poster_options` gives, and pass the answers as `poster_steer`; `posters` says how.
- **How it looks** and **What people see:** `manage_groups` `update` with `name` and the group's logo (How it looks, below), and `rules`, `delivery` (`synced` to phones, or `lookup`, found only in this app) and `peer_grants_allowed` (whether people who see a field can say yes to a request for it), which take What people see.
- **Edits on phones:** whoever can edit a contact edits it in their phone's Contacts too, on an iPhone, iPad, Mac or Android, its card's last switch reading ON • Allow edits on device and the card carrying Edit info; for anyone else it reads OFF, and their changes aren't saved. A phone never changes a contact's company, job title or photo, which hold its groups and code there and change in Edit info, and an iPhone, iPad or Mac never deletes a contact or takes one out of a group, since Contacts' own Merge does both by itself: those go on the contacts page or here. What a phone's change didn't save is kept in the contact's history, undone, and the person gets an email saying what wasn't saved and why. A contact added on a phone is still added. Edit access is all that decides it.
- **Field rules:** keyed by a field's kind, like `phone`, `email` or `note`, or by its kind and one label, like mobile numbers alone, as the tools' descriptions show, each `visible`, `request` or `hidden`. When a change closes a field, the result's `still_see` names who still sees it more openly, through their own overrides or another group, since the most open rule wins. Tell the person.
- **Who's in:** `manage_groups` `add_contacts` and `remove_contacts`. Removing never deletes: a contact out of every group waits in its directory's Missing Group.
- **Delete the group:** `manage_groups` `delete` removes the group with its access and invites, and deletes none of its contacts. A directory's last group can't be deleted.

## Access

- **Who has access:** `group_access` with the `group` shows each person with access, their user ID and what they can do there, for people with Give access. Use it to find someone before changing their access.
- `manage_access` `give`, `change` or `remove`, per person per group: everyone with access views the group, and `access` adds `add`, `edit` and `delete`, and the group permissions `give_access` (Give access), `whos_in` (Who's in), `join_and_find` (Who can join and find it), `what_people_see` (What people see), `how_it_looks` (How it looks), `share_with_group` (Share with the group), `reminders` (Reminders), `calendar` (Calendar), `group_notes` (Notes), `change_history` (Change history) and `delete_group` (Delete the group). Everyone who sees a group reads its reminders, events and notes; Reminders, Calendar and Notes let someone add, change and delete them, with `manage_group_reminders`, `manage_group_events` and `manage_group_notes`. A key left out is off when giving and stays as it is when changing. It takes Give access, and nobody gives more than they hold.
- `overrides` are field rules for one person in one group, replacing the group's rule for them; only owners open a field the group hides.
- With `directory` and `create_groups`, owners let someone create groups there.

## Inviting and joining

`manage_groups` `update`, with Who can join and find it: `anyone_can_invite` (everyone with access can invite), `auto_approve` (people asking to join get in without waiting) and `add_from_links` (people who join from an invite link or the QR code are added to the group as contacts too). Some of these take a plan to turn off.

## The QR photo and the logo

Each group's cards on iPhones carry its QR code, the code of the person's invite link that others scan to ask to join, in one look every group shares: on the group card's photo, and on each contact's card on its contact poster, the picture that fills a contact's screen behind the name on an iPhone with the latest iOS, never on the contact photo. No group has a color or a look of its own: a group card shows its name's initials on Aurora, and each contact's card wears its own look, which `contact-photos` says how to change, for the person's own phones alone.

With a plan, people with How it looks set the group's **logo**, which fills its group card while the plan lasts: `manage_groups` `update` with `logo`, a PNG or JPEG as base64 or an https link, or `remove_logo: true` to take it off. Where its directory has no plan, say a logo takes one, never a price.

`qr_on_cards: false`, which takes a plan, leaves the code off its contacts' posters, and `words_on_photos: false`, Openbook on posters, which takes a plan too, leaves Openbook's logo off them.

## Owners

- `manage_owners` adds or removes owners; `transfer_ownership` hands over the organization; `leave_organization` steps down.
- `update_directory` renames a directory, whose name starts every one of its groups on phones; `update_organization` renames the organization, which phones never show.
- `activity_log` shows who changed what, through which app.
- `move_to_organization` moves a group of the person's own, from Personal, into an organization they own, with its contacts, access and invites; it can't move back, so confirm.

Hide from search, `qr_on_cards: false` and growing past the free plan's 25 users, 5 groups or 1,000 contacts take a plan: say so and point to Openbook's website, never a price.
