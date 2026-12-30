[Helptoad](../README.md) / Setup guide

# Set up Helptoad in your Discord server

You need to own the Discord server and have permission to connect the project. Helptoad runs as a hosted bot. You don't need to install software or provide a bot token.

## Before you connect

Choose one GitHub repository and one support channel. Helptoad can process messages in that channel and its threads without being mentioned. Start with a public project and a test channel that contains no sensitive information. Read the [privacy policy](privacy.md) for the hosted service's age, location and content restrictions.

Tell members before turning it on. You can adapt this message for your channel.

> Helptoad uses our project on GitHub to help answer questions here. It can send messages and relevant log excerpts to an AI provider and summarize problems for the server owner. Please leave out personal details, private code and credentials. Start a message with `!ignore` to skip it. Use `/privacy` for details.

## Look around first

Type `/demo` in any channel after you add Helptoad, or select **Try demo** on its welcome message. It shows a support channel, the reports and the owner's inbox of a made-up Minecraft plugin. You can click through it as often as you like. Only you see it, and it doesn't change anything in your server. To leave, dismiss the message.

`/help` explains the features and commands, and what the next step is for you.

## Connect your project

1. [Add Helptoad to Discord](https://discord.com/oauth2/authorize?client_id=1586206286972981339&integration_type=0&scope=bot+applications.commands&permissions=274945084416). Choose your server, review the permissions and select **Authorize**. Helptoad doesn't request Administrator.
2. Run `/setup` to see which AI provider answers and what it receives. Then select **Get started** there or on the welcome message.
3. Choose your support channel and paste the link to your project on GitHub. Any link into the project works. Helptoad uses its default branch.
4. Wait while Helptoad reads the project. That takes about a minute, or a few for a large one, and it shows how far it is. Once it says **Ready**, ask the question it suggests, or another one that your documentation answers. An answer takes 10 to 30 seconds, and Discord shows that Helptoad is typing.
5. Check the reply against your docs. Run `/inbox` to see what Helptoad has picked up. A routine question may leave the inbox empty.

If something goes wrong on the way, Helptoad says what it needs. Select **Try again** to go on with what you already entered.

You don't have a project at hand? Any public repository on GitHub works for a test, even this one: `https://github.com/concretehalls/helptoad-showcase`.

## Make it yours

Run `/setup` to change the channel, branch or release, choose **Friendly** or **Professional**, set a name and picture, or turn on a weekly message about recurring reports. The server owner controls settings and inbox access.

For a private project, follow the GitHub connection prompts if available. Grant read access only to the selected repository. Answers can reveal project behavior, and relevant excerpts can reach the AI provider. Only connect content you are allowed to share. Never paste a password, API key or GitHub token into chat.

## Troubleshooting

| What you see | What to check |
| --- | --- |
| The welcome message is missing | Run `/help` in any channel. It has the same buttons. |
| "The application did not respond" | Try again in a few minutes. Discord sometimes turns away the hosting service that Helptoad runs on. If its status in the member list says it can't answer at the moment, it comes back by itself, which can take a few hours. |
| Setup says you lack access | The Discord server owner needs to configure Helptoad. |
| The project won't open | Check the link for typos. If the project is private, select **It's private** and follow the steps. For another branch or release, use **Change project** in `/setup`. |
| The bot stays quiet | An answer can take half a minute. If none comes, mention Helptoad, and it says which channel it answers in. Ask a specific project question there. The server owner can check the project status, channel permissions and daily limits in `/setup`. |
| You have a screenshot of an error | Paste the relevant lines or attach a sanitized text log. Helptoad opens pictures only if the server owner turned on screenshots in `/setup`. |

To remove your project, choose **Disconnect** in `/setup` before removing the bot. This deletes the project's stored conversations and inbox. If you only remove the bot, it deletes them 30 days later. Revoke any separate GitHub App access in [GitHub settings](https://github.com/settings/installations).

[Back to Helptoad](../README.md) · [Privacy policy](privacy.md) · [Terms of service](terms.md)
