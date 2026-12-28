# Advanced-Relational-Database-Optimization
Advanced DBMS Practical Project

-- STEP 1: CREATE DATABASE

CREATE DATABASE AdvancedDB;

-- Select Database
USE AdvancedDB;

-- Verify Database
SHOW DATABASES;

-- Check Selected Database



-- STEP 2: DATABASE NORMALIZATION
USE AdvancedDB;

-- 1. SUPPLIERS TABLE
CREATE TABLE Suppliers (
    supplier_id INT PRIMARY KEY AUTO_INCREMENT,
    supplier_name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE,
    city VARCHAR(50)
);

-- 2. CUSTOMERS TABLE
CREATE TABLE Customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    phone VARCHAR(15),
    city VARCHAR(50)
);

-- 3. CATEGORIES TABLE
CREATE TABLE Categories (
    category_id INT PRIMARY KEY AUTO_INCREMENT,
    category_name VARCHAR(100) UNIQUE NOT NULL
);

-- 4. PRODUCTS TABLE
CREATE TABLE Products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    product_name VARCHAR(100) NOT NULL,
    category_id INT,
    supplier_id INT,
    price DECIMAL(10,2) NOT NULL,
    stock_quantity INT DEFAULT 0,
    FOREIGN KEY (category_id)
        REFERENCES Categories(category_id),
    FOREIGN KEY (supplier_id)
        REFERENCES Suppliers(supplier_id)
);

-- 5. ORDERS TABLE
CREATE TABLE Orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    order_date DATE NOT NULL,
    order_status VARCHAR(30),
    FOREIGN KEY (customer_id)
        REFERENCES Customers(customer_id)
);

-- 6. ORDER ITEMS TABLE
CREATE TABLE Order_Items (
    order_item_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    unit_price DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (order_id)
        REFERENCES Orders(order_id),
    FOREIGN KEY (product_id)
        REFERENCES Products(product_id)
);

-- 7. PAYMENTS TABLE
CREATE TABLE Payments (
    payment_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    payment_date DATE,
    amount DECIMAL(10,2) NOT NULL,
    payment_method VARCHAR(30),
    payment_status VARCHAR(30),
    FOREIGN KEY (order_id)
        REFERENCES Orders(order_id)
);

-- VERIFY ALL TABLES
SHOW TABLES;


-- STEP 3: LARGE DATA INSERTION
USE AdvancedDB;

-- 1. INSERT SUPPLIERS
INSERT INTO Suppliers (supplier_name, email, city)
SELECT
    CONCAT('Supplier_', n),
    CONCAT('supplier', n, '@example.com'),
    ELT((n % 5) + 1, 'Surat', 'Ahmedabad', 'Mumbai', 'Pune', 'Bangalore')
FROM (
    SELECT a.n + b.n * 10 + c.n * 100 + 1 AS n
    FROM
    (SELECT 0 n UNION ALL SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9) a
    CROSS JOIN
    (SELECT 0 n UNION ALL SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9) b
    CROSS JOIN
    (SELECT 0 n) c
) numbers;

-- 2. INSERT CUSTOMERS
INSERT INTO Customers (customer_name, email, phone, city)
SELECT
    CONCAT('Customer_', n),
    CONCAT('customer', n, '@example.com'),
    CONCAT('90000', LPAD(n, 5, '0')),
    ELT((n % 5) + 1, 'Surat', 'Ahmedabad', 'Mumbai', 'Pune', 'Bangalore')
FROM (
    SELECT a.n + b.n * 10 + c.n * 100 + 1 AS n
    FROM
    (SELECT 0 n UNION ALL SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9) a
    CROSS JOIN
    (SELECT 0 n UNION ALL SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9) b
    CROSS JOIN
    (SELECT 0 n UNION ALL SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9) c
) numbers;

-- 3. INSERT CATEGORIES
INSERT INTO Categories (category_name)
VALUES
('Electronics'), ('Clothing'), ('Books'), ('Furniture'),
('Sports'), ('Beauty'), ('Groceries'), ('Footwear'),
('Accessories'), ('Home Appliances'), ('Toys'), ('Stationery'),
('Kitchen'), ('Gaming'), ('Mobile Accessories'), ('Computers'),
('Watches'), ('Bags'), ('Fitness'), ('Lighting');

-- 4. INSERT PRODUCTS
INSERT INTO Products
(product_name, category_id, supplier_id, price, stock_quantity)
SELECT
    CONCAT('Product_', n),
    ((n - 1) % 20) + 1,
    ((n - 1) % 100) + 1,
    100 + (n % 5000),
    10 + (n % 500)
FROM (
    SELECT a.n + b.n * 10 + c.n * 100 + d.n * 1000 + 1 AS n
    FROM
    (SELECT 0 n UNION ALL SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9) a
    CROSS JOIN
    (SELECT 0 n UNION ALL SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9) b
    CROSS JOIN
    (SELECT 0 n UNION ALL SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9) c
    CROSS JOIN
    (SELECT 0 n UNION ALL SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9) d
) numbers;

-- 5. INSERT ORDERS
INSERT INTO Orders (customer_id, order_date, order_status)
SELECT
    ((n - 1) % 100) + 1,
    DATE_ADD('2025-01-01', INTERVAL (n % 365) DAY),
    ELT((n % 3) + 1, 'Completed', 'Pending', 'Cancelled')
FROM (
    SELECT a.n + b.n * 10 + c.n * 100 + d.n * 1000 + 1 AS n
    FROM
    (SELECT 0 n UNION ALL SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9) a
    CROSS JOIN
    (SELECT 0 n UNION ALL SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9) b
    CROSS JOIN
    (SELECT 0 n UNION ALL SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9) c
    CROSS JOIN
    (SELECT 0 n) d
) numbers;

-- 6. INSERT ORDER ITEMS
INSERT INTO Order_Items
(order_id, product_id, quantity, unit_price)
SELECT
    ((n - 1) % 10000) + 1,
    ((n - 1) % 1000) + 1,
    (n % 5) + 1,
    100 + (n % 5000)
FROM (
    SELECT a.n + b.n * 10 + c.n * 100 + d.n * 1000 + 1 AS n
    FROM
    (SELECT 0 n UNION ALL SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9) a
    CROSS JOIN
    (SELECT 0 n UNION ALL SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9) b
    CROSS JOIN
    (SELECT 0 n UNION ALL SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9) c
    CROSS JOIN
    (SELECT 0 n UNION ALL SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9) d
) numbers
WHERE n <= 20000;

-- 7. INSERT PAYMENTS
INSERT INTO Payments
(order_id, payment_date, amount, payment_method, payment_status)
SELECT
    n,
    DATE_ADD('2025-01-01', INTERVAL (n % 365) DAY),
    500 + (n % 10000),
    ELT((n % 3) + 1, 'UPI', 'Card', 'Net Banking'),
    ELT((n % 2) + 1, 'Paid', 'Pending')
FROM (
    SELECT a.n + b.n * 10 + c.n * 100 + d.n * 1000 + 1 AS n
    FROM
    (SELECT 0 n UNION ALL SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9) a
    CROSS JOIN
    (SELECT 0 n UNION ALL SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9) b
    CROSS JOIN
    (SELECT 0 n UNION ALL SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9) c
    CROSS JOIN
    (SELECT 0 n) d
) numbers;

-- 8. VERIFY RECORD COUNTS
SELECT 'Suppliers' AS Table_Name, COUNT(*) AS Total_Records FROM Suppliers
UNION ALL
SELECT 'Customers', COUNT(*) FROM Customers
UNION ALL
SELECT 'Categories', COUNT(*) FROM Categories
UNION ALL
SELECT 'Products', COUNT(*) FROM Products
UNION ALL
SELECT 'Orders', COUNT(*) FROM Orders
UNION ALL
SELECT 'Order_Items', COUNT(*) FROM Order_Items
UNION ALL
SELECT 'Payments', COUNT(*) FROM Payments;


USE AdvancedDB;

SELECT COUNT(*) AS Total_Orders FROM Orders;

SELECT COUNT(*) AS Total_Products FROM Products;

SELECT COUNT(*) AS Total_Order_Items FROM Order_Items;


INSERT INTO Order_Items
(order_id, product_id, quantity, unit_price)

SELECT
    o.order_id,
    p.product_id,
    2,
    p.price
FROM Orders o
CROSS JOIN Products p
LIMIT 10000;


SELECT COUNT(*) AS Total_Order_Items
FROM Order_Items;


-- STEP 4: COMPLEX SQL QUERIES

USE AdvancedDB;

-- QUERY 1: Display all customers
SELECT * FROM Customers;

-- QUERY 2: Display all products with category names
SELECT
    p.product_id,
    p.product_name,
    c.category_name,
    p.price
FROM Products p
INNER JOIN Categories c
ON p.category_id = c.category_id;

-- QUERY 3: Display customer orders
SELECT
    c.customer_name,
    o.order_id,
    o.order_date,
    o.order_status
FROM Customers c
INNER JOIN Orders o
ON c.customer_id = o.customer_id;

-- QUERY 4: Total orders by each customer
SELECT
    c.customer_id,
    c.customer_name,
    COUNT(o.order_id) AS Total_Orders
FROM Customers c
LEFT JOIN Orders o
ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.customer_name;

-- QUERY 5: Total revenue by product
SELECT
    p.product_name,
    SUM(oi.quantity * oi.unit_price) AS Total_Revenue
FROM Products p
INNER JOIN Order_Items oi
ON p.product_id = oi.product_id
GROUP BY p.product_id, p.product_name
ORDER BY Total_Revenue DESC;

-- QUERY 6: Total sales by category
SELECT
    c.category_name,
    SUM(oi.quantity * oi.unit_price) AS Category_Sales
FROM Categories c
INNER JOIN Products p
ON c.category_id = p.category_id
INNER JOIN Order_Items oi
ON p.product_id = oi.product_id
GROUP BY c.category_id, c.category_name;

-- QUERY 7: Customers with more than 5 orders
SELECT
    c.customer_name,
    COUNT(o.order_id) AS Total_Orders
FROM Customers c
INNER JOIN Orders o
ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.customer_name
HAVING COUNT(o.order_id) > 5;

-- QUERY 8: Products priced above average
SELECT
    product_name,
    price
FROM Products
WHERE price > (
    SELECT AVG(price)
    FROM Products
);

-- QUERY 9: Highest priced product
SELECT
    product_name,
    price
FROM Products
WHERE price = (
    SELECT MAX(price)
    FROM Products
);

-- QUERY 10: Payment details with customer information
SELECT
    c.customer_name,
    o.order_id,
    p.amount,
    p.payment_method,
    p.payment_status
FROM Customers c
INNER JOIN Orders o
ON c.customer_id = o.customer_id
INNER JOIN Payments p
ON o.order_id = p.order_id;

-- QUERY 11: Monthly order count
SELECT
    MONTH(order_date) AS Order_Month,
    COUNT(*) AS Total_Orders
FROM Orders
GROUP BY MONTH(order_date)
ORDER BY Order_Month;

-- QUERY 12: Top 10 customers by order count
SELECT
    c.customer_name,
    COUNT(o.order_id) AS Total_Orders
FROM Customers c
INNER JOIN Orders o
ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.customer_name
ORDER BY Total_Orders DESC
LIMIT 10;

-- QUERY 13: Products with low stock
SELECT
    product_name,
    stock_quantity
FROM Products
WHERE stock_quantity < 100;

-- QUERY 14: Completed orders
SELECT
    order_id,
    customer_id,
    order_date
FROM Orders
WHERE order_status = 'Completed';

-- QUERY 15: Total payment by method
SELECT
    payment_method,
    SUM(amount) AS Total_Payment
FROM Payments
WHERE payment_status = 'Paid'
GROUP BY payment_method;

-- QUERY 16: Supplier and product details
SELECT
    s.supplier_name,
    p.product_name,
    p.price
FROM Suppliers s
INNER JOIN Products p
ON s.supplier_id = p.supplier_id;

-- QUERY 17: Customers who have not placed orders
SELECT
    c.customer_id,
    c.customer_name
FROM Customers c
LEFT JOIN Orders o
ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;

-- QUERY 18: Total order value
SELECT
    o.order_id,
    SUM(oi.quantity * oi.unit_price) AS Order_Value
FROM Orders o
INNER JOIN Order_Items oi
ON o.order_id = oi.order_id
GROUP BY o.order_id
ORDER BY Order_Value DESC;

-- QUERY 19: Orders with payments
SELECT
    o.order_id,
    o.order_date,
    p.amount,
    p.payment_status
FROM Orders o
INNER JOIN Payments p
ON o.order_id = p.order_id;

-- QUERY 20: Overall database sales summary
SELECT
    COUNT(DISTINCT o.order_id) AS Total_Orders,
    COUNT(DISTINCT o.customer_id) AS Total_Customers,
    SUM(oi.quantity * oi.unit_price) AS Total_Revenue
FROM Orders o
INNER JOIN Order_Items oi
ON o.order_id = oi.order_id;



-- STEP 5: QUERY PERFORMANCE ANALYSIS

USE AdvancedDB;

-- Query 1: Customer Search
EXPLAIN ANALYZE
SELECT *
FROM Customers
WHERE city = 'Surat';

-- Query 2: Order Search
EXPLAIN ANALYZE
SELECT *
FROM Orders
WHERE order_date BETWEEN '2025-01-01' AND '2025-06-30';

-- Query 3: Product Search
EXPLAIN ANALYZE
SELECT *
FROM Products
WHERE price > 2000;

-- Query 4: Customer Order JOIN
EXPLAIN ANALYZE
SELECT
    c.customer_name,
    o.order_id,
    o.order_date
FROM Customers c
JOIN Orders o
ON c.customer_id = o.customer_id;

-- Query 5: Product Revenue
EXPLAIN ANALYZE
SELECT
    p.product_name,
    SUM(oi.quantity * oi.unit_price) AS Total_Revenue
FROM Products p
JOIN Order_Items oi
ON p.product_id = oi.product_id
GROUP BY p.product_id, p.product_name;



-- ==========================================
-- STEP 6: DATABASE INDEXING
-- ==========================================

USE AdvancedDB;

-- 1. Customer City Index
CREATE INDEX idx_customer_city
ON Customers(city);

-- 2. Customer Email Index
CREATE INDEX idx_customer_email
ON Customers(email);

-- 3. Order Date Index
CREATE INDEX idx_order_date
ON Orders(order_date);

-- 4. Product Price Index
CREATE INDEX idx_product_price
ON Products(price);

-- 5. Product Category Index
CREATE INDEX idx_product_category
ON Products(category_id);

-- 6. Order Customer Index
CREATE INDEX idx_order_customer
ON Orders(customer_id);

-- 7. Order Items Product Index
CREATE INDEX idx_orderitem_product
ON Order_Items(product_id);

-- 8. Order Items Order Index
CREATE INDEX idx_orderitem_order
ON Order_Items(order_id);

-- 9. Payment Status Index
CREATE INDEX idx_payment_status
ON Payments(payment_status);

-- 10. Verify Created Indexes
SHOW INDEX FROM Customers;
SHOW INDEX FROM Orders;
SHOW INDEX FROM Products;
SHOW INDEX FROM Order_Items;
SHOW INDEX FROM Payments;


-- ==========================================
-- STEP 7: PERFORMANCE COMPARISON
-- ==========================================

USE AdvancedDB;

-- QUERY 1: Customer Search
EXPLAIN ANALYZE
SELECT *
FROM Customers
WHERE city = 'Surat';

-- QUERY 2: Order Date Search
EXPLAIN ANALYZE
SELECT *
FROM Orders
WHERE order_date BETWEEN '2025-01-01' AND '2025-06-30';

-- QUERY 3: Product Price Search
EXPLAIN ANALYZE
SELECT *
FROM Products
WHERE price > 2000;

-- QUERY 4: Customer Order JOIN
EXPLAIN ANALYZE
SELECT
    c.customer_name,
    o.order_id,
    o.order_date
FROM Customers c
JOIN Orders o
ON c.customer_id = o.customer_id;

-- QUERY 5: Product Revenue
EXPLAIN ANALYZE
SELECT
    p.product_name,
    SUM(oi.quantity * oi.unit_price) AS Total_Revenue
FROM Products p
JOIN Order_Items oi
ON p.product_id = oi.product_id
GROUP BY p.product_id, p.product_name;


USE AdvancedDB;

SELECT 'Suppliers' AS Table_Name, COUNT(*) AS Total FROM Suppliers
UNION ALL
SELECT 'Customers', COUNT(*) FROM Customers
UNION ALL
SELECT 'Categories', COUNT(*) FROM Categories
UNION ALL
SELECT 'Products', COUNT(*) FROM Products
UNION ALL
SELECT 'Orders', COUNT(*) FROM Orders
UNION ALL
SELECT 'Order_Items', COUNT(*) FROM Order_Items
UNION ALL
SELECT 'Payments', COUNT(*) FROM Payments;


SHOW INDEX FROM Customers;
SHOW INDEX FROM Orders;
SHOW INDEX FROM Products;
SHOW INDEX FROM Order_Items;
SHOW INDEX FROM Payments;

EXPLAIN ANALYZE
SELECT *
FROM Customers
WHERE city = 'Surat';
