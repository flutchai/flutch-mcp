---
name: share-with-team
description: "Changes who can open a Flutch Share document the user sent: shares it with every member of one of the user's companies, turns a secret link on or off, takes it away from some recipients, or deletes it for everyone. Use when the user asks to share a document with the team or the company, make or replace a link, remove someone's access, or unsend a document."
---

# Share with a company and manage access

Only the author changes who can open a document.

## Steps

1. `read_document` to check that the user sent it. The header lists the recipients, who opened it and who else can open it.
2. Share with a company: `contacts` shows colleagues with the company they come from, so check the exact company name. Then `set_access` with `team` set to that name. Every member of the company can then open it, outside their inbox.
3. Secret link: `set_access` with `link` "on" makes a link anyone can read without signing in, "new" replaces it so the old one stops working, and "off" turns it off. Make one only when the user asks.
4. Take it away from some recipients: `revoke_access` with their emails. Everyone else keeps it.
5. Unsend: `delete_document` deletes a document the user sent for everyone. A document the user received only leaves the user's own inbox.

Before each change, say what will change and wait for a yes. People who already opened the document have seen its text; the results of `revoke_access` and `delete_document` list them.

## Report

Who can open the document now.
