# E-commerce Product Analytics | Power BI

An end-to-end product analytics case study exploring e-commerce customer behaviour, conversion opportunities, category performance and recorded sales value. The dashboard translates event-level activity into actionable business insights for product and commercial teams.

![Executive summary dashboard](Screenshots/01_Executive_Summary.png)

## Business objectives

- Understand the customer journey using view, cart and purchase events.
- Measure user purchase conversion and session-level cart abandonment.
- Identify high-traffic categories with meaningful cart–purchase activity gaps.
- Compare sales value across categories, brands and products.
- Explore customer engagement and changes in purchase activity over time.

## Key performance indicators

| Metric | Result |
|---|---:|
| Recorded gross purchase value | ~5 million |
| Unique identified users | ~407,000 |
| Unique purchasing users | ~21,000 |
| Unique sessions | ~490,000 |
| User purchase conversion rate | 5.23% |
| Session-level cart abandonment rate | 49.69% |
| Cart users who also purchased | 54.28% |
| Average sessions per user | 1.20 |
| Revenue per purchasing user | 240.58 |

Values reflect the recorded dataset period (approximately October 2020 to February 2021). Counts displayed in thousands and total purchase value are rounded. Monetary values are shown in the dataset's original units.

## Dashboard pages

| Page | Purpose |
|---|---|
| [Executive Summary](Screenshots/01_Executive_Summary.png) | Key metrics, revenue trends and business recommendations |
| [E-commerce Overview](Screenshots/02_Ecommerce_Overview.png) | Event volumes and session-level cart abandonment |
| [Category Analysis](Screenshots/03_Category_Analysis.png) | Category views, cart and purchase rates, and activity gaps |
| [Revenue & Sales Analysis](Screenshots/04_Revenue_Analysis.png) | Recorded purchase value by category, brand and product |
| [Customer Analysis](Screenshots/05_Customer_Analysis.png) | Unique users, sessions, purchasing behaviour and conversion |
| [Time & Trend Analysis](Screenshots/06_Time_Analysis.png) | Daily trends, purchase hours and weekday activity |

<details>
<summary>View all dashboard screenshots</summary>

### E-commerce Overview
![E-commerce overview](Screenshots/02_Ecommerce_Overview.png)

### Category Analysis
![Category performance analysis](Screenshots/03_Category_Analysis.png)

### Revenue & Sales Analysis
![Revenue and sales analysis](Screenshots/04_Revenue_Analysis.png)

### Customer Analysis
![Customer behaviour analysis](Screenshots/05_Customer_Analysis.png)

### Time & Trend Analysis
![Time-based trend analysis](Screenshots/06_Time_Analysis.png)

</details>

## Analytical approach

1. Imported and explored the e-commerce event data using Power BI and Power Query.
2. Checked missing category values and converted price into a numeric data type.
3. Created DAX measures using event filters and distinct session/user counts.
4. Calculated session abandonment by identifying sessions with cart activity but no purchase event.
5. Compared category rates with their traffic volumes to avoid overinterpreting small samples.
6. Created date, hour and weekday columns for temporal analysis.
7. Built a six-page interactive report and executive summary.

### Selected DAX measures

**Recorded purchase value**

```dax
Total Revenue =
CALCULATE(
    SUM(events[price]),
    events[event_type] = "purchase"
)
```

**User purchase conversion**

```dax
Purchasing Users =
CALCULATE(
    DISTINCTCOUNTNOBLANK(events[user_id]),
    events[event_type] = "purchase"
)

User Conversion Rate =
DIVIDE(
    [Purchasing Users],
    [Total Users],
    0
)
```

**Session-level cart abandonment**

```dax
Abandoned Sessions =
COUNTROWS(
    FILTER(
        VALUES(events[user_session]),
        CALCULATE(COUNTROWS(events), events[event_type] = "cart") > 0
            &&
        CALCULATE(COUNTROWS(events), events[event_type] = "purchase") = 0
    )
)

Correct Cart Abandonment Rate =
DIVIDE(
    [Abandoned Sessions],
    [Cart Sessions],
    0
)
```

## Findings and recommendations

| Finding | Proposed next step |
|---|---|
| Nearly half of cart sessions contained no purchase. | Investigate checkout friction, delivery costs and payment failures; test improvements against session conversion. |
| 5.23% of identified users made a purchase; cart users showed stronger purchase participation. | Test improvements to product discovery and product-page engagement; monitor user-level purchase rates. |
| Video cards generated 97,145 view events and a 5.97 percentage-point cart–purchase event-rate gap. | Investigate component availability, pricing, delivery and checkout behaviour, particularly in high-traffic categories. |
| Recorded revenue was generally higher in January and February than in earlier months. | Examine changes in purchase volume, average purchase value and product mix before planning campaigns. |
| 218,242 view events had missing category codes. | Improve product categorisation and track missing-data rates. |

These recommendations are hypotheses to validate, not proven causes or measured improvements.

## Data and metric limitations

- **Dataset:** Event-level e-commerce records with timestamps, event types, product and category identifiers, brand, price, user ID and session ID.
- **Dataset source:** [eCommerce events history in electronics store](https://www.kaggle.com/datasets/mkechinov/ecommerce-events-history-in-electronics-store), published by Michael Kechinov on Kaggle.
- **Data provider:** [REES46 Marketing Platform](https://rees46.com/).
- **Licence:** Data files © Original Authors. Raw data is not redistributed in this repository.
- Category cart and purchase rates divide event counts by view-event counts. They are not sequential customer conversion or cart abandonment rates.
- Session abandonment means a cart session had no recorded purchase in that same session. A purchase in a later session is not captured by this definition.
- Cart-to-purchase user rate measures overlap between users with cart and purchase events within the observed period; it does not establish the order of those events.
- Recorded gross purchase value is the sum of purchase-event prices, not audited net revenue or transaction-level order value.
- The data does not establish product or checkout causality, customer lifetime value, or long-term retention.

## Tools

- Microsoft Power BI Desktop
- Power Query
- DAX
- Interactive data visualisation and KPI reporting

## How to explore

1. Open the dashboard screenshots above to preview the analysis.
2. If the dataset licence permits redistribution and the PBIX is included, download `Ecommerce_Professional_Dashboard.pbix` and open it in Power BI Desktop.
3. Use the report pages to explore event, category, revenue, customer and time-based performance.

---

**Project type:** Independent portfolio case study | **Focus:** Product analytics, business intelligence and e-commerce analytics
