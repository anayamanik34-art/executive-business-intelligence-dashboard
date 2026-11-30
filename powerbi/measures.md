# Starter DAX measures

Create these measures in Power BI after importing the Sales and Targets tables.

```DAX
Total Revenue = SUM ( Sales[Revenue] )

Total Cost = SUM ( Sales[Cost] )

Gross Profit = [Total Revenue] - [Total Cost]

Gross Margin % = DIVIDE ( [Gross Profit], [Total Revenue] )

Units Sold = SUM ( Sales[Units] )

Order Count = DISTINCTCOUNT ( Sales[OrderID] )

Revenue Target = SUM ( Targets[TargetRevenue] )

Target Attainment % = DIVIDE ( [Total Revenue], [Revenue Target] )

Revenue Previous Year =
    CALCULATE ( [Total Revenue], DATEADD ( 'Date'[Date], -1, YEAR ) )

Revenue YoY Change = [Total Revenue] - [Revenue Previous Year]

Revenue YoY % = DIVIDE ( [Revenue YoY Change], [Revenue Previous Year] )
```

The sample only has six months of one year, so YoY measures return blank until prior-year data is added.