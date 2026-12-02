# Experiment 6: Joins

## AIM
To study and implement different types of joins.

## THEORY

SQL Joins are used to combine records from two or more tables based on a related column.

### 1. INNER JOIN
Returns records with matching values in both tables.

**Syntax:**
```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

### 2. LEFT JOIN
Returns all records from the left table, and matched records from the right.

**Syntax:**

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```
### 3. RIGHT JOIN
Returns all records from the right table, and matched records from the left.

**Syntax:**

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```
### 4. FULL OUTER JOIN
Returns all records when there is a match in either left or right table.

**Syntax:**

```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.column = table2.column;
```

**Question 1**
--
From the following tables write a SQL query to display the customer name, customer city, grade, salesman, salesman city. The results should be sorted by ascending customer_id.

**Sample table: customer**

<pre>
customer_id | cust_name       | city       | grade | salesman_id
------------+-----------------+------------+-------+------------
3002        | Nick Rimando    | New York   | 100   | 5001
3007        | Brad Davis      | New York   | 200   | 5001
3005        | Graham Zusi     | California | 200   | 5002
3008        | Julian Green    | London     | 300   | 5002
3004        | Fabian Johnson  | Paris      | 300   | 5006
3009        | Geoff Cameron   | Berlin     | 100   | 5003
3003        | Jozy Altidor    | Moscow     | 200   | 5007
3001        | Brad Guzan      | London     |       | 5005
</pre>

**Sample table: salesman**

<pre>
salesman_id | name        | city     | commission
------------+-------------+----------+------------
5001        | James Hoog  | New York | 0.15
5002        | Nail Knite  | Paris    | 0.13
5005        | Pit Alex    | London   | 0.11
5006        | Mc Lyon     | Paris    | 0.14
5007        | Paul Adam   | Rome     | 0.13
5003        | Lauson Hen  | San Jose | 0.12
</pre>

**For example:**

<table>
<tr><th>Result</th></tr>
<tr>
<td><pre>cust_name        city             grade            Salesman         city
---------------  ---------------  ---------------  ---------------  ----------
Brad Guzan       London           100              Pit Alex         London
Nick Rimando     Chennai          100              Bob Emily        New York
Jozy Altidore    Moscow           200              Paul Adam        Rome
Fabian Johns     Paris            300              Mc Lyon          Paris
Graham Zusi      California       200              Nail Knite       Paris
Brad Davis       New York         200              Bob Emily        New York
Julian Green     London           300              Nail Knite       Paris
Geoff Cameron    Berlin           100              Lauson Hen       San Jose</pre></td>
</tr>
</table>

SQL Code
```
SELECT cust_name, customer.city, grade, name AS Salesman, salesman.city
FROM customer JOIN salesman ON customer.salesman_id = salesman.salesman_id ORDER BY customer_id;
```

**Output:**

<img width="1187" height="691" alt="image" src="https://github.com/user-attachments/assets/c660bcfa-35ef-4952-9681-c18b7ec6b5ea" />


**Question 2**
---
**Write the SQL query that achieves the selection of all columns from the "patients" table (aliased as "p"), with an inner join on the "patient_id" column and a condition filtering for test results with a test date between '2024-03-01' and '2024-03-31'.**

**PATIENTS TABLE:**

**ATTRIBUTES:** patient_id, first_name, last_name, date_of_birth, admission_date, discharge_date, doctor_id

<img width="1052" height="172" alt="image" src="https://github.com/user-attachments/assets/ba132583-d64a-46c8-acc7-ebc84eecaa5e" />


**TEST_RESULT TABLE:**

**ATTRIBUTES:** result_id, patient_id, test_name, result, test_date

<img width="1060" height="171" alt="image" src="https://github.com/user-attachments/assets/6d7ee369-d72d-4e7d-911a-8d772965e0e5" />


**For example:**

<table>
<tr><th>Result</th></tr>
<tr>
<td><pre>patient_id       first_name       last_name        date_of_birth    admission_date  discharge_date  doctor_id
---------------  ---------------  ---------------  ---------------  --------------  --------------  ----------
2                Bob              Miller           1995-08-23       2024-02-15      2024-03-01      2</pre></td>
</tr>
</table>

SQL Code
```
SELECT p.* FROM patients p
JOIN test_results t ON p.patient_id = t.patient_id
WHERE test_date BETWEEN '2024-03-01' AND '2024-03-31';
```

**Output:**

<img width="1077" height="197" alt="image" src="https://github.com/user-attachments/assets/5649e5cb-1654-4946-a837-8c9b289d0d7a" />


**Question 3**
---
**Write the SQL query that achieves the selection of all columns from the "nurses" table (aliased as "n"), with an inner join on the "department_id" column and a condition filtering for nurses in the 'Pediatrics' department.**

**NURSES TABLE:**

**ATTRIBUTES:** nurse_id, first_name, last_name, department_id

<img width="1002" height="166" alt="image" src="https://github.com/user-attachments/assets/0c63be41-eac6-4d9b-bad0-cbd48cf6eb0d" />

**DEPARTMENTS TABLE:**

**ATTRIBUTES:** department_id, department_name

<img width="1017" height="173" alt="image" src="https://github.com/user-attachments/assets/7f427fc6-b24c-4653-bb03-1ba6e1d6ffc5" />


**For example:**

<table>
<tr><th>Result</th></tr>
<tr>
<td><pre>nurse_id         first_name       last_name        department_id
---------------  ---------------  ---------------  ---------------
3                Sophia           Clark            3</pre></td>
</tr>
</table>

SQL Code
```
SELECT n.* FROM nurses n
JOIN departments d ON n.department_id = d.department_id
WHERE d.department_name = 'Pediatrics';
```

**Output:**

<img width="682" height="197" alt="image" src="https://github.com/user-attachments/assets/a63b9ea3-b619-46dd-9d3b-76646c10b9fb" />


**Question 4**
---
From the following tables write a SQL query to find those customers with a grade less than 300. Return cust_name, customer city, grade, Salesman, salesmancity. The result should be ordered by ascending customer_id.

**Sample table: customer**

<pre>
customer_id | cust_name       | city       | grade | salesman_id
------------+-----------------+------------+-------+------------
3002        | Nick Rimando    | New York   | 100   | 5001
3007        | Brad Davis      | New York   | 200   | 5001
3005        | Graham Zusi     | California | 200   | 5002
3008        | Julian Green    | London     | 300   | 5002
3004        | Fabian Johnson  | Paris      | 300   | 5006
3009        | Geoff Cameron   | Berlin     | 100   | 5003
3003        | Jozy Altidor    | Moscow     | 200   | 5007
3001        | Brad Guzan      | London     |       | 5005
</pre>

**Sample table: salesman**

<pre>
salesman_id | name        | city     | commission
------------+-------------+----------+------------
5001        | James Hoog  | New York | 0.15
5002        | Nail Knite  | Paris    | 0.13
5005        | Pit Alex    | London   | 0.11
5006        | Mc Lyon     | Paris    | 0.14
5007        | Paul Adam   | Rome     | 0.13
5003        | Lauson Hen  | San Jose | 0.12
</pre>

**For example:**

<table>
<tr><th>Result</th></tr>
<tr>
<td><pre>cust_name        city             grade            Salesman         city
---------------  ---------------  ---------------  ---------------  ----------
Brad Guzan       London           100              Pit Alex         London
Nick Rimando     Chennai          100              Bob Emily        New York
Jozy Altidore    Moscow           200              Paul Adam        Rome
Graham Zusi      California       200              Nail Knite       Paris
Brad Davis       New York         200              Bob Emily        New York
Geoff Cameron    Berlin           100              Lauson Hen       San Jose</pre></td>
</tr>
</table>

SQL Code
```
SELECT cust_name, customer.city, grade, name AS Salesman, salesman.city
FROM customer JOIN salesman ON customer.salesman_id = salesman.salesman_id
WHERE grade < 300 ORDER BY customer_id;
```

**Output:**

<img width="795" height="387" alt="image" src="https://github.com/user-attachments/assets/1852216b-2331-4b76-9eaa-9e0992b4841f" />


**Question 5**
---
From the following tables write a SQL query to find those orders where the order amount exists between 500 and 2000. Return ord_no, purch_amt, cust_name, city.

**Sample table: customer**

<pre>
customer_id | cust_name       | city       | grade | salesman_id
------------+-----------------+------------+-------+------------
3002        | Nick Rimando    | New York   | 100   | 5001
3007        | Brad Davis      | New York   | 200   | 5001
3005        | Graham Zusi     | California | 200   | 5002
3008        | Julian Green    | London     | 300   | 5002
3004        | Fabian Johnson  | Paris      | 300   | 5006
3009        | Geoff Cameron   | Berlin     | 100   | 5003
3003        | Jozy Altidor    | Moscow     | 200   | 5007
3001        | Brad Guzan      | London     |       | 5005
</pre>

**Sample table: orders**

<pre>
ord_no      purch_amt   ord_date    customer_id  salesman_id
----------  ----------  ----------  -----------  -----------
70001       150.5       2012-10-05  3005         5002
70009       270.65      2012-09-10  3001         5005
70002       65.26       2012-10-05  3002         5001
70004       110.5       2012-08-17  3009         5003
70007       948.5       2012-09-10  3005         5002
70005       2400.6      2012-07-27  3007         5001
70008       5760        2012-09-10  3002         5001
70010       1983.43     2012-10-10  3004         5006
70003       2480.4      2012-10-10  3009         5003
70012       250.45      2012-06-27  3008         5002
70011       75.29       2012-08-17  3003         5007
70013       3045.6      2012-04-25  3002         5001
</pre>

**For example:**

<table>
<tr><th>Result</th></tr>
<tr>
<td><pre>ord_no           purch_amt        cust_name        city
---------------  ---------------  ---------------  ---------------
70007            948.5            Graham Zusi      California
70010            1983.43          Fabian Johns     Paris</pre></td>
</tr>
</table>

SQL Code
```
SELECT ord_no, purch_amt, cust_name, city
FROM orders JOIN customer ON orders.customer_id = customer.customer_id
WHERE purch_amt BETWEEN 500 AND 2000;
```

**Output:**

<img width="1446" height="495" alt="image" src="https://github.com/user-attachments/assets/c8e21658-2596-4902-a74c-6ccafa6d4c02" />


**Question 6**
---
From the following tables write a SQL query to locate those salespeople who do not live in the same city where their customers live and have received a commission of more than 12% from the company. Return Customer Name, customer city, Salesman, salesman city, commission.

**Sample table: customer**

<pre>
customer_id | cust_name       | city       | grade | salesman_id
------------+-----------------+------------+-------+------------
3002        | Nick Rimando    | New York   | 100   | 5001
3007        | Brad Davis      | New York   | 200   | 5001
3005        | Graham Zusi     | California | 200   | 5002
3008        | Julian Green    | London     | 300   | 5002
3004        | Fabian Johnson  | Paris      | 300   | 5006
3009        | Geoff Cameron   | Berlin     | 100   | 5003
3003        | Jozy Altidor    | Moscow     | 200   | 5007
3001        | Brad Guzan      | London     |       | 5005
</pre>

**Sample table: salesman**

<pre>
salesman_id | name        | city     | commission
------------+-------------+----------+------------
5001        | James Hoog  | New York | 0.15
5002        | Nail Knite  | Paris    | 0.13
5005        | Pit Alex    | London   | 0.11
5006        | Mc Lyon     | Paris    | 0.14
5007        | Paul Adam   | Rome     | 0.13
5003        | Lauson Hen  | San Jose | 0.12
</pre>

**For example:**

<table>
<tr><th>Result</th></tr>
<tr>
<td><pre>Customer Name    city             Salesman         city             commission
---------------  ---------------  ---------------  ---------------  ----------
Nick Rimando     Chennai          Bob Emily        New York         0.15
Graham Zusi      California       Nail Knite       Paris            0.13
Julian Green     London           Nail Knite       Paris            0.13
Jozy Altidore    Moscow           Paul Adam        Rome             0.13</pre></td>
</tr>
</table>

SQL Code
```
SELECT cust_name AS 'Customer Name', customer.city, name AS Salesman, salesman.city, commission
FROM customer JOIN salesman ON customer.salesman_id = salesman.salesman_id
WHERE customer.city <> salesman.city AND commission > 0.12;
```

**Output:**

<img width="1252" height="487" alt="image" src="https://github.com/user-attachments/assets/5ac1da17-a8d8-4c76-80c8-6e7531b63bbd" />


**Question 7**
---
SQL statement to generate a report with customer name, city, order number, order date, order amount, salesperson name, and commission to determine if any of the existing customers have not placed orders or if they have placed orders through their salesman or by themselves.

**Sample table: customer**

<pre>
customer_id | cust_name       | city       | grade | salesman_id
------------+-----------------+------------+-------+------------
3002        | Nick Rimando    | New York   | 100   | 5001
3007        | Brad Davis      | New York   | 200   | 5001
3005        | Graham Zusi     | California | 200   | 5002
3008        | Julian Green    | London     | 300   | 5002
3004        | Fabian Johnson  | Paris      | 300   | 5006
3009        | Geoff Cameron   | Berlin     | 100   | 5003
3003        | Jozy Altidor    | Moscow     | 200   | 5007
3001        | Brad Guzan      | London     |       | 5005
</pre>

**Sample table: orders**

<pre>
ord_no      purch_amt   ord_date    customer_id  salesman_id
----------  ----------  ----------  -----------  -----------
70001       150.5       2012-10-05  3005         5002
70009       270.65      2012-09-10  3001         5005
70002       65.26       2012-10-05  3002         5001
70004       110.5       2012-08-17  3009         5003
70007       948.5       2012-09-10  3005         5002
70005       2400.6      2012-07-27  3007         5001
70008       5760        2012-09-10  3002         5001
70010       1983.43     2012-10-10  3004         5006
70003       2480.4      2012-10-10  3009         5003
70012       250.45      2012-06-27  3008         5002
70011       75.29       2012-08-17  3003         5007
70013       3045.6      2012-04-25  3002         5001
</pre>

**Sample table: salesman**

<pre>
salesman_id | name        | city     | commission
------------+-------------+----------+------------
5001        | James Hoog  | New York | 0.15
5002        | Nail Knite  | Paris    | 0.13
5005        | Pit Alex    | London   | 0.11
5006        | Mc Lyon     | Paris    | 0.14
5007        | Paul Adam   | Rome     | 0.13
5003        | Lauson Hen  | San Jose | 0.12
</pre>

**For example:**

<table>
<tr><th>Result</th></tr>
<tr>
<td><pre>cust_name        city             ord_no           ord_date         Order Amount  name        commission
---------------  ---------------  ---------------  ---------------  ------------  ----------  ----------
Nick Rimando     Chennai          70002            2012-10-05       65.26         Bob Emily   0.15
Nick Rimando     Chennai          70008            2012-09-10       5760.0        Bob Emily   0.15
Nick Rimando     Chennai          70013            2012-04-25       3045.6        Bob Emily   0.15
Graham Zusi      California       70001            2012-10-05       150.5         Nail Knite  0.13
Graham Zusi      California       70007            2012-09-10       948.5         Nail Knite  0.13
Brad Guzan       London           70009            2012-09-10       270.65        Pit Alex    0.11
Fabian Johns     Paris            70010            2012-10-10       1983.43       Mc Lyon     0.14
Brad Davis       New York         70005            2012-07-27       2400.6        Bob Emily   0.15
Geoff Cameron    Berlin           70003            2012-10-10       2480.4        Lauson Hen  0.12
Geoff Cameron    Berlin           70004            2012-08-17       110.5         Lauson Hen  0.12
Julian Green     London           70012            2012-06-27       250.45        Nail Knite  0.13
Jozy Altidore    Moscow           70011            2012-08-17       75.29         Paul Adam   0.13</pre></td>
</tr>
</table>

SQL Code
```
SELECT cust_name, customer.city, ord_no, ord_date, purch_amt AS "Order Amount", name, commission FROM customer
LEFT JOIN orders ON customer.customer_id = orders.customer_id
LEFT JOIN salesman ON orders.salesman_id = salesman.salesman_id;
```

**Output:**

<img width="1517" height="876" alt="image" src="https://github.com/user-attachments/assets/c666f8fd-0ed1-4241-be03-c968f3fa3bdb" />


**Question 8**
---
**Write the SQL query that achieves the selection of the date of birth from the "patients" table (aliased as "p") and all columns from the "appointments" table (aliased as "a"), with an inner join on the "patient_id" column and a condition filtering for patients with the first name 'Alice'.**

**PATIENTS TABLE:**

**ATTRIBUTES:** patient_id, first_name, last_name, date_of_birth, admission_date, discharge_date, doctor_id

<img width="1052" height="172" alt="image" src="https://github.com/user-attachments/assets/52292279-b9f8-4a0c-83ce-b1b22303a467" />


**APPOINTMENTS TABLE:**

**ATTRIBUTES:** appointment_id, patient_id, doctor_id, appointment_date

<img width="1039" height="169" alt="image" src="https://github.com/user-attachments/assets/b7396ea6-8b03-41c2-8673-7994c1088af4" />


**For example:**

<table>
<tr><th>Result</th></tr>
<tr><td><pre>date_of_birth    appointment_id   patient_id       doctor_id        appointment_date
---------------  ---------------  ---------------  ---------------  -------------------
1980-05-12       1                1                1                2024-01-05 10:00:00</pre></td></tr>
</table>

SQL Code
```
SELECT p.date_of_birth, a.* FROM patients p
JOIN appointments a ON p.patient_id = a.patient_id
WHERE p.first_name = 'Alice';
```

**Output:**

<img width="1705" height="377" alt="image" src="https://github.com/user-attachments/assets/3993dd13-569e-4938-8839-df69d40a7ac7" />


**Question 9**
---
**Write the SQL query that achieves the selection of the "cust_name" and "city" columns from the "customer" table (aliased as "c"), and the "ord_no," "ord_date," and "purch_amt" columns from the "orders" table (aliased as "o"), with a left join on the "customer_id" column and a condition filtering for customers in the city 'London'.**

**'customer' Table:**

ATTRIBUTES: customer_id, cust_name, city, grade, salesman_id

**'orders' Table:**

ATTRIBUTES: ord_no, purch_amt, ord_date, customer_id, salesman_id

**For example:**

<table>
<tr><th>Result</th></tr>
<tr><td><pre>cust_name        city             ord_no           ord_date         purch_amt
---------------  ---------------  ---------------  ---------------  ----------
Brad Guzan       London           70009            2012-09-10       270.65
Julian Green     London           70012            2012-06-27       250.45</pre></td></tr>
</table>

SQL Code
```
SELECT c.cust_name, c.city, o.ord_no, o.ord_date, o.purch_amt FROM customer c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE c.city = 'London';
```

**Output:**

<img width="1031" height="295" alt="Screenshot 2026-12-02 124434" src="https://github.com/user-attachments/assets/e0066e3f-9d38-41ca-90f3-2b6c4f643cbb" />


**Question 10**
---
**Write the SQL query that achieves the selection of the "name" column from the "salesman" table (aliased as "salesman_name") and the "cust_name" column from the "customer" table (aliased as "customer_name"), with a left join on the "salesman_id" column.**

**Customer Table:**

ATTRIBUTES: customer_id, cust_name, city, grade, salesman_id

**Salesman Table:**

ATTRIBUTES: salesman_id, name, city, commission

**For example:**

<table>
<tr><th>Result</th></tr>
<tr><td><pre>salesman_name    customer_name
---------------  ---------------
Bob Emily        Brad Davis
Bob Emily        Nick Rimando
Nail Knite       Graham Zusi
Nail Knite       Julian Green
Pit Alex         Brad Guzan
Mc Lyon          Fabian Johns
Paul Adam        Jozy Altidore
Lauson Hen       Geoff Cameron</pre></td></tr>
</table>

SQL Code
```
SELECT s.name AS salesman_name, c.cust_name AS customer_name FROM salesman s
LEFT JOIN customer c ON s.salesman_id = c.salesman_id;
```

**Output:**

<img width="767" height="937" alt="image" src="https://github.com/user-attachments/assets/e23baf3f-9eaa-483b-a566-385898de239f" />


## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.
