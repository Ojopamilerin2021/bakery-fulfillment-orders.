# bakery-fulfillment-orders.
This repository holds 'orders.csv', the daily order list for Sweet Crumbs Bakery(a fictional bakery).
##Who uses this file
The fulfillment team uses 'orders.csv' every morning to decide what to bake, pack and deliver. Each row is one customer order. If a row is wrong, the team packs the wrong items.
##Columns 
-order_id: unique number for each order
-customer: anonymized customer label
-item: product ordered
-quantity: number of units(must be 1 or more)
-delivery_date: date the order is delivered
-status: Pending or Packed
##Data rules
1. Every order_id appears exactly once.
2. Quantity is always greater than 0.
