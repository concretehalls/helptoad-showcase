[Helptoad](../README.md) / Privacy and data controls

# What Helptoad reads and shares

Helptoad can process messages in the connected channel and its threads even when it doesn't reply. Use `/privacy` in Discord to check the configured channel and AI provider. It also handles commands and setup interactions elsewhere in the server. If you mention it in another channel, it says where to ask and doesn't store your message.

Before a project is connected, Helptoad doesn't store any messages. It only responds to commands, buttons and mentions. `/demo` runs on prepared examples at any time. It doesn't use an AI provider, read your server or save what you select.

## Before you post

- Start a message with `!ignore` to skip Helptoad's storage and AI processing for that message. Other people can still see it in Discord.
- Keep passwords, tokens, personal data, confidential code and private logs out of support messages and connected projects. Automatic filtering can miss details.
- For errors, share the relevant lines from a sanitized text log. Avoid uploading full logs.

## Where the information goes

**Discord** hosts messages and replies. Anyone with access to a conversation can read the answers. The server owner can open a private inbox with summaries, message links, counts and evidence. Optional weekly DMs list recurring reports. A task prepared for Claude or Codex goes to the owner to review and copy.

**GitHub** provides read-only access to the connected project. Helptoad indexes project files and releases to look up answers. It cannot push changes or open GitHub issues on your behalf. Connecting a private repository can expose project details in replies.

**The AI provider** can receive the current message, conversation context, case notes, relevant errors, similar reports and excerpts from project files. The hosted bot uses Google Gemini. On the unpaid tier, Google can use inputs and outputs for product improvement and people may review them.

Use this service for professional or business purposes in communities for adults 18 and older. Don't enable it where minors are likely to use it. Use only [supported regions](https://ai.google.dev/gemini-api/docs/available-regions). Unless paid access is confirmed, exclude the European Economic Area, Switzerland and the UK. See [Google's Gemini API terms](https://ai.google.dev/gemini-api/terms).

## What stays after a conversation

The hosted service stores project settings, the repository index, conversation history, case notes and inbox items. It also remembers where it posted its welcome message. For attached logs, it retains the file type, relevant error lines and stack frames. It uses a server-specific hash to count reporters. Links and message content may still identify people.

- **Conversation history and case notes** are scheduled for removal after 30 days of inactivity. Send `!wipe` by itself in the support channel to clear your own stored conversations in that server sooner.
- **Inbox items** can outlast a conversation. Reports, message links and reporter counts can remain after `!wipe`. Ask the server owner to review any sensitive report.
- **Server owners** can use **Disconnect** in `/setup` to remove the connected project, conversations and inbox. Do this before removing the bot. Revoke GitHub access separately in [GitHub settings](https://github.com/settings/installations).

These controls don't erase Discord messages or copies already processed by other services.

## Need help with your data?

[Request a private contact method](https://github.com/concretehalls/helptoad-showcase/issues/new?template=contact.yml) for access, corrections or deletion. The request and your GitHub username will be public. Leave out all details until the maintainer provides a private way to follow up.

[Back to Helptoad](../README.md) · [Setup guide](quickstart.md)
