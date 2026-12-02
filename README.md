# Executive Business Intelligence Dashboard

A Power BI portfolio project for an executive view of revenue, margin, growth, and target attainment. The included sample data is fictional and provided for learning.

## Business questions

- Are revenue and gross margin growing?
- Which regions and product categories are ahead of plan?
- How does monthly performance compare with the prior year?
- Where are revenue and margin concentrated?

## Dashboard pages

1. **Executive summary:** Revenue, gross profit, margin %, YoY growth, and target attainment cards; monthly trend; revenue by region and category.
2. **Regional performance:** actual vs target by region, margin ranking, and monthly drill-down.
3. **Product mix:** category contribution, quantity, and gross margin.
4. **Detail:** transaction table with date, region, category, revenue, cost, and profit.

## Data model

- `data/sales.csv`: transaction-level fact table.
- `data/targets.csv`: monthly targets by region.
- Create a proper Date dimension and relate it one-to-many to Sales[OrderDate] and Targets[MonthStart].
- Create Region dimension (or use a shared Region lookup) related one-to-many to both facts. Keep Sales and Targets disconnected from each other; compare them through shared dimensions.
- Use single-direction filters from dimensions to facts. Mark the Date table as the model's date table.

## DAX

Starter measures are in [powerbi/measures.md](powerbi/measures.md). They cover sales, gross profit, margin, target attainment, and year-over-year comparisons. Adjust date logic to the actual Date table in your model.

## Build it

1. Import both CSV files into Power BI Desktop.
2. Set data types, create the Date and Region dimensions, and configure relationships as described above.
3. Add the measures from `powerbi/measures.md`.
4. Build the pages and add slicers for Year, Region, and ProductCategory.
5. Validate totals against the source CSV and check behavior when slicers change.

## Repository layout

- `data/` — fictional CSV sample data
- `powerbi/measures.md` — starter DAX measures in a copy-ready code block
- `docs/model-and-design.md` — modeling choices, visual design, and validation checklist

## Limitations

The sample is intentionally small and synthetic. It demonstrates a portfolio workflow, not real company performance. A Power BI `.pbix` is not included; recreate the report using the guide and starter assets.

## Screenshots

No rendered dashboard screenshot or Power BI workbook is included. The repository provides fictional data, starter DAX, a model guide, and page specifications that can be used to build the report.

## Tech stack

Power BI Desktop · DAX · CSV · dimensional data modeling.

## Business value

The proposed executive views connect revenue, margin, growth, and target attainment so decision-makers can review performance by date, region, and product category.

## Requirements

Power BI Desktop is required to build and view the report locally. Follow the build steps above with the supplied fictional CSV files; no separate installation is needed for the data assets.
