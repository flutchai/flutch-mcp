---
name: build-agent
description: "Creates a customer-facing AI agent on Flutch from a goal, or changes an existing one, through configurations that stay as history: picks a graph and a model, drafts the prompt and tools with the user, activates a new configuration and keeps the previous one for rollback. Use when the user asks to make, set up, edit, tune or fix an agent, bot or assistant on Flutch, switch its model, add or remove a tool, rename it, or go back to an earlier version."
---

# Build or change an agent

Configurations are history. Every change to what an agent does is a new configuration built from the live one and then activated, so the one before it stays as a rollback point. A step counts as done only after its tool returned success.

## Create a new agent

Ask first what the agent is for and who writes to it, where it talks to people (a Telegram bot, Instagram DMs and comments, or the web chat), and a model if the user has one in mind.

1. `graph_catalog_list` (with `search` when the list is long) and pick the graph; a chat agent with tools usually fits the simple graph. `graph_catalog_get` shows the settings a graph takes.
2. `model_search` with `modelName` or `provider`; take `modelId` from the row marked `preferred`. A provider string such as anthropic/claude is not a modelId.
3. For tools, `tool_catalog_search` with a word from the task. Each result carries `addToConfig`, the entry for `availableTools`. A tool with `requiresCredentials` needs an account or a key saved in the console first.
4. Show a draft: the name, the graph, the model, the prompt written from the goal and the tools. Wait for a yes.
5. `agent_create` with `graphType` and `name`; it returns the agentId and a default configuration.
6. `agent_config_get_active`, copy its `graphSettings`, set the agreed prompt, `modelId` and `availableTools`, then `agent_config_create` with the full `graphSettings` and `agent_config_activate` with the new configId.
7. `agent_channel_connect_link` with the agentId and the channel. Give the user the URL: bot tokens and keys are typed on that page in the browser, never in the chat.

## Change an existing agent

1. `agent_list`, then `agent_get`. When `systemManaged` is true, the configuration cannot be changed: say so and stop.
2. The name, description, welcome message, avatar and enabled flag live on the agent itself: show the new values, then `agent_update`. No new configuration is needed.
3. For anything else, `agent_config_get_active` and copy its `graphSettings`. Change only what the user asked for: another model (`model_search`), tools (`tool_catalog_search`, then edit `availableTools`), or the prompt (keep the rest of the text as it was).
4. Show each change as the old value and the new one, and wait for a yes.
5. `agent_config_create` with the full edited `graphSettings`, the same `graphType` and a short name that says what changed; then `agent_config_activate`. To compare before switching, run the agent's test cases on both configurations first (quality-review skill).
6. Roll back: `agent_config_list` shows earlier configurations; `agent_config_activate` with the previous configId brings it back.

## Report

The agent's name and id, the graph, the model, the enabled tools, the active configId and the previous one, and what is left in the console (usually the channel credentials).

## Notes

- `availableTools` is a list of objects with `name` and `enabled`, as `addToConfig` gives them, not a list of names.
- `agent_config_update` only renames a draft or edits its notes; it does not change what the agent does.
- To try the agent before real people write to it, run test cases (quality-review skill): they run on the web channel and reach nobody.
