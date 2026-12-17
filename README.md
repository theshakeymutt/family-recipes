# Ollie's Kitchen (personal / family recipes)

Home recipe site for Ollie and family, built like the restaurant recipe book but kept completely separate.
Plain HTML/CSS/JS. `public/` is the whole site.

Live: https://theshakeymutt.github.io/family-recipes/ (public repo theshakeymutt/family-recipes; GitHub Actions deploys `public/` on every push to main).

## Publish
`tools/publish.sh my-recipe.json "Add my recipe"` adds or updates the recipe, rebuilds the site, regenerates every printable QR card (cards/<slug>.pdf and .png, also served at public/cards/), commits and pushes. Pages redeploys on its own.
`tools/publish.sh` with no file rebuilds everything and regenerates every card.
If a Pages deploy fails on GitHub's side, `gh run rerun <run-id> --failed -R theshakeymutt/family-recipes` fixes it.

Each recipe gets:
- a page at /r/<slug>.html with servings that scale every amount (add ?servings=6 to open it pre-scaled)
- a printable half-letter QR card, shown on a card page at /cards/<slug>.html (PDF and PNG next to it)

## Recipe JSON
Same shape as the restaurant site: `title`, `baseServings`, `ingredients` (qty number or null, unit tsp/tbsp/cup/lb/oz/clove or empty, optional `plural`, `note`, `metric`), `steps` ({title, detail}), optional `notes`, `equipment`, `time`, `category`, and `tags` (a list shown as badges and matched by search).

## Headings
`config.json` "categories": Soups, Breakfast, Dinner, Sandwiches, Salads, Desserts, Side Dishes, Sauces/Dressings (in that order). Every heading always shows; an empty one says "No recipes yet".
There is no "Other" heading, so every recipe needs a `category` that is one of these headings (capital letters don't matter). `tools/add_recipe.py` (and so `tools/publish.sh`) refuses a recipe whose category is missing or not in the list, and says which headings are allowed.

## Add a recipe button
`config.json` "add_recipe_email" sets the address for the "+ Add a recipe" mailto button (currently covekoala98+home@mail.grokbot.com). Set it to "" to remove the button. No email watching is set up for this site.

Needs python packages segno + reportlab (in /workspace/recipe-cards/.venv) and pdftoppm.
