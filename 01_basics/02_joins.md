# Joins (INNER, OUTER, CROSS) 

What is a LEFT ANTI JOIN? How is it different from LEFT JOIN?
Answer- 
A LEFT ANTI JOIN returns only the rows from the left table that do not have a match in the right table.
 LEFT JOIN, which returns all rows from the left table and matching rows from the right (NULL if no match).

Key Insight:
LEFT ANTI JOIN effectively filters out all rows from the left table that have matching rows in the right table, returning only unmatched rows.

__________________________________________

**********
orders

id	customer_id	order_date
1	101	2023-01-10
2	102	2023-01-11
3	NULL	2023-01-12

***********
customers

id	name
101	Alice
102	Bob

*******************************
SELECT *
FROM orders o
LEFT ANTI JOIN customers c
ON o.customer_id = c.id;

This query helps identify orphaned records — such as orders that are not linked to any customer.

Expected Output:
id	customer_id	order_date
3	NULL	2023-01-12





