---
name: recipe-site
description: "Creates a zetap recipe site for a food creator or sets up an existing one: the site in the right language, the name and bio on its page, and the first recipes and articles. Checks which sites the user already has. Use when the user wants a recipe site, a website for their recipes, a page behind the bio link, a second site in another language, or asks what is on their site."
---

# Recipe site

## Ask first

- The name people should see on the site.
- The language of the site: Russian or English.
- Whether a site already exists, and which recipes should go on it first.

## Steps

1. `list_sites`. If the user already has a site, work with it and pass its siteId from then on. Create a new one only when the user wants a separate site, for example one in another language.
2. `site_create` with the agreed `name` and `language`. Keep the siteId it returns for every later call.
3. Draft the bio: one or two sentences about what the creator cooks and for whom, in the language of the site. Show the name and the bio and wait for a yes, then `page_update` with `displayName` and `bio` in one call.
4. `kb_list_articles` shows what is already on the site. For the first recipes, follow the recipes skill: search before creating, one `recipe_create` per recipe.
5. Free materials such as a checklist or a guide go in as articles with `article_create`; `showOnSite` true lists them on the site.

## Report

The site's name and link, the bio as published, and the recipes and articles on it now.
