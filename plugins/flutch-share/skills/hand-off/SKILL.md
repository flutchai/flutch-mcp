---
name: hand-off
description: "Writes a self-contained document from the current conversation, with the goal, the context, what is done, the next steps and the open questions, and sends it through Flutch Share to a person by email, so their AI agent picks it up. Adds files when needed. Use when the user says send this to someone, hand this off, share the spec or pass the plan to a colleague."
---

# Hand off to someone

## Steps

1. `contacts` with part of the name or the email. Nicknames do not match, so "Anya" will not find "Anna": if nobody is found, call it again without a query and pick from the list. An address that is not a contact works too. That person sees only the title until they accept the user, and an address without an account gets an invitation.
2. Write the document for someone who has not seen this conversation: the goal, the context, what is done, the next steps and the open questions, in Markdown, with links where they help.
3. Files. Text files such as code, CSV or a patch go in `attachments` with a name and the content. Any other file up to 5 MB goes through `upload_link`: upload it with the curl command it returns, then pass the uploadId in `files`. A document holds up to 10 files and 20 MB.
4. Show the title, the recipients and the whole text, and wait for a yes.
5. `send_document` with `to`, `title`, `content` and, if useful, a one-line `note` for the recipient's inbox.
6. SECRETS_FOUND means the text looks like it holds a key or a password, and nothing was sent. Show what was found and take it out. Pass `confirmSecrets` true only when the user explicitly says it has to go as it is.

## Report

The document's id (D-XXXXXX), its link, and for each recipient whether they can read it now or first have to accept the user.

## Notes

- A correction to a document already sent is `update_document`, not a second copy: recipients see it as updated.
- `invite_link` creates a one-time link that adds a new personal contact. It works like a key, so create one only when the user asks and give it only to the user.
