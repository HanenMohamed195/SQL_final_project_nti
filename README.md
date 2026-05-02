# SQL_final_project_nti
#About this project

This project was part of my journey in the "Ministry of Communications scholarship (Data Analysis track)".  
I worked on a real-world simulation of a bike store company database to extract business insights using "SQL".

The goal is to Answer 24 business questions — from the simplest (like customer names) to the more strategic (like revenue per store, most liked brand, rejected orders, and sales performance by state)

#Tools Used
SQL Server and BikeStore Database (provided by the scholarship)

#Sample Query
SELECT order_id,SUM(list_price * quantity * (1 - discount)) AS total_price_per_order
FROM order_items
GROUP BY order_id;
