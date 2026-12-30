[Helptoad](../README.md) / Privacy policy

# Privacy policy

Last updated December 29, 2026

Helptoad is a free Discord bot, run by [concretehalls](https://github.com/concretehalls). This page says what it reads and stores, who receives it, and how to have it deleted. The [terms of service](terms.md) cover the rest.

## What it reads

The server owner connects one GitHub project and chooses one support channel. Helptoad reads the messages in that channel and its threads, even when it doesn't reply. `/privacy` in Discord shows which channel that is and which company runs the AI.

If the owner turns on screenshots, Helptoad also reads PNG, JPG and WebP pictures in that channel, and `/privacy` says so. They are off at first. While they are off, Helptoad doesn't open pictures.

Discord also delivers messages from the other channels that Helptoad can see. It ignores them and stores nothing, unless somebody mentions it. Then it says where to ask, and doesn't store that message either.

Before a project is connected, Helptoad doesn't store any messages. `/demo` runs on prepared examples at any time. It doesn't use an AI provider, read your server or save what you select.

## What it stores

| What | Why | How long |
| --- | --- | --- |
| Recent messages in the support channel and Helptoad's replies. It removes secrets, email addresses and IP addresses that it recognizes. | To follow the conversation | 30 days after your last message, or until you send `!wipe` |
| Short notes about your problem, such as your version, error lines, the docs that answered it and whether you wrote that it's solved | To follow the conversation | The same |
| From an attached log: the type of file, the relevant error lines and stack traces | To find the cause | The same |
| From a screenshot, if the owner turned them on: a short description and the text that matters, without the private details that Helptoad recognizes. It never stores the picture. | To find the cause | The same |
| Your Discord ID, only as a keyed hash that differs in every server | To count people, and to find your messages when you send `!wipe` | As long as the entry it belongs to |
| Reports in the inbox: a summary, evidence such as what a screenshot shows, links to the messages, and whether each person wrote that it's solved for them | So the server owner can fix the problem or improve the docs | Until the owner disconnects the project |
| Settings, a copy of the project's files and releases, and where Helptoad posted its welcome message | To answer questions | Until the owner disconnects the project |
| Technical logs with the IDs of servers, channels and messages, the names of connected projects, times and errors. They contain no message text. | To find faults | Up to 7 days |

30 days after somebody removes Helptoad from a server, it deletes everything it stored for that server.

## Who receives it

- **Discord** carries all messages and replies. Everybody who can open the support channel can read the answers.
- **The server owner** can open the inbox, see which questions are still open with a link to the message, and get a weekly summary as a direct message. The owner can also copy a report as a task for Claude or Codex, and decides where to paste it.
- **The AI provider** receives the recent conversation, up to six messages that others wrote in the same channel in the 15 minutes before, the notes about the problem, short summaries of similar reports and of similar questions from the last 30 days, and matching parts of the project. If the owner turned on screenshots, it receives those too. Helptoad uses Google Gemini on the free plan. [Google's terms](https://aistudio.google.com/docs/terms) let Google use all of this, and the answers, to improve its products and develop its AI, and people may read it.
- **GitHub** gives Helptoad read-only access to the connected project. It doesn't receive your messages.
- **Railway** hosts Helptoad and its database in the United States, and [encrypts what it stores](https://docs.railway.com/enterprise/security).

Before a screenshot goes to the AI provider, Helptoad looks for passwords, keys, email addresses, IP addresses and user folders in it on its own server, and covers what it finds. It can miss details, and names stay visible. If it finds a private key or can't check the picture, it doesn't send it.

Helptoad doesn't sell data or show ads. Nobody else receives your data, unless the law requires it.

## What you can do

- Start a message with `!ignore`, and Helptoad doesn't store it or send it to the AI. Other people can still see it in Discord.
- Send `!wipe` by itself in the support channel to delete your stored conversations and notes in that server. Reports in the inbox can remain.
- Keep passwords, tokens, personal data and private code out of support messages and screenshots. The automatic filter can miss details. For errors, share the relevant lines, or crop the screenshot to the part with the problem.
- To see, correct or delete anything else about you, including a report, [ask for a private contact](https://github.com/concretehalls/helptoad-showcase/issues/new?template=contact.yml). The request and your GitHub username are public, so leave out the details until you get a reply.

None of this deletes messages in Discord itself, or copies that other services already have.

## If you own the server

- Tell members about Helptoad before you connect a project. The [setup guide](quickstart.md#before-you-connect) has a text for that.
- Connect only what you are allowed to share. Answers can reveal details of a private project.
- Before you turn on screenshots, tell members that their pictures go to Google too. Google's terms for the free plan say not to send sensitive, confidential or personal information.
- **Disconnect** in `/setup` deletes the project, the conversations and the inbox at once. Access to a private repository ends in your [GitHub settings](https://github.com/settings/installations).

## Age and region

Google sets limits for its AI. Use Helptoad only for professional or business purposes in communities for adults 18 and older. Don't turn it on where minors are likely to use it. Use it only in [supported regions](https://aistudio.google.com/docs/available-regions). The free plan doesn't cover the European Economic Area, Switzerland and the UK, so don't use Helptoad for people there. See [Google's Gemini API terms](https://aistudio.google.com/docs/terms).

## Changes

When this policy changes, so does the date at the top. The [earlier versions](https://github.com/concretehalls/helptoad-showcase/commits/main/docs/privacy.md) stay available.

[Back to Helptoad](../README.md) · [Terms of service](terms.md) · [Setup guide](quickstart.md)
