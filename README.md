# Cross-Platform Digital Ads Performance & Funnel Efficiency (2024)

![Performance Overview](images/dashboard-page-1.png)
![Funnel & Efficiency](images/dashboard-page-2.png)

A Power BI analysis of **$11.11M in ad spend** and **$54.18M in revenue** across **Google Ads, Meta Ads and TikTok Ads** in 2024. The goal: compare platforms on return on ad spend (ROAS), locate where the click-to-conversion funnel differs, and recommend how to reallocate budget.

---

## Business Question

> Which platform deserves more budget, and which one needs fixing before it gets any?

## Headline Numbers

| Platform | Spend | % of Spend | % of Revenue | ROAS | CTR | CVR | CPC | CPA |
|---|---|---|---|---|---|---|---|---|
| TikTok Ads | $2.65M | 23.9% | 37.3% | **7.62x** | 5.53% | 4.71% | $1.02 | $21.67 |
| Meta Ads | $2.11M | 19.0% | 22.0% | 5.66x | 2.48% | 4.59% | $1.32 | $28.75 |
| Google Ads | $6.35M | 57.2% | 40.7% | 3.47x | 3.98% | 4.46% | $2.16 | $48.43 |
| **Overall** | **$11.11M** | 100% | 100% | **4.88x** | 3.85% | 4.58% | $1.56 | **$33.99** |

Google Ads also delivered the most conversions (131K, from 74M impressions), followed by TikTok (122K) and Meta (73K).

## Key Findings

**1. Budget and results are misaligned.** TikTok received 24% of spend and produced 37% of revenue. Google received 57% of spend and produced 41%.

**2. Platforms differ in the price of a click, not in the quality of the customer.** After the click, the three platforms look almost identical: conversion rates sit between 4.46% and 4.71%, and revenue per click is $7.47-$7.78. What differs is CPC, and since CPA = CPC / CVR, nearly the whole CPA gap comes from CPC. Google's CPC is 2.1x TikTok's, while its CVR is only about 5% lower. A conversion-rate fix on landing pages cannot explain a 2.2x CPA gap; bidding, keyword and targeting strategy are the more plausible levers.

**3. Meta's problem is click-through, not auction price.** Meta's impressions are cheaper than TikTok's (CPM $32.70 vs. $56.40), but its CTR is less than half (2.48% vs. 5.53%), so each click ends up costing more. This points toward creative and ad relevance rather than bidding. The data shows the pattern but cannot say why it happens.

**4. TikTok's lead is broad, not a single-segment effect.** It has the top ROAS in all 4 campaign types, all 5 industries, all 7 countries, and 11 of 12 months (Meta led in January).

**5. Returns fall as spend per campaign rises, on every platform.** Grouping campaign-day records by spend size, TikTok's ROAS drops from 14.25x (records under $2K) to 6.10x (records of $10K and above), and its CPA rises from $12.02 to $28.19. Even in the $10K+ group, TikTok (6.10x) still outperforms Google (2.92x) and Meta (4.09x, only 29 records).

## Recommendation

**Run a staged budget test on TikTok instead of a blanket increase.**

- Move budget in steps (for example 15-20% at a time) and track ROAS and CPA after each step. Finding 5 shows efficiency declines at larger spend sizes, so the point where TikTok's return flattens matters more than its current average.
- Fund the test from Google's weakest segments rather than cutting Google overall. Google's lowest ROAS is in USA Display (2.28x on $186K) and USA Shopping (2.31x on $225K).
- Before adding any Google spend, review bidding strategy, keyword mix and targeting. These drive its CPC, which is the source of its CPA gap.
- For Meta, test new creative to lift CTR. Its post-click funnel already converts as well as TikTok's.

## Limitations

- **The data is synthetic.** The Kaggle listing tags it as synthetic, so the analysis demonstrates a method and the specific numbers should not be read as real-market benchmarks.
- **Finding 5 compares different campaigns**, not one campaign as its budget grows, so it suggests diminishing returns without proving how a budget increase would perform.
- **The dataset has no profit margin**, so ROAS above 1 does not mean profit. It also does not document how revenue is attributed to each platform, and it covers one year only.

---

## Data

- **Source:** [Global Ads Performance (Google, Meta, TikTok)](https://www.kaggle.com/datasets/nudratabbas/global-ads-performance-google-meta-tiktok) on Kaggle (tagged synthetic)
- **File:** `global_ads_performance_dataset.csv` (included in this repo)
- **Size:** 1,800 rows x 14 columns, covering January 1 - December 30, 2024
- **Grain:** one row per campaign-day record by platform, campaign type, industry and country
- **Dimensions:** 3 platforms, 4 campaign types (Search, Display, Shopping, Video), 5 industries (E-commerce, EdTech, Fintech, Healthcare, SaaS), 7 countries (Australia, Canada, Germany, India, UAE, UK, USA)
- **Columns:** date, platform, campaign_type, industry, country, impressions, clicks, CTR, CPC, ad_spend, conversions, CPA, revenue, ROAS
- **Quality checks (Excel):** schema validation and checks for missing values, duplicates and baseline totals. No missing values or duplicate rows were found, and the row-level CTR, CPC, CPA and ROAS columns reconcile with the underlying columns within rounding.

## Data Model

- One fact table (`global_ads_performance_dataset`) and a dedicated `date_table` for monthly trends
- Slicers for platform, country and industry on both pages

### Measures

CTR, CVR, CPC, CPA and ROAS are calculated as a **ratio of totals** (for example, CPA = total spend / total conversions), not as an average of row-level values. The difference is large: averaging row-level CPA gives $29.20 for TikTok, while the correct ratio of totals gives $21.67.

Measures: `Total Spend`, `Total Revenue`, `ROAS`, `CTR`, `CVR`, `CPC`, `CPA`.

## Dashboard Pages

### 1. Performance Overview
Total spend, revenue, ROAS and CPA; ROAS by platform; share of spend vs. share of revenue by platform; monthly ROAS trend by platform.

### 2. Funnel & Efficiency
Impressions, clicks, CTR and CVR; CTR and CVR by platform; a table of funnel and cost metrics (impressions, clicks, conversions, CPC, CPA) by platform.

Both pages are built at 1920x1080.

## Tools

Microsoft Excel (data audit) · Power BI Desktop · DAX

## Repository Structure

```
Ads_Performance.pbix                  Power BI report
Ads_Performance.pdf                   Export of both pages
global_ads_performance_dataset.csv    Source data
README.md
```
