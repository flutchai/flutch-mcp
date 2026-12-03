---
name: auto-replies
description: "Builds and fixes zetap auto-replies in Instagram and Telegram: answers to Instagram comments and DMs or to messages to a Telegram bot. Someone comments a word under a post and gets a DM with a recipe or a guide, optionally only after they follow, with follow-up messages later. Use when the user wants a keyword reply, an auto-reply, a comment-to-DM funnel or a Telegram bot link, or asks why one stopped sending."
---

# Auto-replies in Instagram and Telegram

## Ask first

- The word or words people comment or write.
- What the message gives: a recipe, an article, a link or a product.
- Whether only followers should get it.

## Build from a template

1. `channels_status`. A funnel needs its channel connected. If Instagram or the Telegram bot is missing, `channel_connect_link` gives the page where the user connects it; the bot token is typed there, not in the chat.
2. `funnel_list` to see the existing funnels and avoid a trigger word that is already taken.
3. Find the material: `list_products`, `recipe_search` or `kb_list_articles`.
4. `author_context` before writing any text. It returns the user's own past messages, the facts of their products and real customer questions, so the copy sounds like the user and states true facts.
5. Pick the template:
   - comment_to_dm: a comment with the word gets a direct message;
   - comment_to_dm_subgate: the same, but people who do not follow get a message with a button that checks the follow again and then delivers;
   - dm_autoreply: a word written in Direct gets an answer in Direct;
   - telegram_keyword: a word written to the bot gets an answer;
   - telegram_start: a t.me link with a start keyword opens the bot and gets a message.
6. Draft the texts: the DM, three to five public replies under the comment (Instagram hides identical replies), and for followers only, the message to people who do not follow yet and its button label. Show the draft and wait for a yes.
7. `funnel_create_from_template` with the agreed `template`, `name`, `triggerWords`, `dmText`, `commentReplyVariants` and `productId`, plus `notSubscribedText` and `btnText` for the follower check. `followUps` adds later messages, each after its own `delaySeconds`; on Instagram keep them within 24 hours. `telegram` hands the person over to the bot, where that limit does not apply.
8. A warning in the result means the funnel exists but cannot run yet, usually because the channel is not connected. Pass it on.

## Fix a funnel that stopped

1. `funnel_get` shows each step with `reached30d`, the number of people who reached it in 30 days; the first step at 0 after a busy one is where people stop. `linkWarnings` names links that never run.
2. Change the text of one step with `funnel_update_step`; pause or resume with `funnel_update`. For steps, buttons and triggers, `campaign_get_workflow` gives the ids, then `campaign_node_update`, `campaign_node_link` or `campaign_trigger_update` change one thing per call.
3. People who missed a step: `funnel_resend_step` with `dryRun` true lists who would get it and who cannot. Run it without `dryRun` only after the user agreed to that list, because it messages real people.

## Report

The funnel's name, its trigger words, what the message sends, and any warning from the result.
