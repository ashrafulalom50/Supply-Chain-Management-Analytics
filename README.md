# Supply Chain Management Analytics

An interactive **Power BI** portfolio project that explores supply chain performance across products, inventory, suppliers, transportation, and costs. The report connects high-level KPIs with product- and supplier-level views to help identify where further operational analysis may be useful.

<p align="center">
  <img src="deshbord/Overview.png" alt="Supply Chain Management Analytics overview dashboard" width="900">
</p>

## At a glance

- **100 records** in the source and cleaned workbooks
- **3 report pages** for overview, product, and supplier analysis
- **Interactive filters** for SKU and supplier
- **Tools:** Microsoft Excel and Power BI

## Dashboard tour

| Page | Analysis included |
| --- | --- |
| **Overview** | Revenue, products sold, costs, stock, profit margin, customer demographics, product categories, SKU revenue, carriers, and supplier margin. |
| **Product Insights** | Product-level order quantity and stock, category profit margin, lead-time comparisons, and price versus units sold. |
| **Suppliers Insight** | Transportation costs, supplier cost breakdowns, transportation defect-rate measures, supplier comparisons, and supplier stock levels. |

The images below are static previews. Open the Power BI file to use the interactive report.

### Product Insights

<p align="center">
  <img src="deshbord/product%20insight.png" alt="Product Insights dashboard page" width="900">
</p>

### Suppliers Insight

<p align="center">
  <img src="deshbord/Suppliers%20Insight.png" alt="Suppliers Insight dashboard page" width="900">
</p>

## Walkthrough

[Watch or download the dashboard walkthrough video](<deshbord/Full%20Video/Recording%202026-12-18%20111836.mp4>)

## Analytical approach

The analysis starts with the raw workbook, uses the cleaned workbook for reporting, and presents the results as three Power BI report pages. Comparing the two workbook headers shows standardized field names and two added profit fields. This repository does not document a separate ETL pipeline or automated refresh process.

**Business questions explored**

- Which product categories and SKUs contribute the most revenue?
- How do stock, order quantity, and lead-time measures vary across products?
- How do supplier and transportation costs compare with profit-margin measures?
- Which suppliers and transportation modes merit a closer cost and service review?

**Key measures**

| Measure | Definition in the cleaned workbook |
| --- | --- |
| Profit Margin | Revenue - Shipping Costs - Manufacturing Costs - Costs |
| Profit Margin % | Profit Margin / Revenue x 100 |
| Total Revenue, Products Sold, Stock, Costs | Source fields aggregated in the Power BI visuals; results depend on the selected filters. |

The margin definitions above reflect the added columns in the cleaned workbook. Other dashboard aggregations should be confirmed in the report model before being used for business decisions.

## Business report

[Download the full business report (PDF)](<business%20report/Supply_Chain_Performance_Report.pdf>)

### Executive summary

Across the 100 records in the cleaned workbook, **skincare is the largest revenue category** while **cosmetics has the strongest average row-level profit margin**. Supplier and transportation comparisons also show that the highest revenue segment is not always the highest-margin segment. This makes a useful starting point for cost and service review, but the dataset does not establish why the differences occur.

The Power BI overview displays approximately **$578K in revenue**, **46K products sold**, **$58K in total costs**, and an **86.07% average profit margin** for its current filter state. Workbook-level observations below are rounded and may differ slightly from dashboard values because of aggregation and display rounding.

### Findings

The figures below are calculated from `data/clean data.xlsx` and describe this dataset only; they are not forecasts or industry benchmarks.

| Area | Finding | Business interpretation |
| --- | --- | --- |
| Product category | **Skincare** leads total revenue at **$241.6K**. **Cosmetics** leads average row-level margin at **87.26%**. | Revenue scale and margin strength sit in different categories; compare SKU-level economics before making inventory decisions. |
| Supplier | **Supplier 3** has the highest average row-level margin (**91.08%**). **Supplier 1** has the highest revenue (**$157.5K**) and an average row-level margin of **84.16%**. | High revenue alone does not indicate the strongest margin; investigate supplier cost components and service performance together. |
| Transportation | **Sea** has the highest average row-level margin (**89.27%**) among the modes in this workbook, with **$97.6K** in associated revenue. | Margin alone is not enough to choose a mode; compare shipment volume, delivery performance, and cost definitions before changing allocations. |

### Recommended follow-up

1. **Review product mix:** compare SKU-level revenue, costs, stock, and margin in skincare and cosmetics before changing replenishment priorities.
2. **Investigate supplier economics:** examine why Supplier 1 has the largest revenue while Supplier 3 has the strongest average row-level margin; include quality and lead-time measures in the review.
3. **Validate transportation performance:** compare full landed cost and delivery outcomes by mode before considering a shift toward a higher-margin mode.
4. **Validate the defect-rate KPI:** the report displays **227.7** in visuals labeled as an average percentage. Confirm its aggregation and source unit before presenting it as a rate.

### Scope and limitations

- The workbook contains 100 records and no date field, so the analysis cannot show trends over time.
- The profit fields are defined in the cleaned workbook as `Revenue - Shipping Costs - Manufacturing Costs - Costs` and that value divided by Revenue, multiplied by 100.
- The profit-margin observations above are averages of row-level percentages; they may differ from a revenue-weighted margin.
- Findings describe the supplied workbook and should be validated against operational context before being used for business decisions.

## Project files

```text
.
+-- data/
|   +-- raw data.xlsx                 # Source workbook
|   +-- clean data.xlsx               # Cleaned workbook used for analysis
+-- deshbord/
|   +-- Overview.png                  # Overview page preview
|   +-- product insight.png            # Product page preview
|   +-- Suppliers Insight.png          # Supplier page preview
|   +-- Full Video/                   # Dashboard walkthrough
+-- power bi file/
    +-- project of supply chain.pbix  # Interactive Power BI report
```

## Open the report

1. Install [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Open `power bi file/project of supply chain.pbix`.
3. Use the page navigation and SKU or supplier selectors to explore the report.
4. If Power BI prompts for a data source, point it to `data/clean data.xlsx` and refresh.

## Skills demonstrated

- Excel workbook preparation and field standardization
- Supply chain KPI analysis
- Power BI dashboard design and interactive filtering
- Product, supplier, inventory, cost, and transportation analysis
- Translating descriptive findings into follow-up questions

---

*Portfolio project | Supply chain analytics | Power BI*
