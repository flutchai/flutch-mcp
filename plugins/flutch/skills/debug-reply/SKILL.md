---
name: debug-reply
description: "Finds out why a Flutch agent answered the way it did, from the conversation and the execution trace of the reply, and proposes a configuration fix. Use when the user asks why the agent said something, skipped a tool, gave a wrong answer, answered slowly or cost too much, or wants to see the trace of a reply."
---

# Debug a reply

## Find the reply

- From words in the reply: `search_messages`. From a person or a topic: `search_threads`.
- From an agent: `thread_list` with its agentId, or `trace_list` with `status` "error" for the runs that failed.

## Read what happened

1. `thread_export` for the conversation: every run's model calls and tool calls in order, with arguments and results. Often this is enough. `toolResults` "full" returns whole tool results, and `reasoning` true adds the model's thinking.
2. For one reply, take its messageId from `thread_messages` and call `trace_get`: model calls, tool calls, routing, duration and cost.
   - `includeExecutionFlow` true adds the node-by-node path.
   - `trace_node_events` with a node name returns the exact input and output of that node. It is large, so ask for one node at a time.
3. With a shell, every agent reply in `thread_messages` carries `traceUrl`, a signed link that works for one hour. Download it with curl and read the JSON with jq.
4. When the agent hands work to other agents, `thread_messages` with `includeSubagents` true nests their conversations under the reply that called them.

## Explain and fix

- Say what the agent received, what it decided and why, with the evidence: the conversation, the message and the step of the trace.
- Propose one concrete fix: a line in the prompt, a tool switched on or off, another model or temperature.
- The fix becomes a new configuration (change-agent skill) only after the user agrees.

## Notes

- Traces are kept for 7 days unless a Quality Control sample pins them. An older reply may have no trace.
- Cost per conversation is on `thread_get`, cost per reply in `trace_get`.
