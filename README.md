📄 File Summary: 7e7b7ddf-c831-4962-b9ac-65210061ddc2.sql
This file includes SQL commands related to a Pizza Sales Database. It appears to have the following structure:

Tables Created:
pizza_types

pizzas

orders

order_details

Schema Outline:
pizza_types

sql
Copy
Edit
pizza_type_id VARCHAR PRIMARY KEY,
name TEXT,
category TEXT,
ingredients TEXT
pizzas

sql
Copy
Edit
pizza_id VARCHAR PRIMARY KEY,
pizza_type_id VARCHAR,
size TEXT,
price DECIMAL
orders

sql
Copy
Edit
order_id INT PRIMARY KEY,
date DATE,
time TIME
order_details

sql
Copy
Edit
order_details_id INT PRIMARY KEY,
order_id INT,
pizza_id VARCHAR,
quantity INT
Data Inserts:
The file also includes many INSERT INTO statements to populate the tables with sample pizza sales data.

✅ Common Queries You Can Run:
Total Sales by Pizza Type:

sql
Copy
Edit
SELECT pt.name, SUM(od.quantity * p.price) AS total_sales
FROM order_details od
JOIN pizzas p ON od.pizza_id = p.pizza_id
JOIN pizza_types pt ON p.pizza_type_id = pt.pizza_type_id
GROUP BY pt.name
ORDER BY total_sales DESC;
Most Popular Pizza:

sql
Copy
Edit
SELECT pt.name, SUM(od.quantity) AS total_quantity
FROM order_details od
JOIN pizzas p ON od.pizza_id = p.pizza_id
JOIN pizza_types pt ON p.pizza_type_id = pt.pizza_type_id
GROUP BY pt.name
ORDER BY total_quantity DESC
LIMIT 1;
Sales by Category:

sql
Copy
Edit
SELECT pt.category, SUM(od.quantity * p.price) AS revenue
FROM order_details od
JOIN pizzas p ON od.pizza_id = p.pizza_id
JOIN pizza_types pt ON p.pizza_type_id = pt.pizza_type_id
GROUP BY pt.category;
