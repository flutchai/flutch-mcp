---
name: inbox-digest
description: "Reads the conversations of a Flutch workspace: who is waiting for a person, what people ask the agents and which replies failed. Drafts answers and sends the ones the user approves. Use when the user asks who is waiting, what customers ask, wants to catch up on conversations, or wants to answer a conversation that an agent handed over to a human."
---

# Inbox digest and answers

## Who is waiting

1. `threads_waiting`: the conversations handed over to a person, with the channel, a preview of the last message and how long each has waited. An empty list means nobody is waiting.
2. `thread_messages` for each one that needs an answer. `thread_get` adds the contact, the channel, the state and the cost.

## What people ask

3. `usage_summary` with `period` "7d". Its per-agent table shows which agents had requests this week. `thread_list` for those agents, then `thread_messages` for the conversations that matter.
4. `trace_list` with `status` "error" and `startDate` a week ago for the replies that failed.
5. `search_messages` finds a phrase across all conversations, `search_threads` a person or a topic.

## Answer

6. Draft an answer for each waiting conversation, in the customer's language, and show the drafts together: who wrote, what they asked, the answer.
7. Send only the answers the user approved, with the approved text: one `thread_reply` per conversation. The message reaches the person's channel at once.
8. Ask whether the conversation goes back to the agent. `return_to_ai` true hands it back after the reply goes out; without it the conversation stays with the team.

## Report

Who got an answer, who is still waiting and since when, what people ask most, and which replies failed.

## Notes

Conversation states: current (the agent answers), escalated (waiting for a person), expired and archived.
