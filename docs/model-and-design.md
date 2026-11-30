# Model and design notes

## Tables and relationships

**Sales** is the transaction fact. Keep OrderID at transaction grain (one row per order line in this sample). **Targets** is a monthly-by-region fact. Create shared Date and Region dimensions, then use one-to-many, single-direction relationships:

- Date[Date] → Sales[OrderDate]
- Date[Date] → Targets[MonthStart]
- Region[Region] → Sales[Region]
- Region[Region] → Targets[Region]

Do not relate the two fact tables directly. The target table is at monthly grain; the Date dimension's first-of-month date filters the matching target row. For daily target comparisons, allocate monthly targets explicitly.

## Suggested visuals

- KPI cards: Total Revenue, Gross Profit, Gross Margin %, Target Attainment %.
- Line chart: monthly revenue, prior-year revenue, and target.
- Bar chart: revenue and gross profit by region; use a tooltip for margin.
- Matrix: region by category with revenue, profit, and attainment.
- Slicers: Date, Region, ProductCategory.

## Validation checklist

- Source revenue total equals the sum of Sales[Revenue].
- Gross profit equals revenue less cost.
- Targets are counted once at month-region grain.
- Slicer changes affect both fact tables through shared dimensions.
- Show missing or zero target cases without dividing by zero.
