## _French C2C Fashion E-Commerce Analysis (SQLite)_

An exploratory SQL analysis examining user demographics and marketplace activity on a French peer-to-peer (C2C) fashion platform in 2020, assessing cross-border engagement and online shopping patterns during COVID-19 and the Brexit transition period.

[Click for SQL Script](./Project%202/SQL%20Script) | [Kaggle Dataset](./https://www.kaggle.com/datasets/jmmvutu/ecommerce-users-of-a-french-c2c-fashion-store) (License: CC-BY-NC-SA 4.0)



---

**Key Questions & Findings**

* France vs. U.K. Sell-Through Rate (Brexit Context): 

  - U.K. sellers achieved a slightly higher average sell-through rate (2.17) than French sellers (2.09) among active listings (products sold / products listed), showing stronger inventory conversion.

* User Engagement (France vs. U.K.): 
  - Filtering for users active within the last 30 days, French users scored higher in average account tenure, follower count, and product quality pass rate—indicating higher social engagement despite lower sell-through than the U.K.
    
• Primary Sales Driver (COVID-19 Context): 
  - Among active sellers (>20 items sold), product assortment (5 sellers) outweighed timely login responsiveness (2 sellers) and product quality pass rate as the top differentiator driving high sales volume.

---  

**Data & Column Mapping**

• Environment: SQLite 3 via SQLiteOnline (raw Kaggle CSV omitted due to file size)

• Key Fields (mapped from SQLiteOnline's default c1–c24 import headers):
	• c3: Country (France, Royaume-Uni) | c5: Followers | c8: Products Listed | c9: Products Sold
	• c10: Quality Pass Rate | c20: Days Since Last Login | c23: Account Tenure

---

**SQL techniques used**

• CTEs (WITH) & UNION ALL: Isolated and combined French vs. U.K. active user engagement metrics.

• Conditional Logic (CASE WHEN): Segmented top sellers into STRONG ASSORTMENT, STRONG PRODUCT, and STRONG ATTENTION tiers.

• Safe Math & Filtering: Used NULLIF() to prevent division-by-zero errors alongside AVG(), ROUND(), GROUP BY, and multi-condition WHERE filters.




