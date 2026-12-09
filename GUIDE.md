![Magpie](assets/banner.png)

# Magpie guide

Magpie keeps a server tidy and a little more fun: name colours, saved answers, birthdays, voice-message transcripts, message and member logs, automod, moderation tools, and YouTube and Twitch alerts, all in one bot.

In Discord, `/help` shows the same information as this guide, and `/about` links back here.

**Contents**
- [For members](#for-members)
- [Setting Magpie up (for server staff)](#setting-magpie-up-for-server-staff)
- [Name colours](#name-colours)
- [Tags](#tags)
- [Birthdays](#birthdays)
- [Welcome messages](#welcome-messages)
- [Voice messages](#voice-messages)
- [Moderation](#moderation)
- [Automod](#automod)
- [Logs](#logs)
- [Alerts](#alerts)
- [Privacy and help](#privacy-and-help)

---

## For members

| You want to… | Use |
|---|---|
| Change your name colour | `/color set`, or `/color random` to browse |
| Post a saved answer | type `?name` in chat, or `/tag name` |
| See all saved answers | `/tag` with no name |
| Answer someone with a tag | reply to their message with `?name`, or right-click it → **Apps** → **Respond with tag** |
| Save your birthday | `/birthday set` (month and day only) |
| See whose birthday is next | `/birthday upcoming` |
| Get a transcript of a voice message | it happens on its own, or react with 📝 |
| See every command | `/help` |

Replies to `/help`, `/tag` lists, colour previews and most settings are only visible to you.

---

## Setting Magpie up (for server staff)

**1. Give Magpie its permissions.** When adding Magpie, keep the permissions on the invite. If you change them later, Magpie needs: View Channels, Send Messages, Embed Links, Attach Files, Read Message History, Manage Messages, Manage Roles, Timeout Members, Kick Members, Ban Members and View Audit Log. Leave out any for features you won't use.

**2. Move Magpie's role up.** In **Server Settings → Roles**, drag Magpie's role above:
- the roles of anyone it should be able to time out, kick or ban
- any colour roles and the birthday role

Name colours go just below Magpie's role, so the higher it is, the more its colours win over other coloured roles.

**3. Switch on what you want.** Everything below is optional.

| Feature | Start with | Default |
|---|---|---|
| Message and member logs | `/logging channel #staff-logs` | off |
| Automod reports | `/automod log #staff-logs` | off (the filter still works) |
| Slur filter | `/automod slurs` | **on** |
| Spam protection | `/automod spam enabled:true` | off |
| Birthday posts | `/birthdayconfig channel #general` | off |
| Welcome messages | `/welcome set` | off |
| Colour roles | nothing to do | on, personal colours |
| Tags | `/tags add` | `?` prefix |
| Alerts | `/alerts youtube` or `/alerts twitch` | none |

**Who can use which commands:** every staff command has a default permission (shown in each section below). To change who can use a command, go to **Server Settings → Integrations → Magpie**. There you can allow or block commands for particular roles or channels.

---

## Name colours

**Members**
- `/color set color:<colour>` previews your name in dark and light mode, with a readability check, before anything changes. It accepts:
  - hex (`#ff8800`, `f80`)
  - names (`teal`, `hotpink`, suggested as you type)
  - `rgb(255, 136, 0)` or `255 136 0`
  - `hsl(...)`
  - one of your saved colours
- `/color random`: press 🔀 until you like one.
- `/color current`, `/color remove`, `/color rename`
- `/color save`, `/color saved`, `/color unsave`: saved colours follow you to every server with Magpie.

**Staff** (Manage Roles)
- **Personal mode** (default): each member gets their own colour role, deleted automatically when they leave.
- **Palette mode**: members pick from colours you set up, which suits big servers because Discord allows only 250 roles.
  1. `/colorconfig mode mode:palette`
  2. `/colorpalette add name:Red color:#e74c3c` (or `existing_role:@Red`)
  3. Members pick with `/color set`.
- `/colorconfig anchor`: keep colour roles just below a role other than Magpie's.
- `/colorconfig readable`: refuse colours that are hard to read in dark or light mode.
- `/colorconfig allowed-role`: only members with a role (e.g. boosters) may pick colours.
- `/colorconfig cleanup`: delete unused colour roles, or all personal ones.
- `/colorconfig show`, `/colorpalette list`

---

## Tags

Tags are saved answers for things that come up again and again: common questions, common arguments, common misunderstandings.

**Members**
- Type `?name` in chat, e.g. `?strawman`, and Magpie posts the tag.
  - Send it as a **reply** and the tag answers *that* message.
  - Your `?strawman` message is then removed, to keep the chat clean.
  - Other names (aliases) work too.
- `/tag name` does the same. Add `user:` to ping someone with it.
- `/tag` with no name lists every tag, visible only to you.
- **Right-click a message → Apps → Respond with tag** lets you pick a tag from a list, then replies to that message.

Every posted tag shows who sent it.

**Staff** (Manage Messages)
- `/tags add` opens a form for:
  - the name
  - other names
  - the text (up to 4,000 characters)
  - sources
- `/tags edit`: change or rename a tag.
- `/tags delete`: shows the deleted text, in case it was a mistake.
- `/tags info`: who made the tag, and how often it's used.
- `/tags prefix`: use something other than `?`, or `off` to turn chat triggers off.

---

## Birthdays

**Members**
- `/birthday set`: only the month and day, never the year. It's deleted if you leave the server.
- `/birthday show`, `/birthday upcoming`, `/birthday remove`

Feb 29 birthdays are celebrated on Feb 28 in other years.

**Staff** (Manage Server)
1. `/birthdayconfig channel #general` switches posts on.
2. `/birthdayconfig timezone` sets your server's time zone (start typing a city).
3. `/birthdayconfig hour` sets the hour to post. The default is 9:00.
4. Optional: `/birthdayconfig role`, a role for the day.
5. Optional: `/birthdayconfig message`, your own text. `{users}` becomes the birthday people.

`/birthdayconfig test` posts a sample. `/birthdayconfig show` shows the settings.

---

## Welcome messages

Post a hello when someone is given a role, such as the Member role from onboarding or a Verified role from your verification step.

**Staff** (Manage Server)
1. `/welcome set role:@Member channel:#general`. A form opens for the message.
2. Write the message. You can use:
   - `{user}`: pings the new member
   - `{name}`: their name, without a ping
   - `{server}`, `{role}`, `{count}` (member count)
   - `#rules` to link a channel
3. Save, and you'll see a preview.

Each member is welcomed only the first time they get the role, so taking it away and giving it back doesn't post again. Leaving and rejoining counts as a fresh start. Set `once:false` to welcome them every time instead.

- You can have a different message for each role, up to 25.
- `/welcome set` with the same role again edits that welcome.
- `/welcome test` previews it with you as the example. Add `post:true` to post it for real.
- `/welcome list`, `/welcome remove`, `/welcome placeholders`

The welcome only pings the new member, never a role or @everyone.

---

## Voice messages

Magpie writes out voice messages and audio files as text, so people who can't listen right now can still follow along. On servers set to transcribe only on request, react to the message with 📝.

Audio is transcribed on Magpie's own computer and deleted straight away. It is never sent to an outside service.

---

## Moderation

If a moderator warns, times out, kicks or bans you, Magpie DMs you the reason (if your DMs are open).

**Staff**

| Command | Needs |
|---|---|
| `/warn`: counts as an automod strike if strikes are on | Timeout Members |
| `/timeout`, `/untimeout` | Timeout Members |
| `/kick` | Kick Members |
| `/ban`: works for people not in the server too | Ban Members |
| `/unban` | Ban Members |
| `/purge`: up to 100 recent messages, optionally one member's | Manage Messages |
| `/cases`: someone's history | Timeout Members |
| `/delcase`: remove a mistaken case | Ban Members |

**Opt-in channel:** a channel members only see after a moderator lets them in.
1. `/optin setup #channel` (Manage Server). Optionally pick a role that grants access.
2. `/optin add @member`, `/optin remove @member`, `/optin list`.

Make sure @everyone can't see the channel.

---

## Automod

Automod deletes messages with slurs, words you've blocked, or spam. A short report goes to your automod log channel.

**Staff** (Manage Server)
- `/automod settings` shows everything at once.
- `/automod slurs`: the built-in list is **on by default**.
  - Choose what happens besides deleting: nothing, a warning, a timeout, a kick or a ban.
  - `include_ambiguous` also catches words that have innocent meanings. It's off by default.
- `/automod word`: block your own words or phrases. Catches l33t speak, lookalike letters and spacing tricks.
- `/automod regex`: block your own patterns.
- `/automod list`, `/automod remove`
- `/automod test` checks whether text would be caught, without sending it.
- `/automod spam`: limits on message rate, repeated messages and mentions.
- `/automod strikes`: time out, kick or ban people who trip automod several times in a short while.
- `/automod log`: where reports go.

Members with Manage Messages aren't filtered.

---

## Logs

`/logging channel #staff-logs` (Manage Server) posts to that channel:
- edited messages, with the before and after text
- deleted messages, with their text
- bulk deletes, as a text file
- joins, with account age and a warning for very new accounts
- leaves, kicks, bans and unbans (who did it and why, if Magpie can see the audit log)

Every channel is logged unless you switch it off:
- `/logging toggle #channel` switches edit and delete logging off for that channel, and running it again switches it back on.
- Pick a category to switch off every channel in it. Threads follow their parent channel.
- `/logging status` shows where logs go and which channels are off.

Nothing from a switched-off channel is stored, and any stored text from it is deleted when you switch it off. Joins and leaves are still logged.

To show what a deleted message said, Magpie keeps message text for a limited time (14 days by default). `/logging off` stops logging and deletes that stored text.

---

## Alerts

**Staff** (Manage Server)
- `/alerts youtube`: post when a channel uploads. Paste a channel link or @handle.
- `/alerts twitch`: post when someone goes live.
- Both take an optional role to ping.
- `/alerts list`, `/alerts remove`

---

## Privacy and help

- What Magpie stores and how to have it removed: see the [Privacy Policy](PRIVACY.md).
- Rules for using Magpie: see the [Terms of Service](TERMS.md).
- In Discord, `/help` lists every command and `/about` links here.
