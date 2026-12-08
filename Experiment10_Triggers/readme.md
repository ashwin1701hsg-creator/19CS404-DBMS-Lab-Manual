# **EXPERIMENT 10: PL/SQL – TRIGGERS**

## **AIM**

To write and execute PL/SQL trigger programs for automating actions in response to specific table events like INSERT, UPDATE, or DELETE.

## **THEORY**

A **trigger** is a stored PL/SQL block that is automatically executed or fired when a specified event occurs on a table or view.

Triggers are used for enforcing business rules, auditing changes, and automatic updates.

### **Types of Triggers**

1. **BEFORE Trigger:** Executes before INSERT, UPDATE, or DELETE operations.
2. **AFTER Trigger:** Executes after INSERT, UPDATE, or DELETE operations.
3. **Row-level Trigger:** Executes for each affected row.
4. **Statement-level Trigger:** Executes once for the entire SQL statement.

### **Basic Syntax**

```
CREATE OR REPLACE TRIGGER trigger_name
BEFORE OR AFTER INSERT OR UPDATE OR DELETE
ON table_name
FOR EACH ROW
BEGIN
    -- Trigger statements
END;
/
```

## **QUESTION 1: WRITE A TRIGGER TO LOG EVERY INSERTION INTO A TABLE**

**Program:**

```
CREATE TABLE employees (
    emp_id NUMBER,
    emp_name VARCHAR2(30),
    salary NUMBER
);

CREATE TABLE employee_log (
    emp_id NUMBER,
    emp_name VARCHAR2(30),
    salary NUMBER,
    log_date DATE
);

CREATE OR REPLACE TRIGGER emp_insert_log
AFTER INSERT ON employees
FOR EACH ROW
BEGIN
    INSERT INTO employee_log
    VALUES (
        :NEW.emp_id,
        :NEW.emp_name,
        :NEW.salary,
        SYSDATE
    );
END;
/
```

**Execution:**

```
INSERT INTO employees VALUES (101, 'Ashwin', 5000);

SELECT * FROM employee_log;
```

**Output:**

```
EMP_ID  EMP_NAME  SALARY
------  --------  ------
101     Ashwin    5000

LOG_DATE
--------
Current date and time
```

## **QUESTION 2: WRITE A TRIGGER TO PREVENT DELETION OF RECORDS FROM A SENSITIVE TABLE**

**Program:**

```
CREATE TABLE sensitive_data (
    id NUMBER,
    data VARCHAR2(50)
);

INSERT INTO sensitive_data VALUES (1, 'Confidential Data');

CREATE OR REPLACE TRIGGER prevent_delete
BEFORE DELETE ON sensitive_data
FOR EACH ROW
BEGIN
    RAISE_APPLICATION_ERROR(
        -20001,
        'Deletion not allowed on this table.'
    );
END;
/
```

**Execution:**

```
DELETE FROM sensitive_data WHERE id = 1;
```

**Output:**

```
ERROR:
ORA-20001: Deletion not allowed on this table.
```

## **QUESTION 3: WRITE A TRIGGER TO AUTOMATICALLY UPDATE A LAST_MODIFIED TIMESTAMP**

**Program:**

```
CREATE TABLE products (
    product_id NUMBER,
    product_name VARCHAR2(30),
    price NUMBER,
    last_modified TIMESTAMP
);

INSERT INTO products
VALUES (1, 'Laptop', 50000, SYSTIMESTAMP);

CREATE OR REPLACE TRIGGER update_timestamp
BEFORE UPDATE ON products
FOR EACH ROW
BEGIN
    :NEW.last_modified := SYSTIMESTAMP;
END;
/
```

**Execution:**

```
UPDATE products
SET price = 55000
WHERE product_id = 1;

SELECT * FROM products;
```

**Output:**

```
PRODUCT_ID  PRODUCT_NAME  PRICE
----------  ------------  -----
1           Laptop        55000

LAST_MODIFIED
-------------------------
Current date and time
```

## **QUESTION 4: WRITE A TRIGGER TO KEEP TRACK OF THE NUMBER OF UPDATES MADE TO A TABLE**

**Program:**

```
CREATE TABLE customer_orders (
    order_id NUMBER,
    customer_name VARCHAR2(30),
    amount NUMBER
);

CREATE TABLE audit_log (
    update_count NUMBER
);

INSERT INTO audit_log VALUES (0);

INSERT INTO customer_orders
VALUES (1, 'Ashwin', 5000);

CREATE OR REPLACE TRIGGER count_updates
AFTER UPDATE ON customer_orders
BEGIN
    UPDATE audit_log
    SET update_count = update_count + 1;
END;
/
```

**Execution:**

```
UPDATE customer_orders
SET amount = 6000
WHERE order_id = 1;

SELECT * FROM audit_log;
```

**Output:**

```
UPDATE_COUNT
------------
1
```

## **QUESTION 5: WRITE A TRIGGER THAT CHECKS A CONDITION BEFORE ALLOWING INSERTION INTO A TABLE**

**Program:**

```
CREATE OR REPLACE TRIGGER check_salary
BEFORE INSERT ON employees
FOR EACH ROW
BEGIN
    IF :NEW.salary < 3000 THEN
        RAISE_APPLICATION_ERROR(
            -20002,
            'Salary below minimum threshold.'
        );
    END IF;
END;
/
```

**Execution 1: Valid Salary**

```
INSERT INTO employees
VALUES (102, 'Arun', 5000);
```

**Output:**

```
1 row created.
```

**Execution 2: Invalid Salary**

```
INSERT INTO employees
VALUES (103, 'Kumar', 2000);
```

**Output:**

```
ERROR:
ORA-20002: Salary below minimum threshold.
```

## **RESULT**

Thus, the PL/SQL trigger programs were successfully written, compiled, and executed to automate INSERT, UPDATE, and DELETE operations. Triggers were used for logging insertions, preventing deletions, updating timestamps, counting updates, and validating salary conditions.
