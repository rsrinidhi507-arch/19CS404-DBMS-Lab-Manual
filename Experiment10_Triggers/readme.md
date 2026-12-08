# Experiment 10: PL/SQL – Triggers

## AIM
To write and execute PL/SQL trigger programs for automating actions in response to specific table events like INSERT, UPDATE, or DELETE.

---

## THEORY

A **trigger** is a stored PL/SQL block that is automatically executed or fired when a specified event occurs on a table or view. Triggers can be used for enforcing business rules, auditing changes, or automatic updates.

### Types of Triggers:
- **Before Trigger**: Executes before the operation (INSERT, UPDATE, DELETE).
- **After Trigger**: Executes after the operation.
- **Row-level Trigger**: Executes for each affected row.
- **Statement-level Trigger**: Executes once for the triggering statement.

**Basic Syntax:**
```sql
CREATE OR REPLACE TRIGGER trigger_name
BEFORE|AFTER INSERT|UPDATE|DELETE ON table_name
[FOR EACH ROW]
BEGIN
   -- trigger logic
END;
```

## 1. Write a trigger to log every insertion into a table.
### Steps:
- Create two tables: `employees` (for storing data) and `employee_log` (for logging the inserts).
- Write an **AFTER INSERT** trigger on the `employees` table to log the new data into the `employee_log` table.

### Expected Output:
- A new entry is added to the `employee_log` table each time a new record is inserted into the `employees` table.

### PL/SQL Code:
```
SET SERVEROUTPUT ON;

CREATE TABLE employees (
    emp_id NUMBER,
    emp_name VARCHAR2(30),
    salary NUMBER
);

CREATE TABLE employee_log (
    emp_id NUMBER,
    emp_name VARCHAR2(30),
    action VARCHAR2(20)
);

CREATE OR REPLACE TRIGGER log_employee
AFTER INSERT ON employees
FOR EACH ROW
BEGIN
    INSERT INTO employee_log
    VALUES (:NEW.emp_id, :NEW.emp_name, 'INSERTED');
END;
/

INSERT INTO employees VALUES (1, 'Ravi', 5000);

BEGIN
    FOR r IN (SELECT * FROM employee_log) LOOP
        DBMS_OUTPUT.PUT_LINE( 'Employee ID: ' || r.emp_id ||', Name: ' || r.emp_name ||', Action: ' || r.action );
    END LOOP;
END;
/
```
### Output:

<img width="577" height="112" alt="image" src="https://github.com/user-attachments/assets/90a3d80b-e76e-4848-b7f2-ae4f8b3dd395" />

---

## 2. Write a trigger to prevent deletion of records from a sensitive table.
### Steps:
- Write a **BEFORE DELETE** trigger on the `sensitive_data` table.
- Use `RAISE_APPLICATION_ERROR` to prevent deletion and issue a custom error message.

### Expected Output:
- If an attempt is made to delete a record from `sensitive_data`, an error message is raised, e.g., `ERROR: Deletion not allowed on this table.`

### PL/SQL Code:
```
SET SERVEROUTPUT ON;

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

BEGIN
    DELETE FROM sensitive_data WHERE id = 1;
EXCEPTION
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('ERROR: ' || SQLERRM);
END;
/
```
### Output:

<img width="810" height="135" alt="image" src="https://github.com/user-attachments/assets/4a550c05-b8ea-43e8-98a9-2909404f789b" />

---

## 3. Write a trigger to automatically update a `last_modified` timestamp.
### Steps:
- Add a `last_modified` column to the `products` table.
- Write a **BEFORE UPDATE** trigger on the `products` table to set the `last_modified` column to the current timestamp whenever an update occurs.

### Expected Output:
- The `last_modified` column in the `products` table is updated automatically to the current date and time when any record is updated.

### PL/SQL Code:
```
SET SERVEROUTPUT ON;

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

UPDATE products
SET price = 55000
WHERE product_id = 1;

BEGIN
    FOR r IN (SELECT * FROM products) LOOP
        DBMS_OUTPUT.PUT_LINE(
            'Product: ' || r.product_name ||
            ', Price: ' || r.price ||
            ', Last Modified: ' || r.last_modified
        );
    END LOOP;
END;
/
```
### Output:

<img width="822" height="102" alt="image" src="https://github.com/user-attachments/assets/2e9a7079-5b7b-4f90-97cf-f54b8dfc2540" />

---

## 4. Write a trigger to keep track of the number of updates made to a table.
### Steps:
- Create an `audit_log` table with a counter column.
- Write an **AFTER UPDATE** trigger on the `customer_orders` table to increment the counter in the `audit_log` table every time a record is updated.

### Expected Output:
- The `audit_log` table will maintain a count of how many updates have been made to the `customer_orders` table.

### PL/SQL Code:
```
SET SERVEROUTPUT ON;

CREATE TABLE customer_orders (
    order_id NUMBER,
    amount NUMBER
);

CREATE TABLE audit_log (
    update_count NUMBER
);

INSERT INTO customer_orders VALUES (101, 2000);
INSERT INTO audit_log VALUES (0);

CREATE OR REPLACE TRIGGER count_updates
AFTER UPDATE ON customer_orders
FOR EACH ROW
BEGIN
    UPDATE audit_log
    SET update_count = update_count + 1;
END;
/

UPDATE customer_orders
SET amount = 2500
WHERE order_id = 101;

BEGIN
    FOR r IN (SELECT update_count FROM audit_log) LOOP
        DBMS_OUTPUT.PUT_LINE(
            'Total number of updates: ' || r.update_count
        );
    END LOOP;
END;
/
```
### Output:

<img width="462" height="102" alt="image" src="https://github.com/user-attachments/assets/77b944f5-70e9-4497-83b0-c3450594a17e" />

---

## 5. Write a trigger that checks a condition before allowing insertion into a table.
### Steps:
- Write a **BEFORE INSERT** trigger on the `employees` table to check if the inserted salary meets a specific condition (e.g., salary must be greater than 3000).
- If the condition is not met, raise an error to prevent the insert.

### Expected Output:
- If the inserted salary in the `employees` table is below the condition (e.g., salary < 3000), the insert operation is blocked, and an error message is raised, such as: `ERROR: Salary below minimum threshold.`

### PL/SQL Code:
```
SET SERVEROUTPUT ON;

CREATE TABLE employees (
    emp_id NUMBER,
    emp_name VARCHAR2(30),
    salary NUMBER
);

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

BEGIN
    INSERT INTO employees
    VALUES (1, 'Arun', 2500);

    DBMS_OUTPUT.PUT_LINE('Employee inserted successfully.');

EXCEPTION
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('ERROR: ' || SQLERRM);
END;
/
```
### Output:

<img width="762" height="140" alt="image" src="https://github.com/user-attachments/assets/eddbe0c3-f201-47f7-97cf-bc78dbd30b4d" />

## RESULT
Thus, the PL/SQL trigger programs were written and executed successfully.
