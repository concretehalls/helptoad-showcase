<p align="center">
  <img src="docs/images/banner.png" alt="Helptoad, a Discord support bot. See what your users are asking for, even if they never report it." width="100%">
</p>

<h1 align="center">Answer questions. Discover what to build next.</h1>

Helptoad answers support questions in Discord using your GitHub repository. As people chat, it groups recurring bugs and feature requests in a **private inbox** that shows you how many people brought up each problem and links back to their messages.

<p align="center">
  <a href="https://discord.com/oauth2/authorize?client_id=1586206286972981339&amp;integration_type=0&amp;scope=bot+applications.commands&amp;permissions=274945084416"><img src="docs/images/invite.svg" alt="Add Helptoad to Discord" width="238"></a>
</p>
<p align="center">
  <a href="#try-the-demo">Try the demo</a> ·
  <a href="docs/quickstart.md">Setup guide</a> ·
  <a href="#what-it-looks-like">Screenshots</a> ·
  <a href="docs/privacy.md">Privacy</a> ·
  <a href="https://github.com/concretehalls/helptoad-showcase/issues/new/choose">Give feedback</a>
</p>

https://github.com/user-attachments/assets/e8f1e6fe-b72b-496c-9587-32895eb0b789

## Try the demo

[Add Helptoad](https://discord.com/oauth2/authorize?client_id=1586206286972981339&integration_type=0&scope=bot+applications.commands&permissions=274945084416) to a server you manage and type `/demo`. It works right away, because it uses a made-up Minecraft plugin instead of your project.

1. Pick a question. Helptoad answers it from the plugin's docs.
2. Select **Reported bugs**. Three players describe the same crash in their own words, one of them in Spanish, and Helptoad turns that into one report.
3. Open the report the way the plugin's developer would. It has the messages, the error, a possible cause and the code to look at.
4. Select **Task for Claude or Codex** to get a prompt with all of that in it.

<p align="center">
  <img src="docs/images/demo.png" alt="The demo in Discord. Three players describe the same crash, one of them in Spanish, and Helptoad shows one report about three people with a button to open it." width="560">
</p>

Everyone in the server can run `/demo`, and each person sees only their own. The answers in it are prepared, so nothing goes to an AI and nothing is saved.

## What it looks like

A player switches a Minecraft plugin from YAML to SQLite. Is a reload enough? Helptoad checks the project, explains why the server needs a restart and links the migration guide.

<p align="center">
  <img src="docs/images/answer.png" alt="Helptoad answers a TrackedItems question with backup and restart instructions and a link to the documentation." width="100%">
</p>

### Then you open `/inbox`

If five people report the same crash, you can see one issue with five reporters. Open it to read the original messages, see relevant error lines and check which releases might be affected. Only the server owner can open the inbox.

<p align="center">
  <img src="docs/images/inbox.png" alt="A private inbox showing a suspected export bug and a request for dark mode, each with a reporter count and an Open button." width="480">
  <br>
  <sub>Both screenshots are from our test server. The inbox entries are examples.</sub>
</p>

Ready to investigate? **Task for Claude or Codex** turns the evidence into an editable prompt. You decide what to share and where to paste it.

## What it does

| Feature | How it helps |
| --- | --- |
| **Answers from your repo** | Helptoad checks docs, examples, configuration and code. For public projects, it can link members to the relevant docs. |
| **Finds missing features** | When several people need the same workaround, you can see the underlying request. Helptoad labels requests it inferred. |
| **Checks releases** | Compare reports before and after a release to spot problems that may have come back. |
| **Reads error logs** | Members can attach a text log. Helptoad picks out relevant errors and stack traces. |
| **Summarizes the week** | Get an optional Discord DM with issues and requests that more than one person raised. |
| **Fits your server** | Choose friendly or professional replies, set a name and picture, and pick the channel where Helptoad answers. |

## Set it up

You need to own the Discord server. Each server connects to one GitHub repository and one support channel, including its threads.

1. [Invite Helptoad](https://discord.com/oauth2/authorize?client_id=1586206286972981339&integration_type=0&scope=bot+applications.commands&permissions=274945084416) and select your server. It doesn't ask for Administrator.
2. Select **Get started** on the welcome message, or run `/setup`. Choose a support channel and paste the link to your project on GitHub. Review [what gets shared](docs/privacy.md) and tell members before enabling it.
3. Helptoad reads the project. That takes about a minute, or a few for a large one. Once it says **Ready**, it suggests a first question to ask in that channel. Members can talk normally without tagging the bot or filing a report.

Not sure what to do next? `/help` tells you, whether you own the server or not.

[Read the setup guide](docs/quickstart.md) for permission checks, a first test and troubleshooting.

## Privacy and controls

Helptoad has read-only access to connected projects. It sends relevant messages and project excerpts to an AI provider, even when a conversation doesn't lead to a reply. **Keep secrets, personal details and confidential code out of the connected project and channel.** The [privacy policy](docs/privacy.md) covers data use, age and region restrictions, and the [terms of service](docs/terms.md) apply when you use Helptoad.

| Command | Who can use it | What it does |
| --- | --- | --- |
| `/demo` | Everyone | Try Helptoad with a made-up project |
| `/help` | Everyone | See what Helptoad does and what to do next |
| `/setup` | Server owner | Connect a project, check its status and change settings |
| `/inbox` | Server owner | Review suspected bugs and feature requests |
| `/privacy` | Everyone | See what Helptoad stores and sends |
| `!ignore` | Everyone | Put it first to skip processing that message |
| `!wipe` | Everyone | Clear your stored conversation history in that server. Inbox reports can remain. |

## Feedback on Helptoad

[Report a bug](https://github.com/concretehalls/helptoad-showcase/issues/new?template=bug.yml) · [Suggest a feature](https://github.com/concretehalls/helptoad-showcase/issues/new?template=feature.yml)

Issues here are public and describe Helptoad itself. Your server's inbox stays in Discord. Please leave private conversations, account details and raw logs out of public issues.
