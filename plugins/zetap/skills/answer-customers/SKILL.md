---
name: answer-customers
description: "Goes through the zetap conversations waiting for the creator's reply, finds the facts each answer needs in orders and products, drafts the answers and sends the ones the user approves. Also handles a buyer who paid and did not receive the purchase. Use when the user asks who is waiting, wants to answer customers, or says a buyer did not get what they paid for."
---

# Answer customers

## Steps

1. `threads_waiting`. If nobody is waiting, say so and stop.
2. For each conversation, read the last message and find the facts the answer needs:
   - the person: `contacts_find`, then `contact_get` for their orders and conversations, and `contact_timeline` for their history;
   - an order they mention: `order_get`;
   - a product or a recipe they ask about: `get_product_details` or `recipe_search`;
   - what was said before on the subject: `search_messages`.
3. Draft a short answer for each, as the user and in the customer's language. Where a fact is missing, say what is missing instead of making it up.
4. Show all drafts together (who wrote, what they asked, the answer) and wait for a decision on each one.
5. Send only the approved answers, with the approved text: one `thread_reply` per conversation. Links to the user's products and orders go in `attachments`, so the buyer opens their own purchase. Ask whether each conversation goes back to the store's assistant (`return_to_ai`).

## Paid but did not receive it

1. `orders_find` by the buyer, or `contact_get`, then `order_get`. Check the payment and the delivery status.
2. Most products unlock the moment the order is completed. Products that give access to a Telegram channel or group have a separate delivery step that can fail.
3. `order_redeliver` runs that delivery again. Ask the user first.
4. `order_gift` gives a product without payment. Use it only when the user asks for it.

## Report

Who got an answer, who is still waiting, and any order that needs the user's attention.
