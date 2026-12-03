---
name: change-agent
description: "Changes a Flutch agent's prompt, model or tools through a new configuration and keeps the previous one for rollback. Also renames an agent or changes its welcome message. Use when the user wants to edit, tune or fix an existing Flutch agent, switch it to another model, add or remove a tool, or go back to an earlier version."
---

# Change an agent

Configurations are history. A change is a new configuration built from the live one and then activated, so the configuration before it stays as a rollback point.

## Steps

1. `agent_list` to find the agent. If several match, ask which one.
2. `agent_get`. When `systemManaged` is true, the agent's configuration cannot be changed: say so and stop.
3. The name, description, welcome message, avatar and the enabled flag live on the agent itself. Show the new values, then call `agent_update`. These need no new configuration.
4. For anything else, `agent_config_get_active` and copy its `graphSettings`. Change only what the user asked for:
   - another model: `model_search` for its `modelId`;
   - tools: `tool_catalog_search` for the exact names, then edit `availableTools`;
   - the prompt: edit the text and keep the rest of it as it was.
5. Show each change as the old value and the new one, and wait for a yes.
6. `agent_config_create` with the full edited `graphSettings`, the same `graphType` and a short name that says what changed. Then `agent_config_activate` with the new configId.
7. To compare before switching, run the agent's test cases on both configurations first (quality-review skill) and activate the better one.

## Roll back

`agent_config_list` shows the earlier configurations. `agent_config_activate` with the previous configId brings it back.

## Report

What changed, the new configId and the previous one.

## Notes

- `agent_config_update` only renames a draft or edits its notes. It does not change what the agent does.
- A change counts as made only after `agent_config_activate` returned success.
