[Helptoad](../README.md) / Setup guide

# Set up Helptoad in your Discord server

You need to own the Discord server and have permission to connect the project. Helptoad runs as a hosted bot. You don't need to install software or provide a bot token.

## Before you connect

Choose one GitHub repository and one support channel. Helptoad can process messages in that channel and its threads without being mentioned. Start with a public project and a test channel that contains no sensitive information. Read [how Helptoad uses data](privacy.md) for the hosted service's age, location and content restrictions.

Tell members before turning it on. You can adapt this message for your channel.

> Helptoad uses our project on GitHub to help answer questions here. It can send messages and relevant log excerpts to an AI provider and summarize problems for the server owner. Please leave out personal details, private code and credentials. Start a message with `!ignore` to skip it. Use `/privacy` for details.

## Connect your project

1. [Add Helptoad to Discord](https://discord.com/oauth2/authorize?client_id=1586206286972981339&integration_type=0&scope=bot+applications.commands&permissions=274945084416). Choose your server, review the permissions and select **Authorize**. Helptoad doesn't request Administrator.
2. Choose **Set up** in the welcome message or run `/setup`. Select your support channel and paste your repository's GitHub URL. Leave **Branch or release** empty to use the default branch.
3. Review the AI provider and channel on the setup screen. Once the project says **Ready**, ask a question your documentation answers, such as “Which settings take effect after a reload?”
4. Check the reply against your docs. Run `/inbox` to see what Helptoad has picked up. A routine question may leave the inbox empty.

## Make it yours

Run `/setup` to change the channel, choose **Friendly** or **Professional**, set a name and picture, or turn on a weekly message about recurring reports. The server owner controls settings and inbox access.

For a private project, follow the GitHub connection prompts if available. Grant read access only to the selected repository. Answers can reveal project behavior, and relevant excerpts can reach the AI provider. Only connect content you are allowed to share. Never paste a password, API key or GitHub token into chat.

## Troubleshooting

| What you see | What to check |
| --- | --- |
| The welcome message is missing | Run `/setup` in a channel where the bot can respond. |
| Setup says you lack access | The Discord server owner needs to configure Helptoad. |
| The project won't open | Check the URL, repository access and selected branch or release. |
| The bot stays quiet | Check the project status, channel permissions and daily limits in `/setup`. Ask a specific project question in the selected channel. |
| You have a screenshot of an error | Paste the relevant lines or attach a sanitized text log. Helptoad currently skips the image itself. |

To remove your project, choose **Disconnect** in `/setup` before removing the bot. This deletes the project's stored conversations and inbox. Revoke any separate GitHub App access in [GitHub settings](https://github.com/settings/installations).

[Back to Helptoad](../README.md) · [Privacy and data controls](privacy.md)
