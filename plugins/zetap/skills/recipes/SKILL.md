---
name: recipes
description: "Adds, edits and publishes recipes and articles on a zetap recipe site: turns the creator's notes into a recipe with ingredients and steps, fixes a recipe that is already there, adds photos, and publishes the changes. Use when the user wants to add a recipe, change ingredients or steps, add a photo, publish an edit, or write an article or a checklist for their site."
---

# Recipes and articles

## Add a recipe

1. `recipe_search` with the recipe's name or main ingredient. If a similar recipe exists, show it and ask whether to change it instead.
2. Turn the user's notes into a draft: the title, two or three sentences of introduction, ingredient sections with amounts and units, steps grouped into stages, and the servings and time if the user gave them. Keep the user's own wording and facts; do not add amounts or times they did not write. Show the draft and wait for a yes.
3. `recipe_create` with the agreed fields, one call per recipe. Give each ingredient by name in `ingredientName`; the site finds or creates it.
4. A photo from a link: `media_upload_from_url`, then pass its url as `coverImage`. A photo on the user's phone: `media_upload_link` gives a page to upload it, and `media_upload_status` returns the file once it is there.

## Change a recipe

1. `recipe_get` reads the recipe in full.
2. `recipe_update` with only the fields that change, all in one call. Ingredients and instructions are replaced as a whole, so send the full sections, and carry over each step's images and videos from `recipe_get`.
3. The change lands in the draft. Ask whether to publish it now, then `recipe_publish`: it also publishes anything else saved in the draft.

## Articles

`article_create` for a post or a checklist in markdown; `showOnSite` true lists it on the site, otherwise it is reachable only by its link. `article_update` changes it, and `article_delete` removes it after the user confirms.

## Report

The titles, links and status of what was created or changed: published, or saved in the draft.
