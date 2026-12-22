---
name: posters
description: "Set contact posters and call posters: the picture that fills a contact's screen on an iPhone, with its QR code, and the one that fills the screen when they call. On the person's own phones, for one contact, many or every contact, ones they get later too; for everyone in a group they run; a photo or several spread across contacts in one call, a picture made from their words with the parts iOS covers kept clear, a Memoji that looks like someone, or a monogram, with a photo style and a look for the name on calls, and their own card's posters, which reach other people's phones with Contact Posters."
---

# Posters

Use this when someone wants a poster on a contact, on many contacts or on their own card: a photo, a few photos spread across their contacts, a Memoji made to look like someone, a monogram, a look for the name when they call, a photo in black and white or another style, the QR code moved or left off, or a poster taken off. The small picture in lists is the contact photo, which `contact-photos` covers.

## What each one is

On an iPhone or iPad on iOS 27, a contact shows three pictures, each set on its own:

- **The contact photo:** the small picture in Contacts' list, search, Recents and Messages (`contact-photos`).
- **The contact poster:** the picture that fills the contact's screen behind their name, with the card's QR code on a white plate beside the name, or above it where the name is too long, at the right or the left, with Openbook's logo under it.
- **The call poster:** the picture that fills the screen when they call, in the Phone app's Favorites and in Edit, with no QR code and Openbook's logo low and large. Until it's set on its own, it's the contact poster's picture.

The two are the **posters**. iOS 18 and Macs show none. Posters reach phones at their next sync and can take a few minutes more to show; `contact_photo`'s `devices` says whether each phone has the new one yet (`contact-photos`). Contact Posters, with capitals, is what a person earns or upgrades to, which puts their own photo and posters on everyone’s phones; a contact poster is the picture. Never say QR Card, its old name.

## Who sees what

- **What the person sets for a contact shows only on their own phones.** Anyone who sees a contact can set its posters, with no edit access, and nobody else sees them or is told.
- **A group's posters for everyone** (`groups` with `for_everyone: true`): a group's owners, or anyone holding How it looks there, set posters every contact of it shows on the phones of everyone who sees them. A contact in several such groups shows their photo posters together above its name, the one set last first.
- **Their own posters** (`my_card: true`) always show on their own phones, and on other people's phones only while they have Contact Posters, earned or upgraded to. Say it comes with Contact Posters, never a price.
- **On their phones,** what they set for a contact shows first; else a poster Openbook's team put on that contact's cards on their phones; else, where that contact's person has Contact Posters, that person's own; else their own posters for every contact (`all_contacts`); else what its groups' owners set for everyone in them; else Openbook's: the contact's photo framed on their faces, or their initials on Aurora.
- **The QR code** stays on the contact poster whoever set its picture, as the card carries it: a group's code, or a card's own. A card shows none where its group turned codes off, or where the person picked Their photo or keeps contacts' own photos. A contact they uploaded to their Private Contacts keeps its code until they have Contact Posters.

`contact_photo` with one `contact` says what its contact photo, contact poster and call poster are on their phones and whose poster the phone shows (`you`, `openbook_team`, `them`, `your_default`, `group` with the groups and `mosaic` where several show together, or `openbook`); `my_card` says their own. When someone asks for a contact's “photo” without saying which, `contact-photos` says what to ask. `poster_options` lists every choice below, and where each shows.

## Doing it in bulk, in one call

`set_posters` takes who it's for as exactly one of: `contacts`, up to 5,000 contact IDs; `groups`, up to 100 group IDs, every contact of those groups the person sees on their phones, or with `for_everyone: true` the groups' own posters for everyone in them; `all_contacts: true`, their own posters for every contact on their phones, ones they get later too; or `my_card: true`, their own card. With `for_everyone` or `all_contacts`, each contact takes one of several pictures by its ID, now and later, so `spread: "in_order"` goes only with `contacts` or `groups` alone. A job is one call, whatever its size:

- **“Use these 10 photos at random for every poster in my contacts.”** One call: `set_posters` with `all_contacts: true`, the 10 as `pictures` and `spread: "random"`. The call poster follows the contact poster.
- **“Use this photo as my poster for all my contacts.”** One call: `all_contacts: true` and the photo as `picture`. Each contact's poster still carries that contact's own QR code, and contacts they add later get it too. “My poster” on its own means their own card: `my_card: true`.
- **“Make this the poster for everyone in Parents.”** One call: `groups` with Parents' ID, `for_everyone: true` and the photo, for someone who runs it; without `for_everyone`, it's their own phones alone. Say whose phones change.
- **“Use this photo as the background of all my contact photos, with their initials on top.”** That's the contact photo, not a poster: one call to `change_contact_photo` with `all_contacts: true` and the photo; the initials go on by themselves (`contact-photos`).
- **Some contacts, not all:** `groups` with the IDs from `my_access`, or `contacts` with the IDs from `search_contacts` for the people they named.

So the person's chat isn't used up on work Openbook does itself:

- **Never list contacts first** to set something on all of them, or on a whole group: `all_contacts` and `groups` do that.
- **Never look at a picture to find a face.** Openbook finds faces itself and frames each poster on them.
- **Never call once per contact.** One call covers them all.
- **Read back the answer as it comes:** how many contacts it set, the first 10 by name, how many `more`, `skipped`, each left out with why, and `shows`, where the change shows and what it left alone. Don't fetch the rest. Where `pictures` says a picture's faces, or a picture with no face, fell `under` the name, the QR code, the buttons or a call's name, say so plainly and offer another picture; nothing was refused.

Openbook draws each contact's poster on its own, so a thousand posters take minutes to reach their phones, not a thousand calls. Confirm once with the person before the call, saying what it sets and on whose phones, then make it.

## Choosing their own poster with them

When someone wants a contact poster of their own, or comes from Openbook's Home asking for help choosing one, do the finding for them, one step at a time:

1. **See what they have.** `my_card` says whether they have a poster (`contact_poster`) or a photo (`photo`) already. To change one they like, skip to step 4.
2. **Find the photo.** Most people already have one they like and couldn't say where it is, so look before asking.
   - Anywhere else, ask for a photo as an https link that opens without signing in.
   - With no photo they like, offer a Memoji that looks like them or a monogram, below.
3. **Look at it with them.** Say in a line how it will fill a tall screen, and suggest at most two changes worth making. A contact's photo is often small, and a small one comes out soft full screen: say so, and offer to look for a larger one. Never alter their face or make a new picture of them unless they ask for it.
4. **Make it theirs,** from what they say:
   - “Closer”, “the other person”, “my face is cut off”: `face`, pointing at theirs, or crop the photo yourself and show it.
   - “Black and white”, “more color”, “all one tone”: `photo_style`.
   - “The edges look wrong”: `background`.
   - “The code covers something”: `qr_code_side: "left"`.
   - “A different font when I call”: `call_name`. “Another photo when I call”: `call_picture`.
5. **Confirm once, then set it:** one `set_posters` call with `my_card: true`, the photo as `picture`.
   Offer to make it their contact photo too, the small circle, with `update_my_card`'s `photo`.
6. **Say what happened.** Read the answer's `pictures`: where a face fell `under` something, say so and offer the fix. Their own phones show it from their next sync, and `page` from `my_card` shows it now. Where `posters_shown_to_others` is false, say other people's phones show it with Contact Posters, never a price. Then ask if they'd change anything, and go back to step 4 as often as they like: `photo_style`, `qr_code_side` and `call_name` alone keep the photo that's there, while a new `face` or `background` needs the photo sent again.

## A photo

`picture`, base64 or an https link that opens without signing in, or several as `pictures`, up to 20, spread across the contacts with `spread: "random"`, where it starts, or `spread: "in_order"`.

A picture you made from the person's words is a photo like any other: make it, show it to them, and set it the same way. Only make one of the person themselves, or of someone who's agreed to it.

**Faces:** Openbook finds them and fits the picture to every iPhone's screen. Give `face` only with one picture, and only to point at one face among several: `x` and `y`, its middle, and `size`, its height from forehead to chin, each a fraction of the picture from 0 to 1.

**What iOS covers:** `poster_options`' `layout` gives, for each iPhone screen Openbook draws posters for, in points, the top bar with the back and Edit buttons, the name and the line under it, the QR code's plate beside or above the name, at the right or the left, Message, Call, FaceTime and Mail, and the details under them; on a call, the name at the top and the buttons from about 70% down; Openbook's logo on calls; and where Openbook puts faces, between the top bar and the chin line its `faces` gives. When you make a picture, keep what matters, a face, a word or a logo, out of them: a portrait with the subject in the upper third works on every screen. A picture with no face fills the screen across and is never zoomed, its middle where initials go, so one the shape of the screen loses about its top 18%, and a square one reaches about 46% down, its last part under the QR code. Nothing is refused for where it falls; the answer's `pictures` says what landed where.

**Sizes that work on every iPhone:** any JPEG, PNG or HEIC up to 30 MB. The sharpest is a portrait at least 1320 pixels wide, with the face at least a sixth of the picture's height. A square or landscape photo works too: Openbook enlarges it as far as stays sharp and fills the rest. A small face in a large picture comes out soft, so say so and suggest a closer photo.

**The background** fills what the picture doesn't reach. Left out, it's a dark blur of the picture itself, which suits most photos. `background` takes one hex color like #1C1C1E, or `{ top, bottom }` for a gradient.

**A photo style** (`photo_style`): `{ kind: "black_white" }`, `{ kind: "duotone", colors: [dark, light] }`, each pixel's lightness between two hex colors, darkest first, or `{ kind: "wash", color }`, the picture in one color; `null` takes it off. Openbook draws it into the picture; the QR code keeps its own colors.

**The QR code** sits as low beside the name and the line under it as it can without touching them, or above the name, at the right, or at the left with `qr_code_side: "left"`, which works alone too and stays through a new picture; `"right"` puts it back. `qr_code: false` leaves it off. A Memoji or a monogram has no code, so no side.

## A group's poster, from its description

A group's `description` says what it's for (`groups-and-access`). Openbook makes a poster from it: a painted scene with the group's name lettered in the sky, set as the contact poster and call poster for everyone in the group, and its scene as the contact photo behind each contact's initials.

- **Ask first, so the first one is likely the one they keep:** `poster_options` answers with `group_poster_questions`, what to ask before a group's poster, each with answers to offer: what it should show, the time of day or season and the mood, and the emblem above the name. Ask them in one short message, with the answers to pick from, and say they can skip any or have you choose. Skip what they already said. Put their answers together, in their words, as `poster_steer`.
- **As the group is made:** `manage_groups` `create` with a `description` makes it, unless the call says `make_poster: false`, with `poster_steer` from their answers. Ask the questions in the same message that confirms the group, before the call; say afterward that the group has a poster.
- **For a group that's already there:** `manage_groups` `update` with `make_poster: true` and `poster_steer`, and a `description` in the same call where it has none. It takes How it looks.
- **Again, changed:** `update` with `make_poster: true` and `poster_steer` saying the whole picture as they now want it, like “the boathouse at dusk, lights on, a heron as the emblem”, never the change alone, since each poster is made from scratch. Openbook makes a group's poster again up to 5 times; `posters_openbook_makes`, on the answer and on `my_access`, says how many are left. Each one replaces the last for everyone in the group, so say so before making another.
- **Carrying on from Openbook's pages:** a message that asks for a poster for a group by name, with what they've said about it so far and what the last one was made from, comes from the conversation on a group's page. Find the group with `my_access`, treat what it says as their answers, ask only what's still open, and go on as above.
- **The answer's `poster`:** `set` once it's on; `being_made` when it's taking longer than the call waits, set by itself a minute or two later; `not_made` with `why`, in words to pass on.
- **Past the last one,** make the picture yourself: ask what they'd like to see, make a tall picture (twice as tall as wide) in the same manner, the group's name large in the upper third under a band of plain sky, the scene below, nothing that matters in the bottom third, and no other words. Show it, and once they pick one set it with `set_posters` (`groups`, `for_everyone: true`) and, for the contact photo, `change_contact_photo` the same way.

## Calls, Favorites and Edit

Until it's set on its own, the call poster is the contact poster's picture, with no QR code. Set it apart, for the same contacts, with:

- `call_picture` or `call_pictures`, base64 or https links, spread the same way, with `call_face` only to point at one face among several. They show with no QR code and Openbook's logo low, so a photo that reads well full screen works best.
- `call_photo_style`, a photo style for calls alone, as `photo_style` takes it; `null` takes it off, so calls take the contact poster's style.
- `call_same_as_contact: true` puts calls back on the contact poster's picture and style.

A new contact poster keeps what was set for calls. A Memoji or a monogram is both posters at once, so it takes none of these.

## The name on calls

`call_name` is how the name looks when they call: `font`, `classic` (iOS's own), `rounded`, `serif` or `condensed`; `weight`, 100 to 900; and one of `color` (a hex code; `poster_options` lists the colors Contacts suggests), `gradient` (two or three hex codes, top to bottom) or `glass: true`. `vertical: true` sets a Chinese, Japanese or Korean name down the side. `null` puts back iOS's own. Say plainly that it shows only on a call: the contact screen always writes the name white in iOS's own font.

## A Memoji

A Memoji is drawn by the iPhone itself from a list of features, on the contact screen and calls alike, so it carries no QR code on either. Every value has to be spelled exactly as Memoji names it, capitals and all, or it's refused:

1. `memoji_options` with no feature lists every feature and how many values each has, the color keys, the poses and the rules. Ask again with a `feature`, like `hair`, `eyebrows`, `eyewear` or `headwear`, for its values with the English the Memoji editor shows, and with a color key, like `head` (skin) or `hair`, for its colors.
2. `set_posters` with `memoji`: `presets`, each feature and its value; `colors`, each color key and a color, its name or `{ name, variation }`, where variation from -1 to 1 is its undertone (skin -1 more olive, +1 pinker; hair -1 darker, +1 redder); `secondary_colors` and `third_colors` for glasses' lenses, a hat's or an outfit's other parts; and `pose`, the body with hands on hips until set. `background` takes one hex color behind the Memoji.

The rules that trip people up:

- Earrings and the audio row (AirPods, hearing aids) are two keys each, one an ear, and each takes its own value; brow, lip and nose piercings have their own one-sided values. `memoji_options` lists them under one side.
- Skin is the color key `head`, never a feature.
- A color's name says little of how it looks, so choose by the English beside it, and ask the person to check it on their phone.
- Set an outfit color; without one, an outfit takes a hat's.

**To make a Memoji look like someone in a photo,** describe the photo first, then go feature by feature, most noticeable first: hair (its length, texture and parting), eyebrows and eyes, then skin and lips, then glasses, facial hair, earrings and a hat, then the outfit and its colors. Choose each value from `memoji_options`, never from memory. Set it, ask the person how it looks on their phone, and change one or two things at a time. Only make a Memoji of the person themselves, or of someone who's agreed to it.

## A monogram

`set_posters` with `monogram`: `initials`, one to three characters, and either `gradient`, one of iOS's own by name (`poster_options` lists them), or `colors`, two hex codes of the person's own, top to bottom. The iPhone draws it, so it carries no QR code. In the Phone app's Favorites, its initials take the font and weight of `call_name`.

## Taking them off

`set_posters` with the same contacts and `remove: true` takes off the posters the person set, back to Openbook's, or for their own card, back to their photo or initials. The contact photo stays as it is.
