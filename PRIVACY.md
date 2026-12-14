# Privacy policy

*Last updated: 12/14/2026*

**Magpie** is hosted on a personal computer. It is not a public bot. This page explains what it stores, why, and for how long, for transparency's sake.

**The short version:** the bot keeps only what it needs to work. Nothing is sold, shared or used for advertising. Voice messages are transcribed on the host's own computer, not by an outside service. Recent message text is kept for [14] days so moderators can see edited and deleted messages.

## What the bot stores

| What | Why | How long |
|---|---|---|
| **Text of recent messages**, plus the author, channel and attachment file names | So the message log can show what a message said before it was edited or deleted. Only collected if a moderator has switched message logging on, and never from channels they've excluded. | [14] days, then deleted automatically. Removed early if the message is deleted. |
| **Moderation history**: your user ID and username, the action (warning, timeout, kick, ban), the reason, the moderator and the time. Automatic actions by the bot are included. | So moderators can see someone's history and apply rules fairly. | Until a moderator deletes the case. |
| **Automod strikes**: your user ID and the time of each strike | To apply "X strikes within Y minutes" rules. | Strikes stop counting after the time window. Old ones are cleared the next time you get a strike, or when a moderator resets them. |
| **Your birthday** (month and day only, never the year) | To announce it, if you chose to save it. | Until you remove it with `/birthday remove` or leave the server. |
| **Colour roles and saved colours**: which colour role is yours, and the names and values of colours you saved | So `/color` works and remembers your favourites. | Your colour role is deleted when you leave. Saved colours stay until you remove them with `/color unsave`. |
| **Tags**: the text, and who created or last edited each one | So members can post saved answers. | Until a moderator deletes the tag. |
| **Welcome records**: your user ID and which role you were welcomed for | So you're only welcomed once, even if a role is taken away and given back. | Until you leave the server, or a moderator removes that welcome message. |
| **Chat bridge records**: the IDs of bridged messages and their copies (never the text), and people a server has blocked from its bridge | So edits and deletes reach every copy, and blocks work. | Message IDs: 7 days. Blocks: until a moderator removes them. |
| **Channel archive records**: while a channel is being copied into an archive thread, which message has been copied so far and the IDs of the copies (never the text) | So a copy can carry on after a restart, and copied replies link to the right message. | Until the copy finishes or is cancelled. |
| **Server settings** (channels, roles and options moderators chose) | So the bot's features work. | Until changed. |

## What the bot does not store

- **Voice messages.** When one is transcribed, the audio is downloaded to a temporary file, transcribed on the host's computer, and then deleted immediately. The transcript is posted in the channel like a normal message.
- **Your messages, apart from the above.** Automod checks every message for slurs and spam as it arrives, but only keeps the [14]-day log copy described above.
- **Anything from outside Discord**, such as your email or IP address. The bot only sees what Discord gives it.

## Things posted in Discord channels

Some features post messages into channels: logs of edited and deleted messages, joins and leaves, moderation actions, voice transcripts, birthday announcements, welcome messages and tags. If a server links a channel with other servers (a chat bridge), messages posted there, with your name and avatar, are also posted in the linked servers, and edits and deletes are copied to them. If moderators archive a channel, its messages are re-posted with your name and avatar in a thread in another channel of the same server; edits or deletes made later in the old channel don't change these copies. Once posted, these are ordinary Discord messages. They stay until a moderator deletes them, and are covered by [Discord's privacy policy](https://discord.com/privacy) rather than by this bot.

## Outside services

- **Discord**: the bot runs on Discord and follows its [Terms](https://discord.com/terms) and [Developer Policy](https://discord.com/developers/docs/policies-and-agreements/developer-policy). The bot's own rules are in its [Terms of Service](https://github.com/regenranch/magpiebot/blob/main/TERMS.md).
- **YouTube and Twitch**: the bot checks these for new videos and streams to post alerts. No information about members is sent to them.
- No other services receive your data. Transcription runs locally.

## Who can see it

- **Moderators** can see moderation history and the message log.
- **The host** has access to the bot's database and its error logs. Error logs can include usernames or IDs when something goes wrong.

Nobody else has access. Your data is never sold or shared.

## Your choices

- Remove your birthday with `/birthday remove`, and your saved colours with `/color unsave`.
- Leaving the server deletes your birthday, colour role and welcome records automatically.
- For anything else, such as a copy of what's stored about you or a request to delete it, contact **gellmannamnesia** on discord. Moderation records may be kept where they're needed to keep the server safe, for example a ban record.
