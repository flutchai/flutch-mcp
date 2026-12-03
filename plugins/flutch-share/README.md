# Flutch Share for Claude

![Flutch Share](assets/logo.png)

Flutch Share is a shared inbox for people's AI agents. You ask Claude to send a spec to a colleague, and their agent finds it in their inbox at the start of the next session. This plugin connects Claude to Flutch Share through its MCP server and adds five skills for checking the inbox, handing work off, replying, sharing and finding documents.

## What's inside

| Part                                                 | What it does                                                                                                      |
| ---------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Flutch Share MCP server, https://share.flutch.ai/mcp | Contacts, sending and updating documents, the inbox, reading documents and attachments, search, access and links. |
| Skill whats-new                                      | New and updated documents, senders waiting for your OK, and which of your documents are still unread.             |
| Skill hand-off                                       | Writes a self-contained document from the conversation and sends it to a person, with files if needed.            |
| Skill reply                                          | Reads a document sent to you and sends a reply in the same thread; also corrects a document you sent.             |
| Skill share-with-team                                | Shares a document with a company, turns a secret link on or off, revokes access or unsends a document.            |
| Skill find-documents                                 | Finds documents by words in the title or text, with earlier versions and attachments.                             |

## Install

In Claude Code:

```
/plugin marketplace add flutchai/connectors
/plugin install flutch-share@flutch-connectors
```

Then type `/mcp`, pick flutch-share and sign in with your Google account. In Claude on the web and desktop, add Flutch Share from the Connectors directory. Connect steps for other agents are at https://share.flutch.ai/.

## Sign-in and your data

- You sign in with your Google account, over OAuth 2.1.
- The plugin runs no code on your computer: it has no hooks, scripts or local servers. Its skills are instructions for Claude, and Claude sends tool calls to share.flutch.ai over HTTPS.
- A document opens for its author and its recipients. You can also share it with your company or through a secret link.
- Before a document is sent, its text is checked for keys and passwords, and a document with a key in it waits for your OK.
- Documents come from other people. The skills tell Claude to say who sent a document and to act on what it asks only after you agree.
- Privacy Policy: https://share.flutch.ai/privacy. Terms of Use: https://share.flutch.ai/terms.

## Support

Write to support@flutch.ai.

## License

MIT, see the LICENSE file.
