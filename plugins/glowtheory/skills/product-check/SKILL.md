---
name: product-check
description: Check whether a skincare product fits the user's skin, concerns and current routine, from a photo, a link, a name or an ingredient list, and save it to their GlowTheory shelf or shopping list if they want. Use when they ask "should I buy this?", "will this work for me?", share a product photo, or ask about one ingredient.
---

# Product check

1. Get the product details. From a photo, read the brand, name, product type and the ingredient list. If the ingredients aren't visible, ask for the back of the bottle or look the product up.
2. Call `analyze_product_for_me` with what you have.
3. For a question about one ingredient, call `explain_ingredient_for_me` instead.
4. Answer: does it fit their concerns, does it clash with anything in their routine, do they already own something that does the same job. End with a clear yes, maybe or skip and one line of why.
5. Ask before saving. If they own it, use `add_to_shelf`. If they want to buy it, use `add_to_shopping_list`.
6. If they want alternatives, call `search_products`. Catalog prices may be out of date and it has no sale data, so never call something discounted.
