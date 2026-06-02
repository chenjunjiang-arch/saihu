# Sellfox MCP Query Playbook

## MCP Tools

| Need | Tool |
|---|---|
| 店铺列表、店铺 ID、授权状态 | `get_shop_page_list` |
| 订单列表、按时间/店铺/状态筛选 | `get_order_page_list` |
| 单个订单明细 | `get_order_detail` |
| Listing、销量、库存、价格、BSR、利润率 | `get_online_product_page_list` |
| 自定义报表、销售利润、广告、库存、综合分析 | `get_custom_report_page_list` |

## Required Query Flow

1. Recommend the most likely report category first, using the user's metric/object words to keep the menu narrow.
2. Confirm report category or report ID. If the user gives no report ID/name, show only reports in the chosen category that match the stated object/dimension.
3. Confirm time range. Do not infer a default when absent.
4. Confirm dimension and filters.
5. Make a tiny field-probe call first for unfamiliar reports: `page_no=1`, `page_size=5` or `20`.
6. Inspect available fields and null counts before pulling many pages.
7. For large results, aggregate page by page and return only summary/ranked tables.

## Custom Report Rules

- `page_size` must be `<= 200`.
- Required arguments: `report_id`, `start_date`, `end_date`.
- Use `label_ids` for product labels.
- Known labels: `亚马逊销售1组 = 5`, `亚马逊销售2组 = 7`, `亚马逊销售3组 = 22`.
- Known non-match: `21 = 低价商城`, not 亚马逊销售2组.
- Do not infer label IDs from sequence or nearby IDs. Always verify unknown label mappings before using them in business-result reports.
- If the API complains about product dimension, pass `product_dim`.
- Supported `product_dim`: `asin`, `parentAsin`, `msku`, `sku`, `spu`.
- Common filters: `shop_ids`, `marketplace_ids`, `dev_ids`, `operator_ids`, `full_cids`, `brand_ids`, `label_ids`, `search_type`, `search_content`, `sort_index`, `sort_type`.

## Listing And Label Discovery

Use this flow when the user names a product label but the `label_ids` mapping is missing or uncertain.

| Step | Tool | Purpose | Token guard |
|---|---|---|---|
| 1 | `get_online_product_page_list` | Confirm the label name appears in Listing data under `productLabelList[].labelDetailList[].labelName`. | Use `page_size <= 100`; inspect only label names, not full rows. |
| 2 | `get_custom_report_page_list` with label-dimension report, usually `12421` for monthly product analysis by label | Verify the exact `label_id` returned in `productLabel[].label_id` or `productLabelList[].labelDetailList[].labelId`. | Use `page_size=1-5` and a known date range. |
| 3 | `get_custom_report_page_list` with the selected business report | Query the actual sales/profit/ad/inventory result using the verified `label_ids`. | Use `page_size <= 200`; sort and summarize. |

Important rules:

- Listing confirms a product has a label name, but it may not expose the numeric label ID.
- The numeric `label_ids` used by custom reports must come from a verified label-dimension custom report row, not from Listing row position or adjacent numeric guesses.
- If Listing shows the label name but the label-dimension report cannot verify the ID, report that the label ID is unresolved instead of querying with a guessed ID.
- For sales group labels, verified mappings currently are: `亚马逊销售1组 = 5`, `亚马逊销售2组 = 7`, `亚马逊销售3组 = 22`.

## Token-Saving Output

- Default output order: conclusion, key metrics, compact table, assumptions/field gaps.
- Avoid raw rows and full JSON.
- Prefer Top N and grouped summaries over full detail.
- If a field is unexpectedly empty, say which metric could not be calculated and what field was missing.
- Mention exact dates used.

## Metric Hints

Efficiency requests usually need:

| User wording | Prefer metrics |
|---|---|
| 销售效率 | sales, units, orders, sales per SKU, sales per session |
| 利润效率 | gross profit/profit, profit rate, ROI |
| 广告效率 | ad cost, ad sales, ACOS, ROAS, CPC, CTR, ad conversion |
| 库存效率 | inventory, available days, turnover, sell-through |
| 售后效率 | refund count/rate, return count/rate, after-sales abnormality |

Do not promise a metric exists before probing the selected report fields.
