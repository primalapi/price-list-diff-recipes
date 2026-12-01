Result (3 exception rows; live run on build 1.0.12):

| SKU | Reasons | Price change % | Margin % |
|---|---|---|---|
| TT-01 | `PRICE_INCREASE` | 18.75 |  |
| MG-02 | `DUPLICATE_SKU` |  |  |
| (empty) | `MISSING_SKU` |  |  |

Status message: "3 exception rows across 2 SKUs (no values in cost column 'cost': margin checks skipped)". WooCommerce exports have no cost column by default.
