# Olist course extract — data dictionary

Source: Olist Brazilian E-Commerce Public Dataset (Kaggle, CC BY-NC-SA 4.0), ~100k orders 2016–2018.
This extract keeps **30 % of orders, sampled per month** (so the time series keeps its shape), and only the
rows of the other tables that belong to those orders. Nothing was edited or planted: every defect is in the original.

## Core tables (Modules 2–6)

```
customers ──1:1── orders ──1:N── order_items ──N:1── products ──N:1── category_translation
```

| File | Rows | Grain | Key | Joins to |
|---|---|---|---|---|
| `orders.csv` | 29,833 | one order | `order_id` | `customers.customer_id` |
| `order_items.csv` | 33,755 | one line of an order (`order_id` + `order_item_id`) | `order_id`, `order_item_id` | `orders`, `products`, `extra/sellers` |
| `customers.csv` | 29,833 | one **order's** customer record; `customer_unique_id` is the person | `customer_id` | `orders` |
| `products.csv` / `products.xlsx` (sheet *Products*) | 15,069 | one product | `product_id` | `category_translation.product_category_name` |
| `category_translation.csv` / `products.xlsx` (sheet *Categories*) | 71 | one category, Portuguese → English | `product_category_name` | — |

### `orders.csv`
| Column | Type | Notes |
|---|---|---|
| `order_id` | text (32 hex) | unique |
| `customer_id` | text | one per order; see `customers` |
| `order_status` | text | delivered 97 %, then shipped, canceled, unavailable, invoiced, processing, created |
| `order_purchase_timestamp` | datetime | 2016-09-13 → 2018-10-16; read with `parse_dates` |
| `order_approved_at` | datetime | 60 missing |
| `order_delivered_carrier_date` | datetime | 541 missing |
| `order_delivered_customer_date` | datetime | 909 missing (incl. 2 orders marked *delivered*) |
| `order_estimated_delivery_date` | datetime | the promise; ~7 % of delivered orders arrive after it |

### `order_items.csv`
| Column | Type | Notes |
|---|---|---|
| `order_id`, `order_item_id` | text, int | `order_item_id` numbers the lines 1, 2, 3… — there is **no quantity column**; a product bought twice is two lines |
| `product_id`, `seller_id` | text | |
| `shipping_limit_date` | datetime | |
| `price` | float, BRL | 0.85 → 6,729.00 |
| `freight_value` | float, BRL | 0 → 321.88; sometimes higher than the price |

### `customers.csv`
| Column | Notes |
|---|---|
| `customer_id` | one per order (join key) |
| `customer_unique_id` | the person: 29,503 distinct for 29,833 rows → ~1 % repeat buyers in this extract |
| `customer_zip_code_prefix` | 5 digits, **leading zeros** — read with `dtype=str` |
| `customer_city`, `customer_state` | lower-case city; 2-letter state (SP 42 %, RJ 13 %, MG 12 %) |

### `products.csv`
| Column | Notes |
|---|---|
| `product_id` | unique |
| `product_category_name` | Portuguese; **264 products have none** (→ 483 order lines); 2 categories (`pc_gamer`, `portateis_cozinha_e_preparadores_de_alimentos`) have **no English translation** |
| `product_name_lenght`, `product_description_lenght`, `product_photos_qty` | note the original misspelling *lenght* — keep it, it is a real-world lesson |
| `product_weight_g`, `product_length_cm`, `product_height_cm`, `product_width_cm` | a few missing |

## Known defects (real, not planted) — used in Modules 2–3
- **238 orders with no order lines** (status unavailable/canceled/created/invoiced): a left join from `orders` to `order_items` shows them as `left_only`.
- Timestamps load as text unless `parse_dates` is given.
- Zip prefix loses leading zeros unless `dtype=str`.
- `customers` is per order, not per person: counting rows ≠ counting customers.
- Missing categories and untranslated categories (above).
- Column name typo `lenght`.

## Extra tables (`extra/`, Modules 4–6)
| File | Rows | Grain | Key |
|---|---|---|---|
| `sellers.csv` | 2,361 | one seller, with city/state | `seller_id` → `order_items` |
| `order_payments.csv` | ~31k | one payment instalment line per order (several per order) | `order_id` |
| `order_reviews.csv` | ~29k | one review per order; free-text in Portuguese, utf-8-sig | `order_id` |

## Loading (Colab)
```python
BASE = "https://raw.githubusercontent.com/<course-repo>/main/data/"
orders = pd.read_csv(BASE + "orders.csv", parse_dates=["order_purchase_timestamp", "order_approved_at",
         "order_delivered_carrier_date", "order_delivered_customer_date", "order_estimated_delivery_date"])
items = pd.read_csv(BASE + "order_items.csv", parse_dates=["shipping_limit_date"])
customers = pd.read_csv(BASE + "customers.csv", dtype={"customer_zip_code_prefix": str})
products = pd.read_csv(BASE + "products.csv")
categories = pd.read_csv(BASE + "category_translation.csv")
```
