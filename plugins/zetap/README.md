# zetap for Claude

![zetap](assets/logo.png)

zetap is a platform for food creators: a recipe site behind the bio link and auto-replies that answer Instagram comments, Instagram DMs and messages to a Telegram bot. This plugin connects Claude to your zetap site through the zetap MCP server and adds five skills: setting up the site, adding and editing recipes, building auto-replies, analysing your Instagram and answering the people who wrote to you.

## What's inside

| Part                                         | What it does                                                                                                                                                             |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| zetap MCP server, https://mcp.zetap.shop/mcp | Sites, recipes and articles, products, the profile page, orders and payments, customers and chats, funnels, channel connections and your Instagram posts and statistics. |
| Skill recipe-site                            | Creates your recipe site or sets up an existing one: the name and bio on its page and the first recipes and articles.                                                    |
| Skill recipes                                | Turns your notes into recipes, edits ingredients and steps, adds photos, publishes changes and writes articles.                                                          |
| Skill auto-replies                           | Builds an auto-reply to a word in Instagram comments or DMs or in a Telegram bot, and fixes one that stopped.                                                            |
| Skill instagram-insights                     | Reads your posts, comments and statistics, shows what draws interest and plans content around your recipes.                                                              |
| Skill answer-customers                       | Drafts answers to the people waiting for you, sends the ones you approve, and sorts out orders that did not arrive.                                                      |

## Install

In Claude Code:

```
/plugin marketplace add flutchai/connectors
/plugin install zetap@flutch-connectors
```

Then type `/mcp`, pick zetap and sign in with the code sent to your email. In Claude on the web, desktop and mobile, add zetap from the Connectors directory. A guide with examples of what to ask is at https://zetap.shop/claude.

## Sign-in and your data

- You sign in with a code sent to your email, over OAuth 2.1. The first sign-in creates your zetap account, and then you can connect Instagram or do it later.
- The plugin runs no code on your computer: it has no hooks, scripts or local servers. Its skills are instructions for Claude, and Claude sends tool calls to mcp.zetap.shop over HTTPS.
- Every tool works inside your own store. Tools that change data or send messages are marked as such, so Claude can ask you before running them.
- Instagram is read only here: nothing is posted or deleted on your account.
- A Telegram bot is connected on a zetap page in your browser, so its token never goes through the chat.
- Privacy Policy: https://zetap.shop/privacy. Terms of Use: https://zetap.shop/terms.

## Support

Write to support@flutch.ai.

## License

MIT, see the LICENSE file.
