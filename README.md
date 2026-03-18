# ZSC09: 19 March 2026 

### Create Tables

```
CREATE TABLE ABC_Coffee_DB.BRANCH
(
  branch_id INT64 NOT NULL,
  branch_name STRING NOT NULL,
  location STRING NOT NULL,
  PRIMARY KEY (branch_id) NOT ENFORCED
);

CREATE TABLE ABC_Coffee_DB.EMPLOYEE
(
  emp_id INT64 NOT NULL,
  emp_name STRING NOT NULL,
  position STRING NOT NULL,
  salary FLOAT64 NOT NULL,
  branch_id INT64 NOT NULL,
  PRIMARY KEY (emp_id) NOT ENFORCED,
  FOREIGN KEY (branch_id) REFERENCES ABC_Coffee_DB.BRANCH(branch_id) NOT ENFORCED
);

CREATE TABLE ABC_Coffee_DB.PRODUCT
(
  product_id INT64 NOT NULL,
  product_name STRING NOT NULL,
  price FLOAT64 NOT NULL,
  PRIMARY KEY (product_id) NOT ENFORCED
);

CREATE TABLE ABC_Coffee_DB.ORDERS
(
  order_id INT64 NOT NULL,
  order_date DATE NOT NULL,
  emp_id INT64 NOT NULL,
  branch_id INT64 NOT NULL,
  PRIMARY KEY (order_id) NOT ENFORCED,
  FOREIGN KEY (emp_id) REFERENCES ABC_Coffee_DB.EMPLOYEE(emp_id) NOT ENFORCED,
  FOREIGN KEY (branch_id) REFERENCES ABC_Coffee_DB.BRANCH(branch_id) NOT ENFORCED
);

CREATE TABLE ABC_Coffee_DB.ORDER_DETAILS
(
  quantity INT64 NOT NULL,
  order_id INT64 NOT NULL,
  product_id INT64 NOT NULL,
  FOREIGN KEY (order_id) REFERENCES ABC_Coffee_DB.ORDERS(order_id) NOT ENFORCED,
  FOREIGN KEY (product_id) REFERENCES ABC_Coffee_DB.PRODUCT(product_id) NOT ENFORCED
);
```

### Query Example 
```
SELECT * 
FROM `ABC_Coffee_DB.EMPLOYEE`
ORDER BY salary DESC
LIMIT 3
```
### Create View 1

```
CREATE OR REPLACE VIEW ABC_Coffee_DB.Order_Sales AS
SELECT 
    ORDERS.order_id,
    ORDERS.order_date,
    PRODUCT.product_name,
    ORDER_DETAILS.quantity,
    PRODUCT.price,
    (ORDER_DETAILS.quantity * PRODUCT.price) AS total_price
FROM ABC_Coffee_DB.ORDERS AS ORDERS
JOIN ABC_Coffee_DB.ORDER_DETAILS AS ORDER_DETAILS 
  ON ORDERS.order_id = ORDER_DETAILS.order_id
JOIN ABC_Coffee_DB.PRODUCT AS PRODUCT 
  ON ORDER_DETAILS.product_id = PRODUCT.product_id;
  
```

### Create View 2

```
CREATE OR REPLACE VIEW ABC_Coffee_DB.Order_Sales_Emp AS
SELECT 
    -- ORDERS.order_id,
    ORDERS.order_date,
    PRODUCT.product_name,
    ORDER_DETAILS.quantity,
    PRODUCT.price,
    (ORDER_DETAILS.quantity * PRODUCT.price) AS total_price,
    -- ORDERS.emp_id,
    EMPLOYEE.emp_name
FROM ABC_Coffee_DB.ORDERS AS ORDERS
JOIN ABC_Coffee_DB.ORDER_DETAILS AS ORDER_DETAILS 
  ON ORDERS.order_id = ORDER_DETAILS.order_id
JOIN ABC_Coffee_DB.PRODUCT AS PRODUCT 
  ON ORDER_DETAILS.product_id = PRODUCT.product_id
JOIN ABC_Coffee_DB.EMPLOYEE AS EMPLOYEE
  ON ORDERS.emp_id = EMPLOYEE.emp_id;
```
