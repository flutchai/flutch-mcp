---
name: instagram-insights
description: "Reads the creator's own Instagram through zetap: the profile, posts with captions, comments, and post and account statistics. Shows which topics and formats draw interest and plans content around the user's recipes and products. Use when the user asks how their account is doing, which posts work best or what people say under a post, or wants an account analysis or a content plan."
---

# Instagram account analysis

These tools only read. They do not post, edit or answer anything on Instagram.

## Pick the account

1. `ig_accounts` lists every connected Instagram with its followers and `hasInsights`. With more than one, pass the chosen `siteId` to every other Instagram tool, or `agentId` for an account that has no site.
2. No account yet, or statistics without permission: `channel_connect_link` with channel "instagram" gives the page to connect it or to reconnect it with the statistics permission.

## Read

3. `ig_account_info` for followers, posts and the bio.
4. `ig_media_list` for the posts with captions, type, date, likes and comments. For the best posts pass `sort` "top": it ranks across many posts and says how many it scanned. One page of recent posts is not a ranking.
5. `ig_media_insights` for each post that matters: reach, saves, shares and views. `ig_account_insights` with `period` "days_28" for reach, new followers and profile views.
6. `ig_media_comments` for what people ask and say under a post.

## Analyse

- Compare posts by reach, saves and shares against the follower count, and by format (reel, carousel, photo) and by topic.
- Name the topics and formats that draw the most interest, with the posts as evidence.
- For a content plan, tie each idea to a product or a free material from `list_products` and to the questions people ask in the comments. `author_context` gives the user's voice and real customer questions.

## Report

The numbers as the tools return them, the period, and how many posts the ranking covered. When statistics are not available, say so instead of estimating them.
