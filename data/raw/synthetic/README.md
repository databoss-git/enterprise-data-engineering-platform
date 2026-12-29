# Synthetic E-Commerce Dataset — SQL Zero to Hero

All records in this dataset are synthetic and generated for learning. They do not represent real people or businesses.

## Files
- customers.csv: one row per customer
- sellers.csv: one row per seller
- products.csv: one row per product
- orders.csv: one row per order
- order_items.csv: one row per product line within an order
- order_payments.csv: one row per payment record (an order can have multiple records)
- order_reviews.csv: one row per review (not every order has a review)
- marketing_campaigns.csv: one row per campaign
- website_sessions.csv: one row per website session

## Suggested learning
1. Explore tables, columns, data types, and row counts.
2. Identify primary keys and foreign keys.
3. Practice WHERE, ORDER BY, LIMIT, and NULL handling.
4. Practice JOINs and understand row multiplication.
5. Practice GROUP BY, CASE WHEN, CTEs, and window functions.
6. Build business metrics and validate them.

## Important grain notes
- orders: one row per order
- order_items: one row per item line
- order_payments: one row per payment record
- order_reviews: one row per review
- website_sessions: one row per session

The synthetic tables are designed to demonstrate one-to-many relationships and realistic SQL exercises. They are not intended to be a perfectly reconciled financial ledger.
