## Queries

### Question 1:- Retrieve all customers who have placed an order in the last 30 days.

### Answer:

```sql
SELECT DISTINCT cus.* FROM customers cus JOIN orders ord ON cus.id = ord.customer_id WHERE order_date >= CURDATE() - INTERVAL 30 DAY;
```

> [!NOTE]
>
> -- DISTINCT - used to avoid duplicates in records.
>
> -- JOIN - used to get order data like [order_date & customer_id] which is used in the condition to filter customers table.
>
> -- WHERE - used to filter the records. [here I used to get the user record who are ordered for last 30 days]
>
> -- cus._ - It's a shorted form of 'Count(_) AS cus'.

### Output

```output
id	name	email	address
1	Leoalex	leoalex@gmail.com	Door no, Street name, District name, City name, State name, Country name
2	Samxavier	samxavier@gmail.com	Door no, Street name, District name, City name, State name, Country name
3	Thomas	thomas@gmail.com	Door no, Street name, District name, City name, State name, Country name
```

---

### Question 2:- Get the total amount of all orders placed by each customer.

### Answer:

```sql
SELECT cus.name AS Customer_Name, SUM(ord.total_amount) AS Total_Spent FROM customers cus JOIN orders ord ON cus.id = ord.customer_id GROUP BY cus.id;
```

> [!NOTE]
>
> -- SUM - it's build-in function used to add all integer value.
>
> -- GROUP BY - used to gather data based on specific column [here I used gather data based on customer id]

### Output

```output
Customer_Name	Total_Spent
Leoalex	1500.00
Samxavier	2000.00
Thomas	750.00
kala	1000.00
```

---

### Question 3:- Update the price of Product C to 45.00.

### Answer:

```sql
-- Showing table content before change
SELECT * FROM products;

UPDATE products SET price = 45.00 WHERE products.id = 3;

-- Showing table content after change
SELECT * FROM products;

```

> [!NOTE]
>
> -- SUM - it's build-in function used to add all integer value.
>
> -- GROUP BY - used to gather data based on specific column [here I used gather data based on customer id]

### Output

**Before Change**

```output
id	name	price	description	discount
1	Shoes	255.00	Fashionable shoes for the males
2	XBox GamePad	100.00	XBox controller for PC with wireless connection
3	Tablet	20.00	Latest android tablet with android version 15
4	Smart Phone	2100.00	Latest phone with great performances & handle-held
```

**After Change**

```output
id	name	price	description	discount
1	Shoes	255.00	Fashionable shoes for the males
2	XBox GamePad	100.00	XBox controller for PC with wireless connection
3	Tablet	45.00	Latest android tablet with android version 15
4	Smart Phone	2100.00	Latest phone with great performances & handle-held
```

---

### Question 4:- Add a new column discount to the products table.

### Answer:

```sql
-- Showing table content before change
DESC products;

ALTER TABLE products ADD COLUMN discount DECIMAL(2, 2) DEFAULT 00.00;

-- Showing table content after change
DESC products;

```

> [!NOTE]
>
> -- ALTER TABLE - it's keyword for changing the table struture.
>
> -- ADD COLUMN - it's keyword to add column with their datatype.
>
> -- DEFAULT - it's a keyword for setting default values.[here I used to set default values in discount column instead of having null].

### Output

**Before Change**

```output
Field	Type	Null	Key	Default	Extra
id	int	NO	PRI		auto_increment
name	varchar(200)	NO
price	decimal(10,2)	YES
description	text	YES
```

**After Change**

```output
Field	Type	Null	Key	Default	Extra
id	int	NO	PRI		auto_increment
name	varchar(200)	NO
price	decimal(10,2)	YES
description	text	YES
discount	decimal(2,2)	YES		0.00
```

---

### Question 5:- Retrieve the top 3 products with the highest price.

### Answer:

```sql
SELECT DISTINCT name, price from products ORDER BY price DESC LIMIT 3;
```

> [!NOTE]
>
> -- ORDER BY - It's keyword used to arrange records in ascending / descending order. By default it's in ascending. Ascending represent as ASC & Descending represent as DESC [here I used to arrange the record in descending order to get highest to lowest of price]
>
> -- LIMIT - It's keyword used to get only a specific number of records.[here I used to show only top 3 records]

### Output

```output
name	price
Smart Phone	2100.00
Shoes	255.00
XBox GamePad	100.00
```

---

### Question 6:- Get the names of customers who have ordered Product A.

### Answer:

```sql
CREATE TABLE order_items(
id INT AUTO_INCREMENT PRIMARY KEY,
order_id INT,
product_id INT,
quantity INT,
FOREIGN KEY(order_id) REFERENCES orders(id),
FOREIGN KEY(product_id) REFERENCES products(id)
 );

INSERT INTO order_items (order_id, product_id, quantity) VALUES (2, 1, 3), (1, 2, 2), (3, 3, 1), (4,4,4), (3, 1, 4);

SELECT cus.name AS CUSTOMER_NAME FROM customers cus
JOIN orders ord ON cus.id = ord.customer_id
JOIN order_items ord_it ON ord.id = ord_it.order_id
JOIN products prod ON prod.id = ord_it.product_id
WHERE prod.name = 'Shoes';

```

### Output

```output
	CUSTOMER_NAME
	Thomas
	Samxavier
```

---

### Question 7:- Join the orders and customers tables to retrieve the customer's name and order date for each order.

### Answer:

```sql
SELECT DISTINCT cus.name AS Customer_Name, ord.order_date AS Order_Date FROM customers cus JOIN orders ord ON cus.id = ord.customer_id;
```

### Output

```output
Customer_Name	Order_Date
Leoalex	2025-11-23
Samxavier	2025-11-08
Thomas	2025-10-19
Thomas	2025-11-23
kala	2025-10-14
```

---

### Question 8:- Retrieve the orders with a total amount greater than 150.00.

### Answer:

```sql
SELECT * FROM orders WHERE total_amount > 150;
```

> [!NOTE]
>
> -- Used WHERE CLAUSE for checking the total_amount of an order is greater than 150.

### Output

```output
id	customer_id	order_date	total_amount
1	1	2025-11-23	1500.00
2	3	2025-10-19	700.00
3	2	2025-11-08	2000.00
4	4	2025-10-14	1000.00
```

---

### Question 9:- Normalize the database by creating a separate table for order items and updating the orders table to reference the order_items table.

### Answer:

```sql
CREATE TABLE order_items(
id INT AUTO_INCREMENT PRIMARY KEY,
order_id INT,
product_id INT,
quantity INT,
FOREIGN KEY(order_id) REFERENCES orders(id),
FOREIGN KEY(product_id) REFERENCES products(id)
 );

INSERT INTO order_items (order_id, product_id, quantity) VALUES (2, 1, 3), (1, 2, 2), (3, 3, 1), (4,4,4), (3, 1, 4);
```

### Output

```output
Field	Type	Null	Key	Default	Extra
id	int	NO	PRI		auto_increment
order_id	int	YES	MUL
product_id	int	YES	MUL
quantity	int	YES
```

---

### Question 10:- Retrieve the average total of all orders.

### Answer:

```sql
SELECT AVG(total_amount) AS average_total FROM orders;
```

> [!NOTE]
>
> -- AVG - it's build-in function to get average of given values.

### Output

```output
average_total
1050.000000
```
