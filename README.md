# Online Retail II: who brings recurring revenue, and what do cancellations cost?

Analysis of two years of transactions (Dec 2009 to Dec 2011) from a UK online gift retailer, built with Python (pandas) and a four-page Power BI report.

**Business question:** among identified customers, who generates recurring revenue, how much revenue is lost to cancellations, and how does retention evolve by first-purchase cohort?

## Key findings

1. **Revenue is concentrated.** Champions are 23.7% of identified customers (1,389 of 5,851) but 69.3% of their revenue. The top 1% of accounts (59 customers) alone bring 31.3%.
2. **Cancellations are small overall.** Cancelled value is $407,465 against $19,388,727 of sales, a rate of 2.10%.
3. **Two months break the pattern.** The monthly cancellation rate spikes to 5.4% in May 2010 and 6.2% in April 2011. The data does not explain why, so no cause is claimed.
4. **At risk customers cancel the most:** about 5.0% of their value is cancelled, against 1.9% to 2.2% in every other segment.
5. **Retention after the first month is low.** For the 2010 and 2011 cohorts, the share of new customers who buy again one month later has a median of about 20% (range 9% to 32%).
6. **Revenue peaks every November** (Nov 2010 and Nov 2011).

## Data

[Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) (UCI Machine Learning Repository), licensed CC BY 4.0. 1,067,371 raw rows in two sheets that overlap between 1 and 9 Dec 2010. Invoices starting with `C` are cancellations.

The raw file is not in this repository. Download it from UCI and place it in the project folder.

## Method

- Overlap between the two sheets removed (22,523 rows).
- Every line classified (`sale`, `cancellation`, and non-product lines such as postage), and same-hour cancellation/sale reversal pairs matched.
- **Customers without an ID are excluded** from RFM and cohorts but **kept in total revenue and cancellation totals**.
- RFM segments: Champions, Loyal, At risk, New / promising, Hibernating. The RFM is a static snapshot taken after the last invoice date.
- Cohorts are defined by month of first purchase. **December 2011 is excluded** (partial month).

## Power BI report

| Page | Content |
|---|---|
| Overview | Sales, cancelled value, cancellation rate, active customers, monthly sales |
| Customer value | Share of customers vs share of revenue by segment, cancellation rate by segment, top 1% share |
| Cancellations | Monthly cancellation rate |
| Retention | Cohort retention heatmap |

## Limitations

- **No cost or margin data**, so this measures revenue, not profit.
- Sales are not inventory: no stock data.
- **December 2009 cohort is mixed:** the dataset starts there, so it includes customers whose real first purchase was earlier. Its retention is not comparable with later cohorts.
- **December 2011 is a partial month** (data ends 9 Dec 2011) and is excluded from cohorts.
- **Customer 15098** has one outlier invoice (556444) that left about 38,970 GBP uncancelled in the data. It appears as a top 1% account in the "New / promising" segment and inflates that account's value.
- About 22% of sale lines have no customer ID and cannot be analysed at customer level.
- The May 2010 and April 2011 cancellation spikes are unexplained.
- Exact duplicate lines were kept: the data does not let me tell duplicates from legitimate repeated lines.

## Files

- `retail_analysis.ipynb`: cleaning, RFM, cohorts and exports
- `Projeto3.pbix`: Power BI report (rename as you prefer)
- `output/`: CSVs loaded into Power BI (not versioned, see `.gitignore`)

## Data source

Online Retail II. UCI Machine Learning Repository, CC BY 4.0. https://archive.ics.uci.edu/dataset/502/online+retail+ii
