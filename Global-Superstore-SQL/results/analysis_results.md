# Global Superstore – SQL Analysis Results

This document presents the key findings obtained from the SQL-based analysis of the Global Superstore dataset using Oracle SQL.

---

## 1. Data Overview

The dataset contains three tables: ORDERS, RETURNS, and PEOPLE.

| Metric | Value |
|---|---:|
| Total transaction records | 51,290 |
| Unique orders | 25,728 |
| Unique customers | 17,415 |
| Returned orders | 1,079 |
| Dataset start date | 01-Jan-2012 |
| Dataset end date | 31-Dec-2015 |

## 2. Data Quality Analysis

Several validation checks were performed to evaluate data consistency and reliability.

| Validation | Result |
|---|---:|
| Unique ROW_ID values | 51,290 |
| Negative sales records | 0 |
| Zero sales records | 0 |
| Negative profit records | 12,544 |
| Invalid quantity records | 0 |
| Ship dates earlier than order dates | 0 |

**Key observation:**

Negative profit values were treated as valid business outcomes rather than data quality errors, as they represent loss-making transactions.

## 3. Category Profitability Analysis

| Category | Total Records | Loss Records | Loss Percentage | Total Profit |
|---|---:|---:|---:|---:|
| Office Supplies | 31,289 | 7,008 | 22.40% | 518,595.83 |
| Furniture | 9,860 | 3,112 | 31.56% | 285,082.73 |
| Technology | 10,141 | 2,424 | 23.90% | 663,778.73 |

**Key findings:**

- Furniture has the highest proportion of loss-making transaction records at 31.56%.
- Technology generates the highest total profit.
- All three categories remain profitable overall.

## 4. Discount and Shipping Cost Analysis

| Category | Avg. Discount (Loss Records) | Avg. Discount (Profitable Records) | Avg. Shipping Cost (Loss Records) | Avg. Shipping Cost (Profitable Records) |
|---|---:|---:|---:|---:|
| Furniture | 0.400 | 0.061 | 36.84 | 48.30 |
| Office Supplies | 0.484 | 0.037 | 10.05 | 14.00 |
| Technology | 0.420 | 0.046 | 34.35 | 54.93 |

**Key observation:**

Loss-making records have substantially higher average discounts across all three categories. This indicates an association between discount levels and transaction profitability, but does not establish causation.

## 5. Product-Level Loss Analysis

The following products had the largest aggregated negative profit among their loss-making records.

| Product | Category | Loss Records | Aggregated Negative Profit |
|---|---|---:|---:|
| Cubify CubeX 3D Printer Double Head Print | Technology | 2 | -9,239.97 |
| Hoover Stove, White | Office Supplies | 5 | -6,941.32 |
| GBC DocuBind P400 Electric Binding System | Office Supplies | 3 | -6,859.39 |
| Apple Smart Phone, Full Size | Technology | 11 | -6,561.11 |
| Motorola Smart Phone, Cordless | Technology | 8 | -6,511.94 |
| Samsung Smart Phone, Cordless | Technology | 7 | -6,191.94 |
| Cisco Smart Phone, Cordless | Technology | 12 | -5,516.26 |
| Nokia Smart Phone, Full Size | Technology | 13 | -5,286.49 |
| Lexmark MX611dhe Monochrome Laser Printer | Technology | 3 | -5,269.97 |
| GBC Ibimaster 500 Manual ProClick Binding System | Office Supplies | 6 | -5,098.57 |

These figures represent the sum of negative-profit records for each product, not the product's overall profit across all transactions.

## 6. Return Analysis

### Overall Return Rate

| Metric | Value |
|---|---:|
| Total unique orders | 25,728 |
| Returned orders | 1,079 |
| Overall return rate | 4.19% |

### Regional Return Rate

| Region | Total Orders | Returned Orders | Return Rate |
|---|---:|---:|---:|
| Southern US | 822 | 44 | 5.35% |
| Southern Europe | 1,098 | 55 | 5.01% |
| Eastern US | 1,401 | 69 | 4.93% |
| Southern Africa | 241 | 11 | 4.56% |
| Eastern Asia | 1,162 | 53 | 4.56% |
| Oceania | 1,743 | 78 | 4.48% |

Southern US has the highest return rate among the analyzed regions.

### Category Return Rate

| Category | Total Orders | Returned Orders | Return Rate |
|---|---:|---:|---:|
| Technology | 8,428 | 365 | 4.33% |
| Furniture | 8,222 | 353 | 4.29% |
| Office Supplies | 19,464 | 806 | 4.14% |

Note: Orders containing products from multiple categories may be counted in more than one category. Category order counts are therefore not additive.

## 7. Regional Sales and Profitability

Selected regional results:

| Region | Total Sales | Total Profit | Profit Margin |
|---|---:|---:|---:|
| Western Europe | 1,731,929.67 | 218,433.51 | 12.61% |
| Central America | 1,223,100.63 | 158,981.65 | 13.00% |
| Southern Asia | 866,572.68 | 159,336.43 | 18.39% |
| Eastern Europe | 310,033.44 | 77,084.88 | 24.86% |
| Western Asia | 317,106.96 | -53,921.67 | -17.00% |
| Western Africa | 173,878.81 | -50,407.79 | -28.99% |
| Central Asia | 19,311.46 | -7,282.01 | -37.71% |

**Key findings:**

- Western Europe generates the highest sales and total profit among the listed regions.
- Eastern Europe has the highest profit margin among the regions included in the manager mapping.
- Western Asia, Western Africa, and Central Asia report negative overall profit.

## 8. Customer Contribution Analysis

Pareto analysis was used to evaluate how customer sales contribute to total revenue.

| Metric | Result |
|---|---:|
| Total customers | 17,415 |
| Customers required to reach 80% of sales | 5,645 |
| Customer share | 32.41% |

Approximately 32.41% of customers contribute 80% of total sales, indicating that sales contribution is concentrated among a subset of customers.

## 9. RFM Customer Segmentation

RFM analysis was conducted using a snapshot date of 01-Jan-2016.

- Recency: Number of days since the customer's last purchase.
- Frequency: Number of distinct orders.
- Monetary: Total sales generated by the customer.

### Customer Segments

| Segment | Customer Count | Percentage | Average Customer Sales |
|---|---:|---:|---:|
| At Risk | 3,534 | 20.29% | 652.76 |
| Lost Customers | 3,432 | 19.71% | 487.82 |
| Potential / Other | 3,060 | 17.57% | 469.19 |
| Loyal Customers | 2,842 | 16.32% | 691.75 |
| Champions | 2,358 | 13.54% | 1,822.25 |
| Recent Customers | 2,189 | 12.57% | 439.89 |

### Key Insights

- At Risk and Lost Customers account for approximately 40% of the customer base.
- Champions have the highest average customer sales value.
- Loyal Customers represent an opportunity for continued retention and relationship development.
- Potential / Other customers may benefit from more detailed behavioral analysis.

## 10. Conclusion

The SQL analysis highlights several business opportunities:

1. Review discount strategies to better understand their relationship with profitability.
2. Investigate products and regions with persistent negative profit.
3. Monitor regional and category-level return rates.
4. Develop customer retention strategies for At Risk and Lost Customers.
5. Maintain strong relationships with Champions and Loyal Customers.

The project demonstrates how Oracle SQL can be used to transform transactional data into actionable business insights.
