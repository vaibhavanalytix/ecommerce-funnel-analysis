# E-Commerce Purchase Funnel Analysis (1 Oct 2019 Sample)

## Problem Statement

E-commerce platforms typically assume a linear purchase funnel 
(view -> cart -> purchase) and design abandonment-recovery strategies 
around it. This analysis examines whether that assumption holds for 
this dataset, and segments user behavior across the funnel stages to 
identify the actual purchase paths users take, with the goal of 
informing where funnel optimization efforts (cart experience vs. 
direct-buy flow) would have the most impact.

## Dataset

- Source: Kaggle - E-commerce Behavior Data (REES46 dataset by Wafaa EL Husseini)
- Scope used: 1,048,575 clickstream events (view/cart/purchase) from 
  1 October 2019, 00:00 to 17:27 UTC (~17.5 hours). The file I worked with 
  was cut at Excel's row limit, so this is a sample, not the full month.
- Fields: event_time, event_type, product_id, category_id, category_code, 
  brand, price, user_id, user_session

## Key Findings

1. **The funnel is not sequential.** 65% of purchase sessions (9,613 of 
   14,693) had no cart event at all.

2. **Direct purchases dominate.** Among 12,774 unique purchasers, 62.54% 
   (7,989 users) bought without ever adding an item to cart. That is 
   about 1.7x the 4,782 users who completed view -> cart -> purchase.

3. **"Add to cart" is a weak signal in this sample.** Cart-abandonment 
   framing would misrepresent buyer behavior here, since most conversions 
   bypass the cart, likely through direct/"buy now" flows.

4. **Revenue in the sample window:** 5,566,814 (currency units as given 
   in the dataset), with electronics - smartphones as the leading 
   category by purchase volume.

5. **Data quality:** category_code was missing in 31.9% of events and 
   brand in 14.8%. Even among completed purchases, 3,692 had no category. 
   They were kept as "unknown" instead of dropped.

## Business Implication

If most buyers convert without using the cart, cart-recovery campaigns 
(e.g., abandoned cart emails) may yield limited return, and effort may be 
better spent on the direct-purchase flow. This should be validated on the 
full month of data.

## Limitations

- Sample covers ~17.5 hours of one day, so it cannot show weekly or 
  monthly patterns.
- Short window: users who added to cart before the window can appear as 
  "direct buyers", so the 62.54% may be overstated.
- Dashboard "Direct Buy Users" (7,989) = purchasers minus carters. The 
  notebook count that requires a view event is 7,963 (26 users difference).

## Dashboard Features

- 5 KPI cards: Unique Viewers, Unique Purchasers, View-to-Purchase Rate, 
  % Direct Buy, Total Revenue
- User Segmentation chart (view-only, cart-no-purchase, direct-buy, 
  full-funnel users)
- Top 5 Categories by Purchase Volume
- Average Price by Category
- Top 5 Brands by Purchase Volume
- Category and Brand slicers
- Summary/Dashboard toggle view (bookmarks)

## Tools Used

- **Python** (pandas, numpy) - data cleaning and exploratory analysis
- **Jupyter Notebook** - exploration and documentation
- **Power BI** - interactive dashboard with DAX measures

## Project Structure

```
ecommerce-funnel-analysis/
├── data/              # raw dataset (not pushed - see .gitignore)
├── notebooks/         # exploration notebook (01_exploration.ipynb)
├── outputs/           # cleaned dataset export
├── dashboards/        # Power BI dashboard (.pbix) and screenshot
└── README.md
```

## Dashboard

![alt text](Dashboard_Image.png)

## Dashboard

*Interactive dashboard with KPIs, funnel segmentation, category/brand 
breakdowns, and a Summary/Dashboard toggle view.*
