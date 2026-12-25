# 📱 Phone UI for SillyTavern

Text messages, group chats, X posts, Instagram posts, stories and profiles, and an iPhone lock screen inside your chat. Every character gets their own profile picture, and a photo bank that the bot posts from at random, without repeats.

## Installation

1. In SillyTavern, open **Extensions** (the blocks icon) → **Install extension**.
2. Paste this repository's link and save.
3. The settings panel shows up under **Extensions → 📱 Phone UI**.

If you were using your own regex scripts or prompt toggles for phone screens, turn them off so nothing renders twice.

## Settings panel

- **Add person**: name and aliases. Aliases make the picture show up even when the bot uses another name (e.g. "Teddy" for "Theo").
- **Circle**: tap it to pick the profile picture. It is uploaded straight into your ST.
- **Arrow**: opens that person's apps, one box per app. Tick the box of each app the person has; unticked apps stay closed and the bot is not told about them.
  - **Phone**: the contacts saved in **this person's** phone (who + saved as, e.g. Theo → ❤) and the wallpaper of their lock screen. Each phone has its own list; contacts not listed are named by the bot and saved here.
  - **Songs** (in the Phone box): songs that person listens to, one per line as `Song — Artist`. The bot picks lock-screen songs only from this list, and a made-up song is swapped for one of them. Without a list, the bot is told to use only real songs. **Import playlist (CSV)** fills the list from a Spotify playlist exported at exportify.app (columns Track Name and Artist Name).
  - **Instagram**: handle, display name, bio, posts, followers, following, highlights and button (Follow, Following or Edit profile).
  - **X / Twitter**: handle, display name and followers. It can (and should) be different from Instagram. Leave the handle empty and the bot invents one that fits the character in their first X post; the extension saves it here.
  - **Dating app**: age, distance, job, bio and up to 5 profile photos (the first one is the main photo). Photos in the photo bank can also be marked **Dating app**: they show on the dating profile and the bot reads their descriptions.
  - **Photos** (Instagram and X): add several at once and write a short description for each one, preferably in English (it is only for the bot, never shown as a caption). Choose what each photo is for: **Profile** (already posted before the story, shown on the grid), **Posts**, **Stories**, or **Posts and stories**. A photo never comes out twice in the same chat.
  - **Import from Pinterest**: paste the link of a public Pinterest board and its pictures are added to that person's photos (only new ones, so you can import the same board again after adding pins). Then write a short description for each (or let the AI do it). It needs SillyTavern's CORS proxy: in `config.yaml` set `enableCorsProxy: true` and restart ST.
  - **Describe with AI**: the wand button on a photo (or **Describe the ones without a description**) has the AI look at the picture and write the description for you. It only runs when you click. It uses SillyTavern's **Image Captioning** extension, so set that to a model that can see images. Each photo is one request; **Photos per minute** and **Max per run** in the panel keep you inside your proxy's limits.
- **App icons**: the extension comes with icons for Instagram, X, Spotify, Messages, Phone, WhatsApp, Mail, Gmail, Discord, Tinder and Calendar, used in lock screen notifications and the music player. Tap an app to use your own icon instead.
- **Apply and reload chat**: use it after editing. The button is highlighted when there are unsaved changes.
- **Import / Export**: saves and loads everyone in a `.json` file. Handy for backups or for moving to another ST.
- **Instructions and reminder**: the extension already teaches the bot all the tags. Depth controls where they go in the prompt.

## 📱 Post button

Next to the chat box there is a 📱 button. Tap it, choose **Insta post**, **Story** or **X post**, pick who is posting, tap a photo (or leave it random; on X, no photo by default), write the caption and tap **Add to message**. The tag is written into your message for you, photo included.

## Tags

The bot uses these on its own. You can also write them in your messages.

### Switching people on and off

Every person in the panel has an **Active** box. Untick it to take that person out of the story without deleting anything: the bot is no longer told about them, and their name in tags no longer brings their pictures or profiles. Tick it again to bring them back. Handy for having several of your own characters and using one at a time.

### Text messages

```
[[sms 07:52]]
@Theo: you up?
@Mara: yeah
[[/sms]]
```

One line per text, starting with `@` and the sender's name (the `@` matters: SillyTavern stops generating when a line starts with a character's name and a colon). The time is optional (`[[sms]]` works). When only one person texts, say who receives it: `[[sms:Mara|07:52]]`.

The screen is the phone of **whoever's scene it is**: in your messages your character's phone (your character on the right, blue), in the bot's messages the bot's character's phone (their texts on the right). If that character is not in the chat, the other main character's phone is used; otherwise whoever texted last. Received texts show the sender's little picture (on the last text of each run, like iMessage). The header shows the other person, with the name your character saved them under (panel, **Phone** box: who + saved as). Texts the bot repeats from an earlier block of the same message are not shown again.

Older styles still work (`[[sms:Theo|❤|time]]`, `>>` / `::` lines) and are rewritten in the form above when a chat is opened, so the bot copies the simple format. The panel title shows the installed version.

### Phone calls

```
[[call:Theo|missed|2]]
[[call:Theo|incoming]]
[[call:Theo|outgoing]]
[[call:Theo|ended|4:12]]
```

One line on its own, shown on the phone of whoever's scene it is, with the name they saved the caller under. `missed` shows a missed-call notification (with the count), `incoming` the full incoming-call screen with Decline / Accept, `outgoing` the calling screen, `ended` a small "Call ended · 4:12" row.

The 📱 button now also has **Message** (pick who, type your texts one per line) and **Call** tabs, so you don't have to write these tags by hand.

### Blocking

```
[[block:Theo]]
[[unblock:Theo]]
[[block:Mara|Theo]]
```

One line on its own, or inside an SMS block (then the notice appears at that point of the chat). With one name, whoever wrote that chat message blocks that person (in your messages, your character). With two names: first blocks second. It shows a small screen with "You have blocked this contact." From then on, texts from the blocked person show a red **!** and **Not Delivered** on their phone, the blocker's chat shows the blocked notice, and the bot is told who is blocked until an `[[unblock:...]]`.

**Voice messages:** `@Mara: [voice 0:14: what she says]` shows a voice note with a waveform, the length and what was said in small italics (the length is optional).

**Songs:** `@Mara: [song: Song title — Artist]` shows a song card with the album cover. In the composer, **Song** lists your character's playlist, or type any song and press Enter.

**Sending a photo from the 📱 button:** in the Message tab, tap **Photo** to pick one of your character's photos (or a new one); tick *view once* for a view-once photo. The real picture shows in the chat bubble.

**Photos in texts:** a line like `@Mara: [photo: her cat asleep on the laptop]` shows a photo bubble with the description, and `@Mara: [view once photo: mirror selfie]` a view-once photo ("1 · Photo"); write `[view once photo, opened]` once it has been opened.

**Unknown numbers:** a contact the phone owner has not saved shows as a phone number with the grey default picture. Write `[[sms:Mara (unknown)|23:41]]`, or set "saved as" to `unknown` in that phone's contacts in the panel. When the bot later uses a real saved name, it replaces "unknown".

### Group chat

```
[[group:Group name|4 members]]
@Name: message from someone in the group
>> sent message
[[/group]]
```

`grupo` and `gc` also work instead of `group`.

For texts and groups: one message per line, **no blank lines** inside the block, and one blank line before and after it.

### X post

```
[[x:Name|2m|post text|12 likes, 3 reposts, 1 reply, 400 views, 2 bookmarks]]
```

**Replies:** put `[[reply:Name|time|reply text|likes]]` lines right under an X post (no blank lines between them) and they show inside the post, like the replies under a tweet. To answer the reply above instead of the post, put `>` before the name (`[[reply:>Name|...]]`) and the two get joined by a thread line. Anyone can reply, even people who aren't in the panel; likes are optional.

X posts can carry a photo too: use the 📱 button and pick one.

The numbers are optional. Without them, the extension makes up numbers that fit the account's size.

### Instagram post

```
[[post:Name|caption|200 likes, 4 comments]]
```

The photo is picked at random from that person's free photos for posts. Before each response the bot is told which photo a new post would use, and which photos were already posted, so it describes the right one. Once posted, the photo is saved in the message and never changes. If the caption is just the photo description, the card hides it.

### Story

```
[[story:Name|text on top]]
```

### Instagram profile

```
[[ig:Name]]
```

The grid shows the posts made in the chat first, then the photos marked as "on profile". The post count goes up with them. If you delete the message or swipe away, the post leaves the feed.

### Lock screen (iPhone)

```
[[lock:Name|07:52|Monday, 25 November]]
♪ Song title — Artist
! Ana: you up?
! Instagram: leo liked your photo
! Missed call: Mom
[[/lock]]
```

The `♪` line (music playing) and the `!` lines (notifications) are optional. A notification can come from a person in the panel (shown with their picture) or from an app: Instagram, X, Messages, WhatsApp, Spotify, Mail, Gmail, Phone, Missed call, Calendar, Discord, Dating. The wallpaper is the phone owner's, set in the panel.

### Dating app

```
[[date:Sarah]]
[[date:Sarah|27|3 km away|short bio]]
[[match:Mara|Sarah]]
```

`date` shows a swipe card: big photo, name, age, distance, job, bio and the round buttons. With just the name, everything comes from the person's **Dating app** box in the panel; anything written in the tag replaces the saved value. `match` shows the match screen with both pictures (phone owner first). Photos come from the dating app box (up to 5, shown as dots); without those, the profile photos or the profile picture are used. Only people with the dating app ticked are offered to the bot. Empty fields don't need filling in: the bot invents them the first time it shows that profile, and the extension saves what it wrote into the panel, so the profile stays the same afterwards (you can edit it there).

### Rescue

If the bot forgets the tag and writes the conversation like this:

```
Name · Today 07:53
message
another message
Delivered
```

the extension still turns it into a text message card.

## Test message

Paste this into a message, swapping the names for your characters':

```
[[sms:Ana|Today 07:52]]
:: you up?
>> no
[[/sms]]

[[group:squad|3 members]]
@Ana: who's coming tonight
@Leo: me
>> maybe
[[/group]]

[[x:Ana|2m|coffee first, people later|8 likes]]

[[post:Ana|sunday reset|120 likes, 4 comments]]

[[story:Leo|gym at 6am]]

[[ig:Ana]]

[[lock:Ana|07:52|Monday, 25 November]]
♪ Song — Artist
! Leo: you up?
[[/lock]]
```

## Notes

- Names that aren't in the panel show their initial instead of a picture.
- Photos are saved in your ST's `user/images/PhoneUI` folder. The exported file only stores their paths, not the images.
- Quotes inside the cards use the normal text color instead of the theme's dialogue color.

## Credits

Made by [canibalis](https://github.com/canibalis).
