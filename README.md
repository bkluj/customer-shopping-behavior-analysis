# Customer Shopping Behavior Analysis

A small end-to-end data analysis project based on customer shopping transactions.  
The goal was to clean the data, explore customer behavior, answer business questions with SQL, and build a Power BI dashboard with the most important KPIs.

## Project overview

The dataset contains **3,900 transactions** and **18 columns** describing customers, purchases, subscriptions, discounts, shipping types and review ratings.

Main business questions:

- Which customer groups generate the most revenue?
- Do subscribers spend more than non-subscribers?
- Which products and categories perform the best?
- How do discounts, shipping type and age groups affect spending?
- What should be shown on a simple business dashboard?

## Files in this repository

```text
.
├── data/customer_shopping_behavior.csv                     # raw dataset
├── sql/Customer.sql                                        # SQL analysis queries
├── report/customer_behaviour_report.pdf                    # project report / documentation
├── dashboard/customer_behaviour_dashboard.pdf              # Power BI dashboard
├── powerbi/CustomerBehaviourDashboard.pbix                 # Power BI file
├── Customer_shopping_behaviour_analysis_presentation.pdf   # presentation
└── README.md
```

## Tools used

- **Python**
- **Pandas**
- **pgAdmin 4**
- **PostgreSQL**
- **SQLAlchemy**
- **SQL**
- **Power BI**

## Project workflow

```text
Raw CSV data
    ↓
Python / Pandas preprocessing
    ↓
Cleaned dataset
    ↓
PostgreSQL database
    ↓
SQL business analysis
    ↓
Power BI dashboard
    ↓
PDF report and presentation
```

## Dataset

Important columns:

- `Customer ID`
- `Age`
- `Gender`
- `Item Purchased`
- `Category`
- `Purchase Amount (USD)`
- `Location`
- `Season`
- `Review Rating`
- `Subscription Status`
- `Shipping Type`
- `Discount Applied`
- `Promo Code Used`
- `Previous Purchases`
- `Payment Method`
- `Frequency of Purchases`

Basic dataset summary:

| Metric | Value |
|---|---:|
| Rows | 3,900 |
| Columns | 18 |
| Missing values | 37 |
| Missing column | Review Rating |
| Average purchase amount | 59.76 |
| Average review rating | 3.75 |

## Data cleaning and preparation

The data was prepared in Python with Pandas.

Main steps:

1. Loaded the CSV file.
2. Checked basic information with `df.info()` and `df.describe()`.
3. Found **37 missing values** in `Review Rating`.
4. Filled missing review ratings using the median rating within each product category.
5. Cleaned column names:
   - converted names to lowercase,
   - replaced spaces with underscores,
   - renamed `purchase_amount_(usd)` to `purchase_amount`.
6. Created age groups using `pd.qcut()`:
   - Young adult
   - Adult
   - Middle-aged
   - Senior
7. Mapped purchase frequency text values into days, for example:
   - Weekly → 7
   - Fortnightly / Bi-weekly → 14
   - Monthly → 30
   - Quarterly / Every 3 Months → 90
   - Annually → 365
8. Checked that `discount_applied` and `promo_code_used` contain the same values.
9. Dropped `promo_code_used` because it duplicated `discount_applied`.
10. Exported the cleaned data and loaded it into PostgreSQL.

Example connection code:

```python
import os
from sqlalchemy import create_engine

username = os.getenv("POSTGRES_USER", "postgres")
password = os.getenv("POSTGRES_PASSWORD")
host = os.getenv("POSTGRES_HOST", "localhost")
port = os.getenv("POSTGRES_PORT", "5432")
database = os.getenv("POSTGRES_DB", "customer_behaviour")

engine = create_engine(
    f"postgresql+psycopg2://{username}:{password}@{host}:{port}/{database}"
)

# loading df into PostgreSQL
table_name = "customer"
df.to_sql(table_name, engine, if_exists='replace', index=False)
```

## SQL analysis

The SQL file contains queries answering questions such as:

- total revenue by gender,
- customers who used a discount and spent more than average,
- top products by review rating,
- average purchase amount by shipping type,
- subscriber vs non-subscriber spending,
- products with the highest discount rate,
- customer segmentation into New, Returning and Loyal,
- top 3 products in each category,
- repeat buyers by subscription status,
- revenue contribution by age group.

Example query:

```sql
SELECT
    gender,
    SUM(purchase_amount) AS revenue
FROM customer
GROUP BY gender;
```

## Main findings

### Revenue by gender

Male customers generated more total revenue than female customers.

| Gender | Revenue |
|---|---:|
| Male | 157,890 |
| Female | 75,191 |

### Subscription status

Subscribers did not spend more on average in this dataset.

| Subscription status | Customers | Total revenue | Average spend |
|---|---:|---:|---:|
| No | 2,847 | 170,436 | 59.87 |
| Yes | 1,053 | 62,645 | 59.49 |

### Customer segments

Most customers are loyal customers with more than 10 previous purchases.

| Segment | Customers |
|---|---:|
| Loyal | 3,116 |
| Returning | 701 |
| New | 83 |

### Top discounted products

Products with the highest percentage of purchases with discounts applied:

| Product | Discount rate |
|---|---:|
| Hat | 50.00% |
| Sneakers | 49.66% |
| Coat | 49.07% |
| Sweater | 48.17% |
| Pants | 47.37% |

### Revenue by age group

Young adults generated the highest total revenue, but revenue was quite evenly distributed between age groups.

| Age group | Revenue |
|---|---:|
| Young adult | 62,143 |
| Middle-aged | 59,197 |
| Adult | 55,978 |
| Senior | 55,763 |

### Top products by category

| Category | Top products |
|---|---|
| Accessories | Jewelry, Sunglasses, Belt |
| Clothing | Blouse, Pants, Shirt |
| Footwear | Sandals, Shoes, Sneakers |
| Outerwear | Jacket, Coat |

## Power BI dashboard

A Power BI dashboard was created to show the main KPIs and trends.

Dashboard includes:

- number of customers,
- average purchase amount,
- average review rating,
- subscription split,
- revenue by category,
- sales by category,
- revenue by age group,
- number of sales by age group,
- filters for subscription status, gender, category and shipping type.

Main dashboard KPIs:

| KPI | Value |
|---|---:|
| Number of customers | 3.90K |
| Average purchase amount | 59.76 |
| Average review rating | 3.75 |
| Subscribed customers | 27% |
| Non-subscribed customers | 73% |

## How to run the project

1. Clone the repository:

```bash
git clone https://github.com/bkluj/customer-shopping-behavior-analysis.git
cd customer-shopping-behavior-analysis
```

2. Install required Python packages:

```bash
pip install pandas sqlalchemy psycopg2-binary
```

3. Open the dataset:

```python
import pandas as pd

df = pd.read_csv("data/customer_shopping_behavior.csv")
```

4. Run the preprocessing steps in Python.

5. Create a PostgreSQL database named:

```text
customer_behaviour
```

6. Load the cleaned dataframe into PostgreSQL.

7. Run SQL queries from:

```text
sql/Customer.sql
```

8. Open the Power BI dashboard/report file or check the PDF report.
![Power BI Dashboard](dashboard/customer_behaviour_dashboard.png)

## Possible improvements

Things that could be improved later:

- add a Jupyter Notebook with the full cleaning process,
- add a `.pbix` Power BI file,
- add dashboard screenshots directly inside the README,
- create more visualizations in Python,
- build a small prediction model for customer spending or subscription status,

## Project status

Finished basic version:

- data cleaning done,
- SQL analysis done,
- Power BI dashboard created,
- PDF report and presentation prepared.
