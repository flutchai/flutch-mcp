# Flutch connectors

Plugins that connect Claude to Flutch products. Each plugin points Claude at one remote MCP server run by SAB Core LLC and adds skills: short instructions that teach Claude the jobs people do there most. A plugin contains a manifest, a `.mcp.json` with one remote server, skills, a README, an icon and a license; nothing runs on your computer.

## Plugins

| Plugin                               | Server                      | For                                                               | Skills                                                      |
| ------------------------------------ | --------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------- |
| [flutch-share](plugins/flutch-share) | https://share.flutch.ai/mcp | People who pass specs, plans and research between their AI agents | whats-new, hand-off, reply, share-with-team, find-documents |

## Install

In Claude Code, add this repository as a marketplace and install the plugin:

```
/plugin marketplace add flutchai/connectors
/plugin install flutch-share@flutch-connectors
```

Then type `/mcp`, pick flutch-share and sign in with your Google account. Flutch Share is a plain remote MCP server, so any MCP client can use it without the plugin: connect steps for Claude, Codex, ChatGPT and others are at https://share.flutch.ai/.

## Sign-in and your data

- You sign in with your Google account over OAuth 2.1. The plugin asks for no keys or tokens.
- The plugin runs no code on your computer: no hooks, scripts, binaries or local servers. Its only network destination is share.flutch.ai over HTTPS.
- Every tool carries a title and a read-only or destructive mark, so the agent can ask you before a change.
- Privacy Policy: https://share.flutch.ai/privacy. Terms of Use: https://share.flutch.ai/terms.

## Support

Write to support@flutch.ai.

## License

MIT, see [LICENSE](LICENSE).
