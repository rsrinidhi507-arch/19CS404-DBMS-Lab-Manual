# Experiment 3: DML Commands

## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.
These are three type of INSERT INTO queries which are as
A)Inserting a single record
**Syntax (Single Row):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES (value_1, value_2, ...);
```
**Syntax (Multiple Rows):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES
(value_1, value_2, ...),
(value_3, value_4, ...);
```
**Syntax (Insert from another table):**
```sql
INSERT INTO table_name SELECT * FROM other_table WHERE condition;
```
### 2. UPDATE
Used to modify records in a relation.
Syntax:
```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```
### 3. DELETE
Used to delete records from a relation.
**Syntax (All rows):**
```sql
DELETE FROM table_name;
```
**Syntax (Specific condition):**
```sql
DELETE FROM table_name WHERE condition;
```
### 4. SELECT
Used to retrieve records from a table.
**Syntax:**
```sql
SELECT column1, column2 FROM table_name WHERE condition;
```
**Question 1**
--
Write a SQL statement to increase the salary of employees under the department 40, 90 and 110 according to the company rules.

Salary will be increased by 25% for the department 40, 15% for department 90 and 10% for the department 110 and the rest of the departments will remain same.

**Employees table:**

<pre>
employee_id
first_name
last_name
email
phone_number
hire_date
job_id
salary
commission_pct
manager_id
department_id
</pre>

**For example:**

<table>
<tr><th>Test</th><th>Result</th></tr>
<tr>
<td><pre>SELECT EMPLOYEE_ID, FIRST_NAME, SALARY, PHONE_NUMBER, EMAIL, JOB_ID FROM EMPLOYEES LIMIT 10;</pre></td>
<td><pre>EMPLOYEE_ID  FIRST_NAME  SALARY      PHONE_NUMBER  EMAIL       JOB_ID
-----------  ----------  ----------  ------------  ----------  ----------
100          Steven      27600       515.123.4567  SKING       AD_PRES
101          Neena       19550       515.123.4568  NKOCHHAR    AD_VP
102          Lex         19550       515.123.4569  LDEHAAN     AD_VP
103          Alexander   9000        590.423.4567  AHUNOLD     IT_PROG
104          Bruce       6000        590.423.4568  BERNST      IT_PROG
105          David       4800        590.423.4569  DAUSTIN     IT_PROG
106          Valli       4800        590.423.4560  VPATABAL    IT_PROG
107          Diana       4200        590.423.5567  DLORENTZ    IT_PROG
108          Nancy       12000       515.124.4569  NGREENBE    FI_MGR
109          Daniel      9000        515.124.4169  DFAVIET     FI_ACCOUNT</pre></td>
</tr>
</table>

SQL Code
```
UPDATE employees
SET salary = CASE department_id 
    WHEN 40 THEN ROUND(salary * 1.25)
    WHEN 90 THEN ROUND(salary * 1.15)
    WHEN 110 THEN ROUND(salary * 1.10)
    ELSE salary

END
WHERE department_id IN (40,90,110); 

```

**Output:**

<img width="1181" height="222" alt="image" src="https://github.com/user-attachments/assets/0fd08b2d-e744-471f-908b-fa873d3588c2" />


**Question 2**
---
Write a SQL statement to Increase the selling price per unit by 5% for product ID 15 whose sale is on '2023-01-31'.

**Table:**

`sales(sale_id, sale_date, product_id, quantity, sell_price, total_sell_price)`

**For example:**

<table>
<tr><th>Test</th><th>Result</th></tr>
<tr>
<td><pre>select changes();</pre></td>
<td><pre>changes()
----------
3</pre></td>
</tr>
</table>

SQL Code
```
UPDATE sales SET sell_price = sell_price * 1.05 WHERE product_id = 15 AND sale_date = '2023-01-31';
```

**Output:**

<img width="1275" height="282" alt="image" src="https://github.com/user-attachments/assets/07be4dfd-1cd2-4a60-af3b-a3a333e5cb55" />


**Question 3**
---
Write a SQL statement to Update the grade of all customers in Chennai city as 5.

**Customer table:**

`Customer (customer_id, cust_name, city, grade, salesman_id)`

SQL Code
```
UPDATE Customer SET grade= 5 WHERE city = 'Chennai';
```

**Output:**

<img width="1137" height="307" alt="image" src="https://github.com/user-attachments/assets/6f37107c-a1a3-433c-bd4d-9a01975d33d5" />


**Question 4**
---
Write a SQL statement to Increase the selling price by 15% in the products table where quantity in stock is less than 50 and supplier ID is 10.

**Products Table:**

| name | type |
|---|---|
| product_id | INT PRIMARY KEY |
| product_name | VARCHAR(10) |
| category | VARCHAR(50) |
| cost_price | DECIMAL(10) |
| sell_price | DECIMAL(10) |
| reorder_lv | INT |
| quantity | INT |
| supplier_id | INT |

**For example:**

| Test | Result |
|---|---|
| `select changes();` | `changes()`<br>`----------`<br>`4` |

SQL Code
```
UPDATE products SET sell_price = sell_price * 1.15 WHERE quantity < 50 AND supplier_id = 10; 
```

**Output:**

<img width="1241" height="252" alt="image" src="https://github.com/user-attachments/assets/f2938790-3336-4d58-a558-0c2d05274ee6" />


**Question 5**
---
Write a SQL statement to update the **product_name** as 'Grapefruit' whose product_id is 4 in the **products** table.

**Products table:**

| Column |
|---|
| product_id |
| product_name |
| category_id |
| availability |

SQL Code
```
UPDATE products SET product_name = 'Grapefruit' WHERE product_id=4; 
```

**Output:**

<img width="1000" height="167" alt="image" src="https://github.com/user-attachments/assets/1649c150-10f7-47c8-9808-9a26588a5db9" />


**Question 6**
---
**Write a SQL query to Delete a Specific Surgery whose ID is 3 or surgeon ID is 4.**

*Sample table*: Surgeries

<img width="665" height="148" alt="image" src="https://github.com/user-attachments/assets/9c3475c9-175b-452f-809f-7c986c3c7d65" />

**For example:**

<table>
<tr><th>Test</th><th>Result</th></tr>
<tr>
<td><pre>--After Deletion
SELECT * FROM surgeries;</pre></td>
<td><pre>surgery_id  patient_id  surgeon_id  surgery_date
----------  ----------  ----------  ------------
1           1           1           2024-01-15
2           2           2           2024-02-28
3           3           3           2024-03-25

surgery_id  patient_id  surgeon_id  surgery_date
----------  ----------  ----------  ------------
1           1           1           2024-01-15
2           2           2           2024-02-28</pre></td>
</tr>
</table>

SQL Code
```
DELETE FROM Surgeries WHERE surgery_id = 3 OR surgeon_id = 4;
```

**Output:**

<img width="985" height="715" alt="image" src="https://github.com/user-attachments/assets/844760f1-6587-49e3-a991-b7e73317fe45" />


**Question 7**
---
**Write a SQL query to Delete All Doctors with a NULL Last Name.**

*Sample table*: Doctors

**Attributes:** `doctor_id, first_name, last_name, specialization`

**For example:**

<table>
<tr><th>Test</th><th>Result</th></tr>
<tr>
<td><pre>SELECT * FROM doctors;</pre></td>
<td><pre>doctor_id   first_name  last_name   specialization
----------  ----------  ----------  --------------
1           John        Smith       Cardiology
2           Emily       Johnson     Orthopedics
3           Michael    Brown       Pediatrics
4           Febin                   Cardiology

doctor_id   first_name  last_name   specialization
----------  ----------  ----------  --------------
1           John        Smith       Cardiology
2           Emily       Johnson     Orthopedics
3           Michael    Brown       Pediatrics</pre></td>
</tr>
</table>

SQL Code
```
DELETE FROM Doctors WHERE last_name IS NULL;
```

**Output:**

<img width="1010" height="545" alt="image" src="https://github.com/user-attachments/assets/40e7b86a-368a-4570-b3f3-c55ca2e9ebaf" />


**Question 8**
---
**Write a SQL query to Delete customers from 'customer' table where 'CUST_CITY' is not 'New York' and 'OUTSTANDING_AMT' is greater than 5000.**

*Sample table*: Customer

<pre>
+-----------+-------------+-------------+--------------+--------------+-------+-------------+-------------+-------------+---------------+--------------+------------+
| CUST_CODE | CUST_NAME   | CUST_CITY   | WORKING_AREA | CUST_COUNTRY | GRADE | OPENING_AMT | RECEIVE_AMT | PAYMENT_AMT | OUTSTANDING_AMT| PHONE_NO     | AGENT_CODE |
+-----------+-------------+-------------+--------------+--------------+-------+-------------+-------------+-------------+---------------+--------------+------------+
| C00013    | Holmes      | London      | London       | UK           | 2     | 6000.00     | 5000.00     | 7000.00     | 4000.00        | BBBBBBB      | A003       |
| C00001    | Micheal     | New York    | New York     | USA          | 2     | 3000.00     | 5000.00     | 2000.00     | 6000.00        | CCCCCCC      | A008       |
| C00020    | Albert      | New York    | New York     | USA          | 3     | 5000.00     | 7000.00     | 6000.00     | 6000.00        | BBBBSBB      | A008       |
</pre>

**For example:**

<table>
<tr><th>Test</th><th>Result</th></tr>
<tr>
<td><pre>select changes();</pre></td>
<td><pre>changes()
----------
16</pre></td>
</tr>
</table>

SQL Code
```
DELETE FROM Customer WHERE CUST_CITY <> 'New York' AND OUTSTANDING_AMT >5000;
```

**Output:**

<img width="1825" height="347" alt="image" src="https://github.com/user-attachments/assets/dd1a75ea-2dfa-46f5-a8e1-c144cece16a4" />


**Question 9**
---
Write a SQL query to delete a doctor from Doctors table whose specialization is 'Cardiology'.

**Sample table:** Doctors

**Attributes:** `doctor_id, first_name, last_name, specialization`

SQL Code
```
DELETE FROM Doctors WHERE specialization = 'Cardiology';
```

**Output:**

<img width="1577" height="425" alt="image" src="https://github.com/user-attachments/assets/cc60eb00-e332-4048-8cfb-eca706d60867" />


**Question 10**
---
**Write a SQL query to Delete All Doctors whose ID ranges from 2 to 4.**

*Sample table*: Doctors

**Attributes:** `doctor_id, first_name, last_name, specialization`

**For example:**

<table>
<tr><th>Test</th><th>Result</th></tr>
<tr>
<td><pre>SELECT * FROM doctors;</pre></td>
<td><pre>doctor_id   first_name  last_name   specialization
----------  ----------  ----------  --------------
1           John        Smith       Cardiology
2           Emily       Johnson     Orthopedics
3           Michael     Brown       Pediatrics

doctor_id   first_name  last_name   specialization
----------  ----------  ----------  --------------
1           John        Smith       Cardiology</pre></td>
</tr>
</table>

SQL Code
```
DELETE FROM Doctors WHERE doctor_id IN (2,3,4);
```

**Output:**

<img width="941" height="601" alt="image" src="https://github.com/user-attachments/assets/bedba310-ba04-4dc1-950a-e6f70209f4fc" />


## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
