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

## Findings and possible next steps

The figures below are calculated from the 100 rows in `data/clean data.xlsx` and rounded for readability. They describe this dataset, not a forecast or a general business benchmark.

| Observation | Potential follow-up |
| --- | --- |
| **Skincare** has the highest total revenue in the workbook (**$241.6K**); **cosmetics** has the highest average row-level profit margin (**87.26%**). | Compare product-level cost and margin before prioritizing additional inventory for the largest-revenue category. |
| **Supplier 3** has the highest average row-level profit margin (**91.08%**). **Supplier 1** has the highest revenue (**$157.5K**) but an average row-level margin of **84.16%**. | Review supplier-level cost components and service measures together before changing sourcing allocation. |
| **Sea** transportation has the highest average row-level margin (**89.27%**) among the transport modes in this workbook. | Check shipment volume, delivery performance, and the underlying cost definitions before considering a transport-mode change. |

**Interpretation note:** The report shows a defect-rate value of **227.7** in visuals labeled as an average percentage. Confirm the measure's aggregation and the source unit before interpreting or presenting this figure as a rate. The workbooks also contain no date field, so this report does not support time-trend analysis.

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
