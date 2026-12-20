# Openbook

Openbook gives a club, team or company one shared contact directory that shows up in everyone's phone contacts, and gives every person a directory of their own.

With Openbook in Claude you can:

- Start a directory for your group and make groups like Parents or Coaches.
- Add and update contacts, or hand Claude a spreadsheet, a photo of a sign-up sheet or an email thread, and check the contacts it makes before they're added.
- Decide what everyone in each group sees of each field: Visible, Request required or Hidden.
- Invite people with an invite link for each, which you send yourself by email or text.
- Answer and make requests for a contact's number or email.
- Share your own details, or a contact's, with everyone in a group or with one person before anyone asks, and see or stop what you've shared.
- Choose how Openbook reaches you about requests to you, answers and group news: on your phones, at the top of Contacts, by text or by email, with a weekly email of what you missed. Quiet one group's news, or put a request off until tomorrow.
- Put Openbook on your iPhone, iPad, Mac or Android phone, where the contacts stay current on their own, and choose whether each group shows in your Contacts or only when you search.
- Keep each group's reminders, events and notes, see the birthdays coming up in your groups, merge contacts that are one person and undo a change to a contact.
- Find someone through people you know, like a plumber or a tutor: nobody sees your contacts, people you know can ask you for one, and nothing is shared unless the person who has the contact says yes.
- Tell Openbook's team when something doesn't work as it should, in your own words, after checking the report with you.

Openbook works with US mobile numbers.

## Install

In Claude, add Openbook from the directory, then connect it and sign in. In Claude Code:

```
/plugin install openbook --marketplace openbook-contacts/openbook-plugin
```

## What's in it

- **Openbook's connector**, at `https://api.withopenbook.com/mcp`. When you connect it, Openbook's own sign-in opens, and you sign in with your mobile number, a passkey or a code Openbook emails you. New users add their name and an email, which a code confirms.
- **Twenty-seven skills, one job each**, which Claude picks as they fit: getting started, adding one contact, importing a spreadsheet, a vCard file, a photo or an email thread, keeping your own contacts in Openbook, recommendations, coworkers at your company's email domain, what the Founding Member QR Card is, adding the people you know, refreshing a group for a new season, tidying contacts, inviting people, searching, finding someone through people you know, asking your contacts, answering requests, sharing details before anyone asks, who can send you requests, how Openbook reaches you, phones, contact photos and posters on your phones, groups and access, and telling Openbook's team about a problem, with Openbook's rules for every task.

## What it sends, and where

The plugin runs nothing on your computer. Its skills are instructions for Claude, and its one connector is Openbook's own server, `https://api.withopenbook.com/mcp`. Claude sends it only what you ask Openbook to do, like a contact to add or a name to search for. When you hand Claude a file, a photo or an email, Claude reads it and sends Openbook the contacts it found, once you've checked them.

Every tool only does what you could do in Openbook yourself, with the directories and groups your account can reach, and Openbook asks Claude to confirm changes with you before making them. Openbook texts only codes, and notices to people who turn texts on themselves, and it never sells anything in Claude. How Openbook keeps and uses what it gets is in its Privacy Policy, https://withopenbook.com/privacy, and its Terms are at https://withopenbook.com/terms.

## What its tools can send, publish, delete or change

Some of Openbook's tools send, publish, delete or change who has access. Each does it only where your account can do it in Openbook, and Openbook asks Claude to check with you first.

- **Send:** a request for a contact's number or email goes to the people who can share it, and saying yes to a request, or answering an ask, shares that contact's details with the person who asked. Sharing details before anyone asks sends the fields you pick to everyone who sees them in a group you're in, or to one person you already have a contact for, never to a number typed in. Letting someone into a group, or giving them access, tells them by email or a notification. In Claude, invites and asks of people you know are links and texts you send yourself.
- **Publish:** an organization's owners can give a group a page on the web: Anyone can find it, which search engines list, or Only with its link. It shows the group's name, its card and what it's for, in the owners' words, never anyone in it. A request to join from a page waits for someone who can let people in, and reporting a page sends it to Openbook's team.
- **Delete:** deleting a contact moves it to Recently Deleted for 30 days, where an owner can delete it for good, and merging two contacts that are one person moves the other there too. You can also delete a group, whose contacts wait in Missing Group, a group's reminders, events and notes, a note, the contacts you added to Private Contacts, and Openbook on one of your phones or Macs.
- **Change access:** giving, changing or removing someone's access to a group, setting what everyone in a group sees of each field, letting in or turning down people who request to join, adding or removing owners, handing a directory to someone else, and keeping your own contacts out of requests or blocking requests from them.
- **Change how you're reached:** which ways Openbook reaches you for each kind of thing, when its email comes, one group's news, and putting a request off. These change only what reaches you.

No tool takes a payment.

## Help

Steps for connecting Openbook are at https://withopenbook.com/connect. Email support@withopenbook.com with anything else.

## License

The plugin's files are under the MIT License (`LICENSE`). Openbook itself is a service of Openbook Contacts Inc., under its Terms.
