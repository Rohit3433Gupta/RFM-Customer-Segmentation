# RFM Customer Segmentation 📊

## Problem Statement
Companies often treat all customers the same way, sending identical 
marketing campaigns regardless of customer value. This wastes resources 
on low-value customers while failing to specially reward high-value ones. 
Businesses need a systematic way to **identify which customers matter most** 
and tailor strategies accordingly.

The goal of this project was to:
- Segment customers based on their purchasing behavior
- Identify high-value customers who deserve retention focus
- Flag at-risk customers who need re-engagement campaigns

## Tools Used
- Python (Pandas, Matplotlib, Seaborn)
- SQL (SQLite) for data extraction

## Approach
1. **Data Extraction** — Pulled customer order history using SQL joins 
   across Customers, Orders, and Order Details tables
2. **RFM Calculation** — Computed three key metrics per customer:
   - Recency: Days since last order
   - Frequency: Total number of orders
   - Monetary: Total amount spent
3. **Scoring** — Divided customers into quartiles (1-4) for each RFM 
   dimension and combined them into a total RFM score
4. **Segmentation** — Classified customers into 5 actionable segments: 
   Champions, Loyal Customers, Potential Loyalist, At Risk, Lost Customers

## Key Insights
- [Apne notebook ke output se segment % yahan daal]
- Champions contribute disproportionately high revenue despite being 
  a smaller customer group
- A meaningful portion of customers fall into "At Risk" — these need 
  immediate re-engagement before becoming "Lost"

## Business Recommendation
Prioritize loyalty rewards for Champions to maintain their engagement, 
and launch targeted win-back campaigns (discounts, personalized offers) 
for At-Risk