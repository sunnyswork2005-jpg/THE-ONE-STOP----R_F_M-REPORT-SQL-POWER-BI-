<div align="center">
  <h1>The One Stop:
    Customer Analytics &amp; RFM Report</h1>
</div> 



<div align="center">
  <strong>Business analyst report · Prepared by Sunny Singh · December 2026</strong>
</div>
<br>



## Executive Summary

This report answers the five business questions in the BRD, using the Customer Overview and RFM Analysis dashboard.

Between 2023 and 2025 the business earned $13.79M of net revenue from 5,200 identified customers. Revenue is growing, but it depends heavily on a small group of customers, and half of the customer base has gone inactive

• Most valuable customers. 812 High Value customers (16%) generate $9.71M, about 70% of revenue.

• Churn risk. 439 customers (8.4%) are flagged as churned, all in the Inactive segment. A further 470 At Risk customers (£0.61M) are still buying and can be saved.

• Trends. Revenue grew 13.9% in 2024 and 16.2% in 2025, driven by more customers rather than higher spend per customer, with a peak every October and November.

• Markets. The UK provides 89% of revenue. EIRE has the highest value per customer and low churn; France has the highest churn among the larger export markets.
<br>

| Metric | Value |
|---|---:|
| Total customers | 5,200 |
| Total revenue | $13.79 million |
| Average customer value | $2,652 |
| Churn rate | 8.4% |


---
***2. Background and objectives***
---
The One Stop is a UK-based online retailer of home decor, kitchenware and gifts.
Management asked for a customer segmentation based on Recency, Frequency and
Monetary value (RFM) and a Power BI dashboard to guide retention and marketing. The
BRD sets five questions:
1. Who are the most valuable customers?
2. Which customers are at risk of churning?
3. How is customer value trending over time?
4. How do markets differ in value and churn?
5. What action should each segment receive?

---
***3. Data and method***
---
Revenue of $0.56M (4.1%) comes from 19,952 rows with no Customer ID. It counts
towards total revenue and appears as (Blank) on the dashboard, but it belongs to no
segment.

| Item | Details |
|---|---|
| Source data | 500,000 transaction rows from three yearly tables. After removing duplicates, 493,000 rows remained. |
| Customer scoring | Each customer receives a score from 1 to 10 for Recency, Frequency, and Monetary value. These scores are used to place customers into six segments. |
| Churn | A customer is marked as churned after 90 days without a purchase. |
| Total revenue | Sum of revenue after cancellations are removed. |
| Total customers | Number of unique customers with a Customer ID. |
| Average customer value | Total revenue divided by the total number of customers. |

Dashboard pages Overview (Revenue and Customers views) and
RFM (Segment and Country views)



---
***3. Findings***
---

The finding section Answers business questions mention in **BRD** (Business Requirements Document).


### Average RFM Scores by Customer Segment

| Customer Segment | Avg. Recency Score | Avg. Frequency Score | Avg. Monetary Score |
|---|---:|---:|---:|
| High Value | 9.13 | 9.37 | 9.34 |
| Loyal | 7.42 | 7.54 | 7.22 |
| At Risk | 4.55 | 7.36 | 7.03 |
| Need Attention | 6.48 | 4.59 | 4.52 |
| New | 8.85 | 4.46 | 4.28 |
| Inactive | 3.52 | 3.32 | 3.53 |

*Note: These are average RFM scores on a scale of 1 to 10.*

<table>
  <tr>
    <th colspan="2" align="Center">What does the data suggest?</th>
  </tr>
  <tr>
    <td colspan="2">
      <ul>
        <li>High Value customers score well in Recency, Frequency, and Monetary value. This is what we expect from this group.</li>
        <li>The High Value segment includes 15.6% of customers and brings in about 73% of customer revenue. The five largest customers account for about 23%.</li>
        <li>Customer 17244 generated £1.26 million and buys much more often than other customers. This may be a wholesale or supplier account.</li>
        <li>Losing one of these customers could have a major effect on revenue. Give each one a named contact.</li>
        <li>At Risk customers have high Frequency and Monetary scores but low Recency scores. They were valuable customers, but have started buying less recently.</li>
      </ul>
    </td>
  </tr>
</table>

## Q2. Which customers are at risk of churning?

The RFM page also tracks churn over time.

### What this means

All 439 churned customers are in the Inactive segment. Their past revenue was about £0.19M, so the immediate revenue exposure is modest.

The larger opportunity is the At Risk segment: 470 customers with about £0.61M in past revenue. Their last purchase was 28 to 44 days ago on average, and they have not yet churned.

A further 2,145 Inactive customers have not yet churned. They purchased within the last 90 days and may still be reached.

**Note:** The monthly churn rate falls in the final months because customers already flagged as churned cannot make another purchase. This does not necessarily mean churn is improving.

| Segment | Customers | Churned Customers | Avg. Days Since Last Purchase |
|---|---:|---:|---:|
| High Value | 812 | 0 | 5 |
| Loyal | 960 | 0 | 14 |
| At Risk | 470 | 0 | 36 |
| Need Attention | 189 | 0 | 20 |
| New | 177 | 0 | 6 |
| Inactive | 2,584 | 439 | 61 |


| ### What this means|
|---:|
|All 439 customers flagged as churned are in the Inactive segment. Their past revenue totals about £0.19M, so the revenue associated with customers already lost is modest.

The bigger opportunity is the At Risk segment. It includes 470 customers who have generated £0.61M in past revenue. They last purchased 28–44 days ago and have not yet reached the 90-day churn threshold.

Another 2,145 Inactive customers have not yet been flagged as churned. They purchased within the last 90 days and may still be re-engaged.

**Reading the monthly churn trend:** The lower rate in the final months may be due to the 90-day churn rule. Recent customers may not have had enough time to reach the threshold, so the drop does not necessarily mean churn has improved.|












