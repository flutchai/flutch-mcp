# Flutch connectors

Plugins that connect Claude to Flutch products. Each plugin points Claude at one remote MCP server run by SAB Core LLC and adds skills: short instructions that teach Claude the jobs people do there most. A plugin contains a manifest, a `.mcp.json` with one remote server, skills, a README, an icon and a license; nothing runs on your computer.

## Plugins

| Plugin                               | Server                      | For                                                                | Skills                                                                   |
| ------------------------------------ | --------------------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| [flutch](plugins/flutch)             | https://mcp.flutch.ai/mcp   | Developers and teams who build customer-facing AI agents on Flutch | create-agent, change-agent, debug-reply, quality-review, inbox-digest    |
| [flutch-share](plugins/flutch-share) | https://share.flutch.ai/mcp | People who pass specs, plans and research between their AI agents  | whats-new, hand-off, reply, share-with-team, find-documents              |
| [zetap](plugins/zetap)               | https://mcp.zetap.shop/mcp  | Food creators with a recipe site on zetap                          | recipe-site, recipes, auto-replies, instagram-insights, answer-customers |

## Install

In Claude Code, add this repository as a marketplace and install the plugin you need:

```
/plugin marketplace add flutchai/connectors
/plugin install flutch@flutch-connectors
/plugin install flutch-share@flutch-connectors
/plugin install zetap@flutch-connectors
```

Then type `/mcp`, pick the server and sign in: an email code for Flutch and zetap, a Google account for Flutch Share. Each server is a plain remote MCP server, so any MCP client can use it without the plugin; connect steps are at https://mcp.flutch.ai/, https://share.flutch.ai/ and https://mcp.zetap.shop/.

In Grok Build (formerly Cursor), the same repository works as a plugin marketplace: install the plugins from the directory, or copy a plugin folder to `~/.cursor/plugins/local` and reload. Each plugin's `mcp.json` points at its remote server.

## Sign-in and your data

- You sign in over OAuth 2.1. No plugin asks for keys or tokens; channel tokens for Flutch and zetap are typed on a page in your browser.
- A plugin runs no code on your computer: no hooks, scripts, binaries or local servers. Its only network destination is its own MCP server over HTTPS.
- Every tool carries a title and a read-only or destructive mark, so the agent can ask you before a change.
- Privacy and terms: Flutch https://flutch.ai/privacy and https://flutch.ai/terms; Flutch Share https://share.flutch.ai/privacy and https://share.flutch.ai/terms; zetap https://zetap.shop/privacy and https://zetap.shop/terms.

## Support

Write to support@flutch.ai.

## License

MIT, see [LICENSE](LICENSE).
