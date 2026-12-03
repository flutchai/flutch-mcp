# Flutch for Claude

![Flutch](assets/logo.png)

Flutch is the developer platform for customer-facing AI agents. This plugin connects Claude to your Flutch workspace through the Flutch MCP server and adds five skills for the work people do there most: creating an agent, changing it safely, debugging a reply, measuring quality and answering the conversations an agent handed to a person.

## What's inside

| Part                                         | What it does                                                                                                                                                           |
| -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Flutch MCP server, https://mcp.flutch.ai/mcp | Agents and their configurations, channel settings, conversations, contacts, funnels, traces, Quality Control, usage and knowledge bases (read only) of your workspace. |
| Skill create-agent                           | Creates an agent from a goal: graph, model, prompt and tools, an active configuration and the page where its channel is connected.                                     |
| Skill change-agent                           | Changes the prompt, model or tools through a new configuration and keeps the previous one for rollback.                                                                |
| Skill debug-reply                            | Finds out why an agent answered the way it did from the conversation and the trace, and proposes a fix.                                                                |
| Skill quality-review                         | Criteria, an LLM judge, test cases on one or more configurations and scored samples of real conversations.                                                             |
| Skill inbox-digest                           | Who is waiting for a person, what people ask, which replies failed, and answers that you approve before they go out.                                                   |

## Install

In Claude Code:

```
/plugin marketplace add flutchai/connectors
/plugin install flutch@flutch-connectors
```

Then type `/mcp`, pick flutch and sign in with the code sent to your email. In Claude on the web and desktop, add Flutch from the Connectors directory. Connect steps for every client, and the live list of tools, are at https://mcp.flutch.ai/.

## Sign-in and your data

- You sign in with a code sent to your email, over OAuth 2.1. If you are new to Flutch, the first sign-in creates your workspace.
- The plugin runs no code on your computer: it has no hooks, scripts or local servers. Its skills are instructions for Claude, and Claude sends tool calls to mcp.flutch.ai over HTTPS.
- Every tool works inside your own workspace. Tools that change data are marked as such, so Claude can ask you before running them.
- Bot tokens and API keys are typed in the Flutch console, never in the chat.
- Privacy Policy: https://flutch.ai/privacy. Terms of Use: https://flutch.ai/terms.

## Support

Write to support@flutch.ai.

## License

MIT, see the LICENSE file.
