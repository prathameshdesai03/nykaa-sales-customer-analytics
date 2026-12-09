# Nykaa Sales & Customer Acquisition Analytics (Power BI)

An end-to-end business intelligence project built in **Power BI** to analyse order performance, customer cohorts, product categories, and marketing acquisition spend across Indian city tiers.

## Dataset Overview

| File | Records | Key Fields |
| :--- | :---: | :--- |
| `Orders.csv` | 3,028 | `Order ID`, `Order Date`, `Customer ID`, `Product ID`, `Quantity`, `Discount %`, `Order Type` |
| `Customers.csv` | 2,000 | `Customer ID`, `First Order Date`, `City`, `City Tier`, `Age Group`, `Acquisition Channel`, `Welcome Offer` |
| `Products.csv` | 29 | `Product ID`, `Product Name`, `Brand`, `Category`, `MRP (₹)` |
| `Channels.csv` | 4 | `Acquisition Channel`, `Channel Type`, `Spend Jun-Aug (₹)`, `What the money paid for` |

* **Categories covered:** Makeup, Skincare, Haircare, Bath & Body, and Fragrance across beauty and personal care brands.
* **Order segments:** First Orders (2,000) and Repeat Orders (1,028).
* **Acquisition channels:** Instagram Influencer, Google Ads, Organic, and Referral.

## Key Areas Analysed

* **Revenue & Order Performance:** Gross/discounted order value, order volume trends, and First Order vs. Repeat Order split.
* **Channel ROI & Acquisition:** Comparing paid vs. unpaid channel spend (Jun–Aug) against customer acquisition volume and retention.
* **Customer & Geographic Segmentation:** Performance across Metro, Tier 2, and Tier 3 cities, age groups, and welcome offer impact.
* **Category & Brand Insights:** Top-performing categories, brands, and discount patterns.

## Repository Structure

```text
├── Nayka.pbix       # Power BI report, data model, and DAX measures
├── Orders.csv       # Order-level transactional data
├── Customers.csv    # Customer profile and acquisition data
├── Products.csv     # Product catalogue and MRP details
├── Channels.csv     # Acquisition channel spend data
└── README.md        # Project documentation
