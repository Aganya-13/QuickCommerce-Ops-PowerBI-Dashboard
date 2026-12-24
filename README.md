# Quick Commerce Operations Dashboard

A Power BI dashboard project (in progress) on sales, profit and delivery performance for a 10-minute grocery business across five Indian cities, January to November 2026.

The data is synthetic (5,000 orders, generated for practice) and does not belong to any real company.

## Preview
Charts below are made in Python from the same data. They are not Power BI screenshots.

![Sales Overview](Dashboard%20Overview.png)
![Category Analysis](Category%20Analysis.png)
![Delivery Operations](Delivery%20Operations.png)
![City Performance](City%20Performance.png)

## Questions it answers
- Which categories bring in revenue, and which ones actually make margin?
- At what hours does delivery slow down?
- Which cities miss the 15-minute promise most often?
- How do cancellations affect the business?

## What the data shows
- Dairy & Bread sells steadily but loses money at the gross profit level.
- Personal Care has the highest margin.
- Delivery slows during the 6 pm to 9 pm peak.
- Mumbai delivers only 51% of orders within 15 minutes, against 65% to 68% elsewhere.

These patterns come from how the practice data was generated.

## Tools
Python (preview charts), Power BI and DAX (dashboard in progress)

## Files
- `orders.csv`: dataset
- `measures.dax`: DAX measures
- `theme.json`: report theme
