# Olist Dataset Understanding #

## customers_dataset

One row represents:
One customer data

Primary Key:
customer_id

Connected To:
orders

--------------------------------
## geolocation

One row represents:
One location

Connected To:
customers_dataset

----------------------
## orders_items

One row represents:
One product within one order

Primary Key:
order_id

Foreign Key:
product_id
seller_id
order_id

Connected To:
product, seller
----------------------
## orders_payment

One row represents:
One payment transaction 

Connected To:
order_list
-----------------------
## orders_review

One row represents:
One order review

Primary Key:
review_id

Foreign Key:
order_id

Connected To:
order_items
--------------------
## orders_dataset

One row represents:
One Order 

Primary Key:
order_id

Foreign Key:
customer_id

Connected To:
customers_dataset

--------------------

## product_dataset

One row represents:
One product detail

Primary Key:
product_id

Connected To:
order_items
---------------------
## seller_dataset

One row represents:
One seller data

Primary Key:
seller_id


Connected To:
order_items
----------------------
## product_category

One row represents:
One product category

Connected To:
product_dataset


---------------
## Finding 1

Customer satisfaction decreases as delivery time increases.

Average delivery days by review score:

5 stars → 10.2 days
4 stars → 11.8 days
3 stars → 13.8 days
2 stars → 16.2 days
1 star  → 20.9 days

Business implication:
Improving logistics and reducing delivery time can increase customer satisfaction.