---
name: create-agent
description: "Creates a customer-facing AI agent on Flutch from a goal. Picks a graph and a model, drafts the prompt and the tools with the user, makes the configuration live and gives the page where the agent's channel is connected. Use when the user asks to make, set up or launch a new agent, bot or assistant on Flutch, for example a support agent for a Telegram bot or a sales assistant for Instagram DMs."
---

# Create an agent

The result is a live agent: created from a graph in the catalog, with an active configuration that holds its prompt, model and tools, and a link to the console page where its channel is connected.

## Ask first

- What the agent is for and who writes to it. This shapes the prompt.
- Where it talks to people: a Telegram bot, Instagram DMs and comments, or the web chat.
- A model, if the user already has one in mind.

## Steps

1. `graph_catalog_list` (with `search` when the list is long) and pick the graph. A chat agent with tools usually fits the simple graph. `graph_catalog_get` shows the settings a graph takes.
2. `model_search` with `modelName` or `provider`. Take `modelId` from the row marked `preferred`. A provider string such as anthropic/claude is not a modelId.
3. If the agent needs tools, `tool_catalog_search` with a word from the task. Each result carries `addToConfig`, the entry that goes into `availableTools`. A tool with `requiresCredentials` needs an account or a key saved in the console before it works.
4. Show the user a draft: the name, the graph, the model, the prompt written from the goal and the tools. Wait for a yes.
5. `agent_create` with `graphType` and `name`. It returns the agentId and creates a default configuration.
6. `agent_config_get_active` for that default configuration. Copy its `graphSettings` and set the agreed prompt, `modelId` and `availableTools`.
7. `agent_config_create` with the full `graphSettings`, then `agent_config_activate` with the new configId. From now on the agent answers with this configuration.
8. `agent_channel_connect_link` with the agentId and the channel. Give the user the URL: bot tokens and keys are typed on that page in the browser, not in the chat.

## Report

The agent's name and id, the graph, the model, the enabled tools, the active configId, and what is left in the console (usually the channel credentials).

## Notes

- `availableTools` is a list of objects with `name` and `enabled`, as `addToConfig` gives them, not a list of names.
- A step counts as done only after its tool returned success.
- To try the agent before real people write to it, run test cases with the quality-review skill: they run on the web channel and reach nobody.
