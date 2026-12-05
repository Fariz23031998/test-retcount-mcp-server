---
name: retcount-dish-recipes
description: >-
  Creates RetCount restaurant dishes and combo meals with correct product_type
  and recipe/combo positions. Use when creating menu dishes, recipe products,
  ingredients, combo meals, or sample restaurant catalog data via RetCount MCP.
---

# RetCount dish & recipe products

## Default product types

If a product is a dish, use the product type with-recipe by default, unless the user specifies otherwise or the product is a combo meal. For example, a combo meal such as Combo X Burger consists of Burger X, French Fries, and Coke.

| Kind | `product_type` | Notes |
|------|----------------|-------|
| Dish / prepared menu item | `recipe` | API value for with-recipe. Requires recipe positions. |
| Combo meal (bundle of sellable items) | `combo` | Components are finished products, not raw ingredients. |
| Ingredient / raw material / packaged drink bought as-is | `standard` | Used inside recipe or combo positions. |
| Non-inventory service | `service` | Only when the user asks for a service. |

Do **not** create dishes as `standard` unless the user explicitly asks.

## Recipe dishes

For products with recipe create their ingredients as a standard product and add it to the dish's recipe list.

### Workflow

1. Classify each item: dish → `recipe`, combo → `combo`, ingredient → `standard`.
2. Reuse existing matching ingredients via `db_query` before creating duplicates.
3. Create missing ingredients as `product_type: "standard"` (usually no menu price).
4. Create the dish as `product_type: "recipe"` with `positions` listing ingredients.
5. Prefer one `db_apply` batch with aliases (`$alias.id`) for FK wiring.

### Recipe `positions` shape

Recipe products require at least one position. **Each recipe position must contain exactly one ingredient** (`items` length = 1). Use one position per ingredient:

```json
{
  "name": "Борщ украинский",
  "description": "…",
  "product_type": "recipe",
  "category_id": "<uuid>",
  "product_units": [{ "unit_id": "<portion-uuid>", "is_base": true, "factor_to_base": 1 }],
  "prices": [{ "price_type_id": "<menu-price-type-uuid>", "amount": 52000 }],
  "positions": [
    { "name": "Свёкла", "items": [{ "product_id": "$beet.id", "quantity": 0.15, "unit_id": "<kg-uuid>" }] },
    { "name": "Капуста", "items": [{ "product_id": "$cabbage.id", "quantity": 0.1, "unit_id": "<kg-uuid>" }] },
    { "name": "Сметана", "items": [{ "product_id": "$sour_cream.id", "quantity": 0.03, "unit_id": "<kg-uuid>" }] }
  ]
}
```

Combo meals may put multiple finished products in one position's `items` array.

## Combo meals

Use `product_type: "combo"` when the item is a packaged set of finished sellable products.

Example — Combo X Burger = Burger X + French Fries + Coke:

1. Ensure each component exists (Burger X may itself be `recipe`; fries/coke may be `standard` or `recipe`).
2. Create the combo with `positions` whose items reference those products (qty usually `1` each).

```json
{
  "name": "Combo X Burger",
  "description": "Burger X, French Fries, and Coke",
  "product_type": "combo",
  "category_id": "<uuid>",
  "product_units": [{ "unit_id": "<portion-uuid>", "is_base": true, "factor_to_base": 1 }],
  "prices": [{ "price_type_id": "<menu-price-type-uuid>", "amount": 99000 }],
  "positions": [
    {
      "name": "Состав",
      "items": [
        { "product_id": "$burger.id", "quantity": 1, "unit_id": "<portion-uuid>" },
        { "product_id": "$fries.id", "quantity": 1, "unit_id": "<portion-uuid>" },
        { "product_id": "$coke.id", "quantity": 1, "unit_id": "<portion-uuid>" }
      ]
    }
  ]
}
```

## RetCount MCP notes

- Prefer `db_schema` / `db_query` / `db_apply` over ad-hoc `call_api`.
- `product_units` is required on create: include `unit_id`, `is_base`, `factor_to_base`.
- Create ingredients before the dish/combo in the same `operations` list; reference with `$alias.id`.
- Reasonable ingredient quantities when the user does not specify them; note assumptions briefly.
- Do not use `production_recipes` BOM docs for ordinary POS dish recipes — dish/combo composition belongs on the product `positions` list.
