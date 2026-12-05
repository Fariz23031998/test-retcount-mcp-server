# RetCount MCP — dish & product creation notes

Failures and inconveniences observed while creating sample restaurant catalog data (halls, menu, recipe dishes, combos) via RetCount MCP tools (`db_schema`, `db_query`, `db_apply`).

## Tool usage

### `db_query` is not GraphQL

Passing a GraphQL-looking `query` string fails:

```text
Provide either a non-empty queries array or entity
```

Use either:

- `entity` (+ optional `id` / `filters` / `limit`), or
- `queries: [{ entity, … }, …]` for multi-entity reads.

### Large `db_apply` batches can abort

A single large `operations` array (warehouse + register + currency + many categories) was aborted mid-run with no useful per-op result. Prefer smaller batches (roughly ≤15–20 ops) and continue sequentially.

### Partial updates often require full required fields

Updating a register with only `price_type_id` returned **422** (`name`, `hardware_id`, `warehouse_id` required). Same pattern appears for products: include `name`, `description`, `category_id`, `product_units` (and prices/positions when changing type) on update, not just the changed fields.

## Product create / update

### `product_units` needs `factor_to_base`

Creating a product with only `unit_id` + `is_base` fails:

```text
Field required: body.product_units[0].factor_to_base
```

Always send:

```json
{ "unit_id": "<uuid>", "is_base": true, "factor_to_base": 1 }
```

### Product type naming vs API

Conversational / skill wording uses **with-recipe**; the API `product_type` value is **`recipe`** (`standard` | `recipe` | `combo` | `service`).

### Recipe dishes require positions

Creating `product_type: "recipe"` without `positions` fails:

```text
Value error, recipe products require at least one position
```

### Recipe positions: exactly one product each

Putting several ingredients in one position’s `items` array fails:

```text
Value error, recipe positions must contain exactly one product
```

Correct shape — **one position per ingredient**:

```json
"positions": [
  { "name": "Свёкла", "items": [{ "product_id": "…", "quantity": 0.12, "unit_id": "…" }] },
  { "name": "Капуста", "items": [{ "product_id": "…", "quantity": 0.08, "unit_id": "…" }] }
]
```

### Combo vs recipe position rules differ

- **`recipe`**: each position’s `items` length must be **1**.
- **`combo`**: one position may list **multiple** finished products in `items` (e.g. burger + fries + coke).

Documented in `.cursor/skills/retcount-dish-recipes/SKILL.md` after this was discovered.

## Workflow inconveniences

| Issue | Impact | Workaround |
|-------|--------|------------|
| Schema SDL is truncated / nested in large `db_schema` output | Hard to spot recipe/combo rules up front | Probe with a small create; read OpenAPI via `call_api` `GET /openapi.json` when needed |
| Recipe constraint only appears as 422 at write time | Wasted retries when converting sample menu | Treat “one ingredient per position” as a hard rule for `recipe` |
| No curated “create dish with ingredients” tool | Manual multi-step: ingredients first, then dish with `$alias.id` | Use `db_apply` batches; reuse ingredients via `db_query` before creating duplicates |
| Alias refs only work within one `db_apply` call | Cross-batch FKs need hard-coded UUIDs | Keep related creates in one batch, or copy IDs from prior results |

## What worked well

- `db_apply` aliases (`$alias.id`) for ingredient → dish wiring in one batch
- Creating shared `standard` ingredients once, then attaching them across many dishes
- Leaving packaged retail drinks (`Кола`, bottled/poured wine/beer) as `standard` while prepared drinks become `recipe`
- Combo example (`Комбо Цезарь`) with multiple sellable items in a single position

## Related skill

See [`.cursor/skills/retcount-dish-recipes/SKILL.md`](../.cursor/skills/retcount-dish-recipes/SKILL.md) for the intended dish/combo workflow.
