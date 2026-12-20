---
name: share-details
description: "Share contact details on Openbook before anyone asks: the person's own details with everyone in a group they're in or with one person, a contact's details with one person or with a group, see everything they've shared, and stop a share."
---

# Share details before anyone asks

`share_details` shares what the person picks with the people they choose, before anyone asks. Nothing is shared without their yes, so say exactly what goes to whom and wait for it.

1. **Find who and what.** `my_card` has the person's own contact and its fields; `search_contacts` finds anyone else, and each result says which fields the person sees. Only fields they see can be shared, in `fields`, each by its key as `get_contact` gives it: the kind of field, a dot and its label, like the mobile phone, the work email or the home address. A note is never shared.
2. **Their own details:** leave `contact` out.
   - With everyone who sees them in a group they're in: `with_group`. It reaches them even where the group makes people request those fields or hides them, and it tells nobody; the fields show once phones sync.
   - With one person: `with_contact`, a contact they already see.
3. **Someone else's details:** `contact`, with `fields`.
   - With one person: `with_contact`. It's the grant that person's request would get, and they're told.
   - With everyone who sees it in a group: `with_group`, which takes Share with the group there. Where the person doesn't hold it, say so and who manages the group.
4. **The person getting it is always a contact,** by its ID, never a number or an email typed in. Someone they have no contact for goes in Private Contacts first, with `add_to_private_contacts`, then share with that contact.
5. **Never say whether a number uses Openbook.** The result reads the same either way, so say only that it's shared and that the person sees it once they're on Openbook with that number.
6. **See what they've shared:** `my_shares` lists it, with groups and with people, each with its ID.
7. **Stop sharing:** `share_details` with `action: "stop"` and `share`, the ID from `my_shares`, only when the person says so. It ends the share and takes back what it put in someone's By Request.
8. **Their whole card, for anyone:** `link` from `my_card` opens their QR Card, where people request their contact and get it once they say yes.

Shares with one person stop at 20 a day. If they'd rather someone ask them instead, that's a request: see the answer-requests skill.
