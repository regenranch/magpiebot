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
- [Chat bridges](#chat-bridges)
- [Archiving quiet channels](#archiving-quiet-channels)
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
| Pick optional roles, e.g. to see extra channels | `/roles` |
| Save your birthday | `/birthday set` (month and day only) |
| See whose birthday is next | `/birthday upcoming` |
| Get a transcript of a voice message | it happens on its own, or react with 📝 |
| See every command | `/help` |

Replies to `/help`, `/tag` lists, colour previews and most settings are only visible to you.

---

## Setting Magpie up (for server staff)

**1. Give Magpie its permissions.** When adding Magpie, keep the permissions on the invite. If you change them later, Magpie needs: View Channels, Send Messages, Embed Links, Attach Files, Read Message History, Manage Messages, Manage Roles, Timeout Members, Kick Members, Ban Members, View Audit Log, Manage Webhooks (for chat bridges and archiving) and Create Public Threads (for archiving). Leave out any for features you won't use.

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

Words the server's automod blocks, including the built-in slur list, are shown as `[removed]` in transcripts. Transcription isn't perfect, so this also covers words it mishears. The voice message itself isn't deleted or punished: a moderator can listen and decide.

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

**Opt-in roles:** roles that unlock extra channels or categories, handed out by moderators or picked by members themselves. No roles channel needed.
1. `/optin setup role:@NSFW` (Manage Server) for each role. Roles with moderator powers are refused.
   - Add `self_serve:True` and members can pick it themselves with **`/roles`**, a private menu where they tick or untick roles.
   - Without it, only moderators can give the role. That suits roles like Trusted.
   - Run `/optin setup` again on the same role to change this.
   - `/optin require role:@NSFW needs:@Verified` means only members with @Verified see @NSFW in `/roles`. Leave out `needs` to remove the requirement. To limit who can use `/roles` at all, use **Server Settings → Integrations → Magpie**.
2. On the channels or categories that role unlocks: deny @everyone **View Channel**, and allow the role.
3. Moderators use `/optin add @member` and `/optin remove @member`, adding `role:` when there's more than one opt-in role. They don't need Manage Roles for this.

`/optin list` shows the opt-in roles (marking the self-serve ones) or who has one. `/optin forget` stops a role being an opt-in role; members keep it. Changes, including ones members make with `/roles`, are noted in the mod log.

For NSFW channels, also turn on **Age-Restricted Channel** in the channel's settings, so Discord shows its age warning.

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

## Chat bridges

Link a channel with channels in other servers, so everyone can talk together. Messages show up on the other side under the sender's name and avatar, with a small "from *Server*" line that links back to the original.

**Staff** (Manage Server)
1. In the first server: `/bridge create channel:#chat`. Magpie gives you a code.
2. In the other server, an admin runs `/bridge join code:<code> channel:#their-chat`. Both servers have to agree, so nobody can bridge into a server without its admins. Codes last 15 minutes and work once. Run `/bridge create` again to add more servers, up to 10.

- **Edits and deletes** carry over: when someone edits or deletes their message, every copy changes too.
- **Replies** say who they reply to, with a link to that message on your side.
- **Pings never cross over**: @everyone, @role and @user mentions from another server don't ping anyone.
- **Your automod applies to what arrives**: words your server blocks are shown as `[removed]`. A message the sending server's automod catches isn't passed on at all.
- **Moderation stays per server.** Deleting a copy removes it only from your server. `/bridge block` stops someone's messages reaching your server; paste a user ID for someone who isn't in it. `/bridge unblock` undoes it.
- `/bridge list` shows your bridged channels and blocked people. `/bridge leave` stops sharing a channel, and the other servers are told.

Images and files are re-uploaded (up to 10 MB per message); bigger files are sent as links.

---

## Archiving quiet channels

Too many dead channels? Fold a quiet one into a busier one. Magpie copies its whole history into a "📦 *channel* archive" thread, so the conversation stays readable without taking up a spot in the channel list.

**Staff** (Manage Channels)
1. `/archive channel channel:#quiet-chat into:#general`. Magpie counts the messages and shows a preview: how many, from when to when, and how long it'll take.
2. Press **Start copying**. Magpie posts "📦 Archive of #quiet-chat" in #general, opens a thread on it, and fills it in the background. You'll get a DM when it's done.
3. Have a look at the thread, then delete #quiet-chat yourself. Magpie never changes or deletes the old channel.

- **What's copied:** each message under its author's name and avatar, with the date it was posted. Images and files are re-uploaded, replies link to the copied message, and nobody gets pinged.
- **What isn't:** reactions, pins, threads inside the old channel, and links to its old messages. System messages (joins, pins, boosts) are skipped.
- **Speed:** about 150 messages a minute, so a channel with 3,000 messages takes about 20 minutes. If the bot restarts, it carries on where it stopped.
- `/archive status` shows how far it's got. `/archive cancel` stops it; what's already copied stays in the thread.
- One copy runs at a time per server.

Magpie needs **Manage Webhooks** and **Create Public Threads** in the channel the thread goes in.

---

## Alerts

**Staff** (Manage Server)
- `/alerts youtube`: post when a channel uploads. Paste a channel link or @handle.
- `/alerts twitch`: post when someone goes live.
- Both take an optional role to ping.
- `/alerts test` posts a YouTube channel's latest video straight away, to check it works. It doesn't ping anyone.
- `/alerts list`, `/alerts remove`

---

## Privacy and help

- What Magpie stores and how to have it removed: see the [Privacy Policy](PRIVACY.md).
- Rules for using Magpie: see the [Terms of Service](TERMS.md).
- In Discord, `/help` lists every command and `/about` links here.
