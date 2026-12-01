# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
--
**How many patients are there in each city?**

**Sample table:** Patients Table

<img width="1076" height="161" alt="image" src="https://github.com/user-attachments/assets/1bf7238c-55bf-4432-aa66-8cb6c9965073" />

**For example:**

<table>
<tr><th>Result</th></tr>
<tr>
<td><pre>Address     TotalPatients
----------  -------------
Berlin      3
Chicago     4
Mexico      3</pre></td>
</tr>
</table>

SQL Code
```
SELECT Address,COUNT(*) AS TotalPatients FROM Patients GROUP BY Address ORDER BY Address;
```

**Output:**

<img width="657" height="412" alt="image" src="https://github.com/user-attachments/assets/2fda427a-f094-4f6e-b4b5-ea1ca8e6d1fa" />


**Question 2**
---
**How many medical records does each doctor have?**

**Sample table:** MedicalRecords Table

<img width="1089" height="164" alt="image" src="https://github.com/user-attachments/assets/d32c95e6-8ccb-4280-bbff-9ad91a04bbb5" />

**For example:**

<table>
<tr><th>Result</th></tr>
<tr>
<td><pre>DoctorID    TotalRecords
----------  ------------
3           4
5           1
6           1
7           1
8           3</pre></td>
</tr>
</table>

SQL Code
```
SELECT DoctorID,COUNT(*) AS TotalRecords FROM MedicalRecords GROUP BY DoctorID;
```

**Output:**

<img width="642" height="627" alt="image" src="https://github.com/user-attachments/assets/c774b549-9f6c-4ae1-a0f0-bec3ff09e46e" />


**Question 3**
---
**How many medical records are there for each patient?**

**Sample table:** MedicalRecords Table

<img width="1089" height="164" alt="image" src="https://github.com/user-attachments/assets/1f91a727-5ec6-4db7-aacf-bc515c8820ca" />

**For example:**

<table>
<tr><th>Result</th></tr>
<tr>
<td><pre>PatientID   TotalRecords
----------  ------------
4           4
5           1
6           1
7           1
8           1
10          2</pre></td>
</tr>
</table>

SQL Code
```
SELECT PatientID,COUNT(*) AS TotalRecords FROM MedicalRecords GROUP BY PatientID;
```

**Output:**

<img width="662" height="652" alt="image" src="https://github.com/user-attachments/assets/b0302424-2421-40a7-963c-780cffb89610" />


**Question 4**
---
Write a SQL query to find the total amount of fruits with a unit type of 'LB'.

**Note:** Inventory attribute contains amount of fruits.

**Table: fruits**

<pre>
name        type
----------  ----------
id          INTEGER
name        TEXT
unit        TEXT
inventory   INTEGER
price       REAL
</pre>

**For example:**

<table>
<tr><th>Result</th></tr>
<tr>
<td><pre>total
----------
225</pre></td>
</tr>
</table>

SQL Code
```
SELECT SUM(inventory) AS total FROM fruits WHERE unit = 'LB';
```

**Output:**

<img width="357" height="305" alt="image" src="https://github.com/user-attachments/assets/2fb77c2c-4a3b-4a3c-9f75-f0d8a7b16e22" />


**Question 5**
---
Write a SQL query to find how many employees work in California?

**Table: employee**

<pre>
name        type
----------  ----------
id          INTEGER
name        TEXT
age         INTEGER
city        TEXT
income      INTEGER
</pre>

**For example:**

<table>
<tr><th>Result</th></tr>
<tr>
<td><pre>employees_in_california
-----------------------
2</pre></td>
</tr>
</table>

SQL Code
```
SELECT COUNT(*) AS employees_in_california FROM employee WHERE city = 'California';
```

**Output:**

<img width="642" height="307" alt="image" src="https://github.com/user-attachments/assets/93357b8e-b8ab-43fd-8d27-ef7e41bd8a4b" />


**Question 6**
---
Write a SQL query to find the average length of email addresses (in characters):

**Table: customer**

<pre>
name        type
----------  ----------
id          INTEGER
name        TEXT
city        TEXT
email       TEXT
phone       INTEGER
</pre>

**For example:**

<table>
<tr><th>Result</th></tr>
<tr>
<td><pre>avg_email_length
----------------
15.0</pre></td>
</tr>
</table>

SQL Code
```
SELECT AVG(LENGTH(email)) AS avg_email_length FROM customer;
```

**Output:**

<img width="507" height="312" alt="image" src="https://github.com/user-attachments/assets/5c727a62-9a0f-4be8-8d16-933d43085d52" />


**Question 7**
---
Write a SQL query to find the customer with longest name?

**Table: customer**

<pre>
name        type
----------  ----------
id          INTEGER
name        TEXT
city        TEXT
email       TEXT
phone       INTEGER
</pre>

**For example:**

<table>
<tr><th>Result</th></tr>
<tr>
<td><pre>name          length
------------  ----------
Preeti Patel  12</pre></td>
</tr>
</table>

SQL Code
```
SELECT name,LENGTH(name) AS length FROM customer ORDER BY LENGTH(name) DESC LIMIT 1;
```

**Output:**

<img width="680" height="301" alt="image" src="https://github.com/user-attachments/assets/e01119a9-79b3-4d0c-a9bf-6772c9d1c5d4" />


**Question 8**
---
Which cities (addresses) in the "customer1" table have an average salary lesser than Rs. 15000?

**Sample table: customer1**

<img width="992" height="173" alt="image" src="https://github.com/user-attachments/assets/a0d6d5a7-bfed-4c31-8a09-68277e997d46" />

**For example:**

<table>
<tr><th>Result</th></tr>
<tr>
<td><pre>address     AVG(salary)
----------  -----------
Ahmedabad   2000.0
Bhopal      8500.0
Delhi       1500.0
Hyderabad   4500.0
Indore      10000.0
Kota        2000.0
Mumbai      6500.0</pre></td>
</tr>
</table>

SQL Code
```
SELECT address,AVG(salary) FROM customer1 GROUP BY address HAVING AVG(salary) < 15000;
```

**Output:**

<img width="572" height="601" alt="image" src="https://github.com/user-attachments/assets/648024ab-c259-420f-a7c2-c46b59b45d37" />


**Question 9**
---
**Write the SQL query that achieves the grouping of data by age, calculates the minimum income for each age group, and includes only those age groups where the minimum income is less than 1,000,000.**

**Sample table: employee**

<img width="1011" height="215" alt="image" src="https://github.com/user-attachments/assets/30864158-df11-4dc9-9c3b-fbc6ecfed22a" />

**For example:**

<table>
<tr><th>Result</th></tr>
<tr>
<td><pre>age         Income
----------  ----------
32          200000
40          350000
45          450000</pre></td>
</tr>
</table>

SQL Code
```
SELECT age,MIN(income) AS Income FROM employee GROUP BY age HAVING MIN(income)<1000000;
```

**Output:**

<img width="620" height="430" alt="image" src="https://github.com/user-attachments/assets/48fe9c19-769c-4771-a892-90c23fcd7e2a" />


**Question 10**
---
Write the SQL query that achieves the grouping of data by occupation, calculates the total work hours for each occupation, and excludes occupations where the total work hour sum is not greater than 20.

**Sample table: employee1**

<img width="1031" height="203" alt="image" src="https://github.com/user-attachments/assets/b80cb805-5bd9-4ff1-8036-e307bcc23581" />

**For example:**

<table>
<tr><th>Result</th></tr>
<tr>
<td><pre>occupation  SUM(workhour)
----------  -------------
Business    30
Doctor      30
Engineer    24
Teacher     27</pre></td>
</tr>
</table>

SQL Code
```
SELECT occupation,SUM(workhour) FROM employee1 GROUP BY occupation HAVING SUM(workhour) > 20;
```

**Output:**

<img width="620" height="456" alt="image" src="https://github.com/user-attachments/assets/7d733f7c-ed89-4dc3-854d-68850e3ad73c" />


## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
