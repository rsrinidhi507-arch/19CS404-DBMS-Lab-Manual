# Experiment 5: Subqueries and Views

## AIM
To study and implement subqueries and views.

## THEORY

### Subqueries
A subquery is a query inside another SQL query and is embedded in:
- WHERE clause
- HAVING clause
- FROM clause

**Types:**
- **Single-row subquery**:
  Sub queries can also return more than one value. Such results should be made use along with the operators in and any.
- **Multiple-row subquery**:
  Here more than one subquery is used. These multiple sub queries are combined by means of ‘and’ & ‘or’ keywords.
- **Correlated subquery**:
  A subquery is evaluated once for the entire parent statement whereas a correlated Sub query is evaluated once per row processed by the parent statement.

**Example:**
```sql
SELECT * FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
### Views
A view is a virtual table based on the result of an SQL SELECT query.
**Create View:**
```sql
CREATE VIEW view_name AS
SELECT column1, column2 FROM table_name WHERE condition;
```
**Drop View:**
```sql
DROP VIEW view_name;
```

**Question 1**
--
Write a SQL query to retrieve all columns from the `CUSTOMERS` table for customers whose salary is greater than $4500.

**Sample table: CUSTOMERS**

<pre>
ID          NAME        AGE         ADDRESS     SALARY
----------  ----------  ----------  ----------  ----------
1           Ramesh      32          Ahmedabad   2000
2           Khilan      25          Delhi       1500
3           Kaushik     23          Kota        2000
4           Chaitali    25          Mumbai      6500
5           Hardik      27          Bhopal      8500
6           Komal       22          Hyderabad   4500
7           Muffy       24          Indore      10000
</pre>

**For example:**

<table>
<tr><th>Result</th></tr>
<tr>
<td><pre>ID          NAME        AGE         ADDRESS     SALARY
----------  ----------  ----------  ----------  ----------
4           Chaitali    25          Mumbai      6500
5           Hardik      27          Bhopal      8500
7           Muffy       24          Indore      10000</pre></td>
</tr>
</table>

SQL Code
```
SELECT * FROM CUSTOMERS WHERE SALARY > 4500;
```

**Output:**

<img width="1247" height="437" alt="image" src="https://github.com/user-attachments/assets/bbc49e3d-bda7-41c0-a403-86801dfb538f" />


**Question 2**
---
Write a query to display all the customers whose ID is the difference between the salesperson ID of Mc Lyon and 2001.

**salesman table**

<pre>
name          type
------------  ---------------
salesman_id   numeric(5)
name          varchar(30)
city          varchar(15)
commission    decimal(5,2)
</pre>

**customer table**

<pre>
name          type
------------  ----------
customer_id   int
cust_name     text
city          text
grade         int
salesman_id   int
</pre>

**For example:**

<table>
<tr><th>Result</th></tr>
<tr>
<td><pre>customer_id  cust_name    city        grade       salesman_id
-----------  -----------  ----------  ----------  -----------
3005         Graham Zusi  California  200         5002</pre></td>
</tr>
</table>

SQL Code
```
SELECT * FROM customer
WHERE customer_id = ( SELECT salesman_id FROM salesman WHERE name = 'Mc Lyon') - 2001;
```

**Output:**

<img width="1251" height="345" alt="image" src="https://github.com/user-attachments/assets/b03d73fc-d479-4636-9418-d4d9db7cc025" />


**Question 3**
---
Write a SQL query to retrieve all columns from the `CUSTOMERS` table for customers whose Address as Delhi.

**Sample table: CUSTOMERS**

<pre>
ID          NAME        AGE         ADDRESS     SALARY
----------  ----------  ----------  ----------  ----------
1           Ramesh      32          Ahmedabad   2000
2           Khilan      25          Delhi       1500
3           Kaushik     23          Kota        2000
4           Chaitali    25          Mumbai      6500
5           Hardik      27          Bhopal      8500
6           Komal       22          Hyderabad   4500
7           Muffy       24          Indore      10000
</pre>

**For example:**

<table>
<tr><th>Result</th></tr>
<tr>
<td><pre>ID          NAME        AGE         ADDRESS     SALARY
----------  ----------  ----------  ----------  ----------
2           Khilan      25          Delhi       1500</pre></td>
</tr>
</table>

SQL Code
```
SELECT * FROM CUSTOMERS WHERE ADDRESS = 'Delhi';
```

**Output:**

<img width="1212" height="320" alt="image" src="https://github.com/user-attachments/assets/be8999cd-0698-4326-a403-8809d177a1a2" />


**Question 4**
---
From the following tables, write a SQL query to find those salespeople who earned the maximum commission. Return ord_no, purch_amt, ord_date, and salesman_id.

**salesman table**

<pre>
name          type
------------  ---------------
salesman_id   numeric(5)
name          varchar(30)
city          varchar(15)
commission    decimal(5,2)
</pre>

**orders table**

<pre>
name          type
------------  --------
order_no      int
purch_amt     real
order_date    text
customer_id   int
salesman_id   int
</pre>

**For example:**

<table>
<tr><th>Result</th></tr>
<tr>
<td><pre>ord_no      purch_amt   ord_date    salesman_id
----------  ----------  ----------  -----------
70002       65.26       2012-10-05  5001
70005       2400.6      2012-07-27  5001
70008       5760.0      2012-09-10  5001
70013       3045.6      2012-04-25  5001</pre></td>
</tr>
</table>

SQL Code
```
SELECT ord_no, purch_amt, ord_date, salesman_id FROM orders
WHERE salesman_id IN (SELECT salesman_id FROM salesman WHERE commission = (SELECT MAX(commission) FROM salesman));
```

**Output:**

<img width="1002" height="472" alt="image" src="https://github.com/user-attachments/assets/cd8119c7-569e-4cd2-9378-4b2d16c90da2" />


**Question 5**
---
**Write a SQL query to Retrieve the names and cities of customers who have the same city as customers with IDs 3 and 7.**

**SAMPLE TABLE: customer**

<pre>
name          type
------------  ---------------
id            INTEGER
name          TEXT
city          TEXT
email         TEXT
phone         INTEGER
</pre>

**For example:**

<table>
<tr><th>Result</th></tr>
<tr>
<td><pre>name   city
-----  ---------------
Neha   Bangalore
Rohit  Bangalore
Manoj  Bangalore
Vivek  Chandigarh</pre></td>
</tr>
</table>

SQL Code
```
SELECT name, city FROM customer
WHERE city IN (SELECT city FROM customer WHERE id IN (3, 7));
```

**Output:**

<img width="582" height="455" alt="image" src="https://github.com/user-attachments/assets/cc7b22d2-0b5b-44f4-a3c2-fcaf18016f4b" />


**Question 6**
---
From the following tables write a SQL query to find all orders generated by London-based salespeople. Return ord_no, purch_amt, ord_date, customer_id, salesman_id.

**salesman table**

<pre>
name          type
------------  ---------------
salesman_id   numeric(5)
name          varchar(30)
city          varchar(15)
commission    decimal(5,2)
</pre>

**orders table**

<pre>
name          type
------------  --------
order_no      int
purch_amt     real
order_date    text
customer_id   int
salesman_id   int
</pre>

**For example:**

<table>
<tr><th>Result</th></tr>
<tr>
<td><pre>ord_no      purch_amt   ord_date    customer_id  salesman_id
----------  ----------  ----------  -----------  -----------
70009       270.65      2012-09-10  3001         5005</pre></td>
</tr>
</table>

SQL Code
```
SELECT ord_no, purch_amt, ord_date, customer_id, salesman_id FROM orders
WHERE salesman_id IN (SELECT salesman_id FROM salesman WHERE city = 'London');
```

**Output:**

<img width="1235" height="401" alt="image" src="https://github.com/user-attachments/assets/2283ef5d-1240-4f89-88c5-36baf987a0b6" />


**Question 7**
---
From the following tables write a SQL query to find all orders generated by New York-based salespeople. Return ord_no, purch_amt, ord_date, customer_id, salesman_id.

**salesman table**

<pre>
name          type
------------  ---------------
salesman_id   numeric(5)
name          varchar(30)
city          varchar(15)
commission    decimal(5,2)
</pre>

**orders table**

<pre>
name          type
------------  --------
order_no      int
purch_amt     real
order_date    text
customer_id   int
salesman_id   int
</pre>

**For example:**

<table>
<tr><th>Result</th></tr>
<tr>
<td><pre>ord_no      purch_amt   ord_date    customer_id  salesman_id
----------  ----------  ----------  -----------  -----------
70002       65.26       2012-10-05  3002         5001
70005       2400.6      2012-07-27  3007         5001
70008       5760.0      2012-09-10  3002         5001
70013       3045.6      2012-04-25  3002         5001</pre></td>
</tr>
</table>

SQL Code
```
SELECT ord_no, purch_amt, ord_date, customer_id, salesman_id FROM orders
WHERE salesman_id IN (SELECT salesman_id FROM salesman WHERE city = 'New York');
```

**Output:**

<img width="1247" height="462" alt="image" src="https://github.com/user-attachments/assets/a8757647-ab26-4f58-89ee-cb21f86ce3b4" />


**Question 8**
---
Write a SQL query that retrieve all the columns from the table "Grades", where the grade is equal to the maximum grade achieved in each subject.

**Sample table: GRADES (attributes: student_id, student_name, subject, grade)**

<img width="602" height="233" alt="image" src="https://github.com/user-attachments/assets/97237860-3dc0-4215-a0f8-29542fb4b556" />

**For example:**

<table>
<tr><th>Result</th></tr>
<tr>
<td><pre>student_id       student_name     subject          grade
---------------  ---------------  ---------------  ---------------
3                Charlie          Math             95
5                Emma             Science          92
7                John             Social           85</pre></td>
</tr>
</table>

SQL Code
```
SELECT * FROM Grades g
WHERE grade = (SELECT MAX(grade) FROM Grades WHERE subject = g.subject);
```

**Output:**

<img width="1230" height="385" alt="image" src="https://github.com/user-attachments/assets/67a4b6d8-ff8a-4259-abc4-ce8694b94b1f" />


**Question 9**
---
From the following tables write a SQL query to find the order values greater than the average order value of 10th October 2012. Return ord_no, purch_amt, ord_date, customer_id, salesman_id.

**Note:** date should be yyyy-mm-dd format.

**ORDERS TABLE**

<pre>
name          type
----------    ----------
ord_no        int
purch_amt     real
ord_date      text
customer_id   int
salesman_id   int
</pre>

**For example:**

<table>
<tr><th>Result</th></tr>
<tr>
<td><pre>ord_no      purch_amt   ord_date    customer_id  salesman_id
----------  ----------  ----------  -----------  -----------
70005       2400.6      2012-07-27  3007         5001
70008       5760.0      2012-09-10  3002         5001
70003       2480.4      2012-10-10  3009         5003
70013       3045.6      2012-04-25  3002         5001</pre></td>
</tr>
</table>

SQL Code
```
SELECT * FROM orders
WHERE purch_amt > (SELECT AVG(purch_amt) FROM orders WHERE ord_date = '2012-10-10');
```

**Output:**

<img width="1140" height="407" alt="image" src="https://github.com/user-attachments/assets/ec3dff0a-4d39-44b4-a2b0-92722db003cb" />


**Question 10**
---
Write a SQL query that retrieves the names of students and their corresponding grades, where the grade is equal to the minimum grade achieved in each subject.

**Sample table: GRADES (attributes: student_id, student_name, subject, grade)**

<img width="602" height="233" alt="image" src="https://github.com/user-attachments/assets/0c9e131e-957d-43d9-bfac-749663253029" />

**For example:**

<table>
<tr><th>Result</th></tr>
<tr>
<td><pre>student_name     grade
---------------  ---------------
Bob              85
Frank            85
John             85</pre></td>
</tr>
</table>

SQL Code
```
SELECT student_name, grade FROM Grades g
WHERE grade = (SELECT MIN(grade) FROM Grades WHERE subject = g.subject);
```

**Output:**

<img width="702" height="385" alt="image" src="https://github.com/user-attachments/assets/2f093ea1-c058-4b24-8c5e-d08e195825d1" />


## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
