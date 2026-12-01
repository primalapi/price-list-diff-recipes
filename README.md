# Price list diff recipes: which SKUs changed price, and where did the margin go?

Compare last week's and this week's price list (store export or supplier file) and get back only the SKUs that need
attention: price changes, cost increases, products under your margin floor, products sold below cost, new and removed
SKUs, and data problems (duplicate SKUs, unreadable numbers, currency changes).

The recipes use [SKU Price Change & Margin Alerts](https://apify.com/primalapi/sku-price-change-margin-alerts), an Apify
Actor we built. Deterministic, your own data only, no scraping. Price: $0.03 per report (up to 1,000 exception rows);
failed runs are free.

## Recipes

Each folder has an `input.json` you can paste into the Actor's Input tab (JSON view), and `expected.md` with the result of a live run.

| Folder | Source |
|---|---|
| `shopify-export/` | Two Shopify product exports (SKU, price and "Cost per item" columns) |
| `woocommerce-export/` | Two WooCommerce product exports (no cost column by default: price changes and data problems only) |
| `supplier-eu-format/` | Supplier files with semicolons and decimal commas (`12,50`) |

## Example: three mugs, two weeks

`shopify-export/input.json` (rows inline so it runs without hosting files):

```json
{
  "currentRows": [
    {"Variant SKU": "MUG-BLU", "Title": "Blue mug", "Variant Price": "14.00", "Cost per item": "9.50"},
    {"Variant SKU": "MUG-RED", "Title": "Red mug", "Variant Price": "12.00", "Cost per item": "11.00"},
    {"Variant SKU": "MUG-GRN", "Title": "Green mug", "Variant Price": "10.00", "Cost per item": "6.00"}
  ],
  "previousRows": [
    {"Variant SKU": "MUG-BLU", "Title": "Blue mug", "Variant Price": "12.50", "Cost per item": "9.50"},
    {"Variant SKU": "MUG-RED", "Title": "Red mug", "Variant Price": "12.00", "Cost per item": "8.00"},
    {"Variant SKU": "MUG-OLD", "Title": "Old mug", "Variant Price": "9.00", "Cost per item": "5.00"}
  ],
  "skuField": "Variant SKU",
  "priceField": "Variant Price",
  "costField": "Cost per item",
  "nameField": "Title",
  "minMarginPct": 20
}
```

Result: 4 exception rows.

| SKU | Reasons | What happened |
|---|---|---|
| MUG-BLU | `PRICE_INCREASE` | 12.50 to 14.00 (+12%), margin 32.14% |
| MUG-RED | `COST_INCREASE`, `BELOW_MARGIN_FLOOR` | cost 8.00 to 11.00, margin now 8.33% |
| MUG-GRN | `NEW_SKU` | not in the previous list |
| MUG-OLD | `REMOVED_SKU` | not in the current list |

Set `skuField`, `priceField` and `costField` to the headers in your own export; column names vary between export
templates.

## How the numbers are calculated

- Margin % = (price - cost) / price x 100 (gross margin on the selling price, not markup).
- Numbers like `$1,234.50`, `1.234,50 €` and `1'234.50` are read correctly. A value that could mean two things
  (`1,250`) is flagged `AMBIGUOUS_NUMBER` and left out rather than guessed.
- Prices in different currencies are never compared.

License: MIT for the recipes in this repository.
