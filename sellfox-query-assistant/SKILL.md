---
name: sellfox-query-assistant
description: Use when querying Sellfox, 赛狐, Sellfox MCP, custom reports, sales profit, product analysis, sales volume, advertising, inventory, after-sales, shops, orders, listings, report IDs, or business performance data through the Sellfox MCP server.
---

# Sellfox MCP Query Assistant

Use this skill for Sellfox/赛狐 MCP data questions. Its job is to reduce wasted MCP calls and token usage by forcing a short query-planning intake before pulling data.

## Hard Gates

- For Sellfox data queries, the first assistant message must ask: `要查什么报表类型？`
- In that first message, show the category index below. If giving 2-4 likely report recommendations, those recommendations must use the exact six-column report detail table, not a simplified recommendation table.
- When the user has chosen or implied a category, show report choices using the required six-column detail table: `类别 | 报表ID | 报表名称 | 维度 | 周期 | 用途摘要`.
- Do not call a large report until report type/report ID, time range, analysis dimension, and key filters are confirmed.
- If the user does not provide a time range, ask for it. Do not default to last month, this month, or last 30 days.
- If the user does not provide a dimension, ask for it. Common dimensions: product/MSKU/ASIN, label, salesperson, developer, brand, category, shop, marketplace/site.
- Prefer aggregate answers. Do not paste raw JSON unless explicitly requested.
- For `get_custom_report_page_list`, never request `page_size` above `200`.
- If a product label name is mentioned but its `label_ids` mapping is unknown, do not guess. Use `get_online_product_page_list` to confirm the label exists in Listing `productLabelList`, then use a label-dimension report such as `12421` to verify the exact `label_id` before querying business results.

## First-Level Category Index

Ask the user to choose one category first:

| Code | Category | Typical use |
|---|---|---|
| A | 财务利润报表 | 财务口径利润、费用、毛利、利润率 |
| B | 销售利润 | 销售利润、订单利润、产品利润概览 |
| C | 产品分析 | 产品关键指标、标签/品牌/分类/业务员分析 |
| D | 综合分析 | 销售、利润、广告、库存的综合复盘 |
| E | 销量统计 | 销量趋势、FBA/FBM 销量、维度销量对比 |
| F | 广告分析 | 广告花费、点击、转化、ACOS/ROAS |
| G | 库存与资金 | 库存、补货、库龄、AWD、资金分布 |
| H | 售后 | 退货、退款、售后异常 |
| I | CustomAnalytics | 亚马逊后台业务绩效、搜索、流量、定价 |
| J | 明细费用 | 订单级收入/支出、店铺级费用 |
| K | 活动专项 | PrimeDay、黑五等活动专题 |

When the user picks a category, read `references/report-index.md` and show only that category's matching rows using this exact table structure:

| 类别 | 报表ID | 报表名称 | 维度 | 周期 | 用途摘要 |
|---|---:|---|---|---|---|

Do not replace the report detail table with a simplified `报表类型/适合查询` table after the user asks for or implies a report category.

If the assistant recommends concrete report options at any point, including the first response, the recommendations are report-level choices and must use the same six-column detail table:

| 类别 | 报表ID | 报表名称 | 维度 | 周期 | 用途摘要 |
|---|---:|---|---|---|---|

## Query Intake

Collect these before querying:

1. Report category or report ID.
2. Time range: exact dates or named period supplied by the user.
3. Analysis dimension: use the selected report's supported dimension where possible.
4. Filters: shop, marketplace/site, label, salesperson, developer, brand, category, fulfillment, currency, sort, Top N.
5. Output shape: summary only, ranked table, comparison, trend, anomaly list, or raw export.

If the user's request is ambiguous, offer 2-4 concrete choices and recommend the lowest-cost report.

## References

- Read `references/report-index.md` after the user chooses a category, gives a report name, or gives a report ID.
- Read `references/query-playbook.md` before calling Sellfox MCP tools or summarizing large results.
- For label lookup or missing label indexes, follow `references/query-playbook.md` section "Listing And Label Discovery" before using `label_ids`.

## Known Shortcuts

- Do not publish real business label ID mappings in this skill. Keep local mappings in a private note or confirm them at query time.
- If a user mentions an internal sales-group/product-label name, verify its numeric `label_ids` through Listing and a label-dimension report before querying business results.
- For product-dimension custom reports, use `product_dim` when the API requires it. Common values: `asin`, `parentAsin`, `msku`, `sku`, `spu`.
- If the user asks for "效率", prefer metrics such as sales, gross profit/profit, profit rate, ad cost rate, ACOS, ROAS, clicks, conversion, sales per SKU, and sales per session, depending on available fields.
