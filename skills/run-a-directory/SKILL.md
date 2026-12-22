---
name: run-a-directory
description: "For owners: see a directory at a glance with directory_overview, add or remove owners, transfer ownership or step down, read the activity log, rename a directory or organization, move a group of the person's own into an organization, say where more room comes from without a price, and what an app watching Openbook hears about the directories they own."
---

# Run a directory

For owners. An owner holds every permission in every group of their organization's directories, sees every contact and Missing Group, and is in every group. Groups, field rules and access are `groups-and-access`.

## 1. Start with the overview

`directory_overview` with the `directory` from `my_access` shows one directory at a glance, changing nothing: who owns it; its room, how many people, phones, groups and contacts it has against what it can hold; each group with how many contacts and people it has and how many wait to join; what waits for an owner (people asking to join, invites nobody has used, adds of a number the directory already has, suggested changes); how many contacts sit in its Missing Group; how many are in Recently Deleted and how many of those go for good within 3 days; and how many reminders, events and notes its groups hold. Counts and names only. For each count, `read_with` names the tool that lists what it counts: call that one when the person wants the detail.

Say it in a few lines, leading with what needs them, then offer the next step:

- people waiting to join or adds waiting: `answer-requests`;
- the Missing Group or Recently Deleted: `tidy-contacts`;
- unused invites: `waiting_invites`, and `invite-people`.

## 2. Owners

- **Add or remove an owner:** `manage_owners` `add` or `remove` with the `organization` and the person's `user` ID, which `group_access` gives. The primary owner stays until they transfer ownership.
- **Transfer ownership:** `transfer_ownership` with the `organization` and `to`, the new primary owner's user ID, for the primary owner alone. They become an owner if they aren't one. Where the organization's plan has room for more owners, the person stays an owner; otherwise they stop being one and keep every group permission in every group, which the result's `stepped_down` says. Say which before confirming.
- **Step down:** `leave_organization` with the `organization`, for any owner but the primary owner, who transfers first. They keep any access they have to its groups; the rest of its directory leaves their phones at their next sync.

## 3. Names, history and moving a group

- `update_directory` renames a directory, whose name starts every one of its groups on phones, like “Riverside FC • Parents”; a directory has no other settings. `update_organization` renames the organization, which phones never show.
- `activity_log` with the `directory` reads its change history, oldest first, a page of `limit` changes at a time: each change to its contacts, groups, access, invites and requests, who made it, when and through which app. Pass the last `seq` read as `since` for only what's new; `more` says there's more. A note only its author sees stays out.
- `move_to_organization` moves one group of the person's own, from Personal, into a directory of an organization they own (`to`), with its contacts, reminders, events and notes, access, invites and settings; from then on the organization's owners run it and its limits apply. Settings the organization's plan doesn't have go back to how a group starts, and the result's `reset` names them. A contact also in another of their own groups stays there too, and By Request stays with them. No tool moves a group back, so confirm.

## 4. Room

When something is refused for room, or `directory_overview` shows a directory near what it can hold, say what's full and that more room comes from Plans and billing on Openbook's website, for whoever pays for the plan. Never a price or a checkout link, and never say what anything costs or doesn't. An import past the room is refused whole and says how many fit; `import_contacts` with `add_what_fits` adds those, once the person agrees.

## 5. What an app watching can hear

An app watching Openbook for an owner can hear these about the directories they own, each by its title here (`watch-openbook` names each event, says how to watch, and how to narrow each by `directory`, `group` or `what`):

- Part of watching Openbook for them, and told to them by email and the other ways they chose too: “A directory’s owners changed” (an owner `added`, `removed` or who `left`, or a new `primary_owner`), “A group is full” (`full`) and “A plan needs a look” (`lapsed`, `ending`, `ended` or `quote_waiting`). Never a price; nothing about a plan is done from a connected app.
- Only when the person asks for them by name: “Who’s in a group changed” (someone `joined`, `left` or was `taken_out` of a group), “A group’s settings changed” (a group `created`, `renamed`, `deleted`, `moved` or a setting changed; Openbook's team taking a group's page down or putting it back, and a group's news, reach owners by email too), “A directory changed” (a directory `created`, `renamed` or `deleted`, `group_creators`, or `organization_renamed`), “Many contacts were added” (at once, with a `count`: worth a look for duplicates), and once a day “Contacts in no group” and “Deleted contacts are about to go for good” (`tidy-contacts`).

## What not to do

- Never add or remove an owner, or transfer ownership, without the person's yes, naming who and what changes for them.
- Never quote a price, or say what anything costs or doesn't.
- Never tell an owner to leave a group: owners are in every group of their directory.
