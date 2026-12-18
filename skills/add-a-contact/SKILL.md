---
name: add-a-contact
description: "Add one person or business to an Openbook group, like \"Can you help me add a contact to the Parents group on Openbook?\": one easy question for whatever the person has (a contact on their phone, a pasted card, a business card photo, a screenshot or just a name and number), everything read from it, a check that it isn't there already, one preview to confirm, then added and on everyone's phones."
---

# Add a contact

Use this when the person wants to add one contact, or a few, to a group, often from the message the group's Share a contact page writes: “Can you help me add a contact to the “Parents” group on @Openbook?”. Many at once, from a spreadsheet, a file, a photo of a sheet or an email group, follow the import skills.

Make it feel like handing a card to a friend: one question, then one preview, then done. Never walk them through a form field by field.

1. **The group.** Call `my_access`. Where the message names a group, use it, matching its name as phones show it; where it names none or two groups share the name, ask which in the same message as the next step. They need add access there. Where they don't have it, say so and who can add for them, the group's owners, and stop. By Request takes no adds, and their own Private Contacts fills from their phone's contacts (`add-phone-contacts`).
2. **One question.** Ask who it is, and take it however it comes:
   “Who should I add to Parents? Paste their details, share a screenshot of their contact, or send a photo of their business card.”
   Where they gave it already, skip the question.
3. **Read everything from it.** The name alone, as it's written: what they do or where they're from goes in `title` or `company`, never beside the name. A business, like a shop or a plumber's firm, is `kind: "company"` with the business's own name. Each number, email, address, website and birthday as a field of its own, labeled for what it is: a number is `mobile` only where it says so or it's the person's own cell; a business card's office line is `work`. Copy numbers digit by digit and ask about any you can't read rather than guessing. A business card's picture is never the contact's photo; a contact's own photo from their phone or a picture they send of the person is.
4. **Is it there already?** `search_contacts` with the mobile number, then the name. Where they see the same person in this directory, offer to put that contact in the group (`manage_groups` `add_contacts`) and to add what it lacks (`update_contact`), rather than making a second one. Where it's in another directory, adding here is right: phones show one card for one person across directories.
5. **Ask only what's missing.** A mobile number matters most: it's what joins people across directories and what requests from others go by. Where there's none, ask once whether they have one; never ask for a field the person didn't mention otherwise. Where they said why the contact matters, like who recommended them, offer it as the note everyone in the group reads, written as a plain fact.
6. **One preview.** Show the contact as everyone in the group will see it, in a few lines: name, title and company, each number and email with its label, the note, and the photo if there is one. Say what the group's field rules keep behind a request or hide, from `my_access`, like “Parents keeps mobile numbers behind a request.” Ask “Add this to Parents?” and wait for yes.
7. **Add it.** `add_contact` with the group and the contact, the photo as a field or `photo_file`. It answers that it was added, or that it waits for an owner: a mobile number the directory has already waits until an owner approves it, and they learn nothing more about that contact meanwhile. Say which, in a line.
8. **What happens now.** It's on the phones of everyone in the group at their next sync, and on the person's own in Contacts under the group. Then offer the one next step that fits, as a question: another contact for the same group, or, for a person who'd want the group on their own phone, an invite (`invite-people`, with `add_to_group: false`, since they're in it now).

A few contacts at once take the same steps together: one question, one preview listing them all, then `add_contact` for each. Past a handful, the import skills are quicker.
