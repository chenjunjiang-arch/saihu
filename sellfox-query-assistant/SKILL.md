---
name: sellfox-query-assistant
description: Use when querying Sellfox, 赛狐, Sellfox MCP, custom reports, sales profit, product analysis, sales volume, advertising, inventory, after-sales, shops, orders, listings, report IDs, or business performance data through the Sellfox MCP server.
---

# Sellfox MCP Query Assistant

Use this skill for Sellfox/赛狐 MCP data questions. Its job is to reduce wasted MCP calls and token usage by forcing a short query-planning intake before pulling data.

## Hard Gates

- For Sellfox data queries, the first assistant message must first recommend the most likely report type from the user's wording, then ask: `要查什么报表类型？`
- In that first message, show only the relevant report-type choices when the user already named a business object, dimension, or metric family. Do not dump the full category index for a product/category/brand/label/salesperson/developer/shop/site-specific request.
- If giving 2-4 likely report recommendations, those recommendations must use the exact six-column report detail table, not a simplified recommendation table.
- When the user has chosen or implied a category, show report choices using the required six-column detail table: `类别 | 报表ID | 报表名称 | 维度 | 周期 | 用途摘要`.
- Filter report choices by the user's stated dimension or business object. For example, if the user asks for `产品分类` or `商品分类`, show only category-dimension report rows such as `12403`/`12404`, not salesperson, developer, brand, label, shop, or site rows.
- Do not call a large report until report type/report ID, time range, analysis dimension, and key filters are confirmed.
- If the user does not provide a time range, ask for it. Do not default to last month, this month, or last 30 days.
- If the user does not provide a dimension, ask for it. Common dimensions: product/MSKU/ASIN, label, salesperson, developer, brand, category, shop, marketplace/site.
- Prefer aggregate answers. Do not paste raw JSON unless explicitly requested.
- For `get_custom_report_page_list`, never request `page_size` above `200`.
- If a product label name is mentioned but its `label_ids` mapping is unknown, do not guess. Use `get_online_product_page_list` to confirm the label exists in Listing `productLabelList`, then use a label-dimension report such as `12421` to verify the exact `label_id` before querying business results.

## Recommended Report Flow

Use this flow before every Sellfox MCP query:

1. Recommend the most likely report type first.
   - Give a brief reason tied to the user's words.
   - If the user asks about `卖得好`, `销量`, or `销售数量`, recommend `E 销量统计`.
   - If the user asks about `利润`, `毛利`, `利润率`, or `ROI`, recommend the closest profit category (`A 财务利润报表` or `B 销售利润`) and state the distinction if it matters.
   - If the user asks about `广告`, recommend `F 广告分析`; for `库存`, recommend `G 库存与资金`; for `退货/退款`, recommend `H 售后`.

2. Ask whether the user wants to use that report type.
   - If the user replies with a category code such as `E`, treat that as report-type confirmation.
   - If the user names another report type, use the user's chosen type.
   - If the user does not clearly answer or asks to see everything, then expand the report-type choices.
   - Do not expand all report types when the original request already contains enough metric/object clues to make a narrow recommendation.

3. Ask whether the user has a target report name or report ID.
   - If the user replies with a report ID, treat that as report confirmation.
   - If the user gives no report ID/name, show only the reports in the chosen category that match the user's stated object or dimension.
   - Expand all reports in the chosen category only when the user explicitly asks to see all reports.

4. Query only after report ID, time range, analysis dimension, and required filters are confirmed.

## Pre-Tool-Call Gate

Before any Sellfox MCP call (`get_custom_report_page_list`, `get_order_page_list`, `get_online_product_page_list`, `get_order_detail`, or `get_shop_page_list`), run this checklist mentally:

1. Has the user explicitly selected a report ID, report name, or first-level report category in the current conversation?
2. Has the date range been supplied or confirmed?
3. Has the analysis dimension been supplied or confirmed?
4. Have required filters been supplied, confirmed as none, or clearly unnecessary for the selected query?

If answer 1 is no, stop immediately. Ask the exact required report-type question from Hard Gates, show only the relevant category choices for the user's stated object/metric when possible, and do not call any Sellfox MCP tool. Show the full category index only when the request does not contain enough object, dimension, or metric clues to narrow the choices.

Do not infer or auto-select a report from metric words such as gross profit, sales, ads, inventory, "last month", "salesperson", or "developer". These clues should narrow the menu and report rows, but they are not report selection.

If answer 1 is yes but no concrete report ID is selected, read `references/report-index.md`, show only matching report choices using the required six-column table, and wait for confirmation before querying.

Only after this gate passes may a Sellfox MCP tool be called. Treat this gate as higher priority than general instructions to make reasonable assumptions or act autonomously.

## First-Level Category Index

Ask the user to choose one category first. If the user already named a business object or dimension, present only the matching category subset rather than the full index.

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

When the user picks a category, read `references/report-index.md` and show only that category's matching rows that also match the user's stated dimension/object using this exact table structure:

| 类别 | 报表ID | 报表名称 | 维度 | 周期 | 用途摘要 |
|---|---:|---|---|---|---|

Do not replace the report detail table with a simplified `报表类型/适合查询` table after the user asks for or implies a report category.

## Relevance Filtering

Before presenting categories or report rows, extract any explicit object/dimension words from the user request and use them to narrow the menu:

| User wording | Keep these dimensions | Hide these dimensions |
|---|---|---|
| 产品分类, 商品分类, category | 商品分类 | 商品/产品, 业务员, 开发员, 品牌, 标签, 店铺, 站点 |
| 产品, 商品, MSKU, ASIN, SKU, SPU | 商品/产品 | 业务员, 开发员, 品牌, 标签, 店铺, 站点, 商品分类 |
| 品牌 | 品牌 | 商品/产品, 业务员, 开发员, 标签, 店铺, 站点, 商品分类 |
| 标签, 销售组 | 标签 | 商品/产品, 业务员, 开发员, 品牌, 店铺, 站点, 商品分类 |
| 业务员, 销售员 | 业务员 | 商品/产品, 开发员, 品牌, 标签, 店铺, 站点, 商品分类 |
| 开发员 | 开发员 | 商品/产品, 业务员, 品牌, 标签, 店铺, 站点, 商品分类 |
| 店铺 | 店铺 | 商品/产品, 业务员, 开发员, 品牌, 标签, 站点, 商品分类 |
| 站点, marketplace | 站点 | 商品/产品, 业务员, 开发员, 品牌, 标签, 店铺, 商品分类 |

If the wording contains a metric family such as `卖得好`, `销量`, or `销售数量`, prefer showing the relevant `销量统计` rows first. Still wait for the user to confirm the report ID before querying.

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
