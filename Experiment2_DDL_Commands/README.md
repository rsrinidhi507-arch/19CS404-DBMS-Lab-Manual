# Experiment 2: DDL Commands

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**
--
Write a SQL query to **Add a new ParentsNumber column as number and Adhar_Number as Number in the Student_details table.**

**For example:**

<table>
<tr><th>Test</th><th>Result</th></tr>
<tr>
<td><pre>pragma table_info('Student_details');</pre></td>
<td><pre>cid  name           type           notnu  dflt_value  pk
---  -------------  -------------  -----  ----------  --
0    RollNo         int            0                  1
1    Name           VARCHAR(100)   1                  0
2    Gender         TEXT           1                  0
3    Subject        VARCHAR(30)    0                  0
4    MARKS          INT (3)        0                  0
5    ParentsNumber  number         0                  0
6    Adhar_Number   number         0                  0</pre></td>
</tr>
</table>

SQL Code:
```
ALTER TABLE Student_details ADD ParentsNumber number;

ALTER TABLE Student_details ADD Adhar_Number number;
```
**Output:**

<img width="1317" height="257" alt="image" src="https://github.com/user-attachments/assets/f95191ec-4203-421b-8797-2d2bbe615b90" />


**Question 2**
---
Insert a new product with ProductID `101`, Name `Laptop`, Category `Electronics`, Price `1500`, and Stock `50` into the `Products` table.

**For example:**

<table>
<tr><th>Test</th><th>Result</th></tr>
<tr>
<td><pre>SELECT * FROM Products WHERE ProductID = 101;</pre></td>
<td><pre>ProductID   Name        Category     Price       Stock
----------  ----------  -----------  ----------  ----------
101         Laptop      Electronics  1500        50</pre></td>
</tr>
</table>

SQL Code:
```
INSERT INTO Products(ProductID,Name,Category,Price,Stock)VALUES(101,'Laptop','Electronics',1500,50);
```
**Output:**

<img width="1317" height="160" alt="image" src="https://github.com/user-attachments/assets/0ec3a4e9-7227-4279-a9e4-6249113e177c" />


**Question 3**
---
Insert all books from `Out_of_print_books` into `Books`.

Table attributes are `ISBN, Title, Author, Publisher, YearPublished`

**For example:**

<table>
<tr><th>Test</th><th>Result</th></tr>
<tr>
<td><pre>select * from Books;</pre></td>
<td><pre>ISBN            Title           Author              Publisher      YearPublished
--------------  --------------  ------------------  -------------  -------------
978-1234567890  The Lost World  Arthur Conan Doyle  Vintage Books  1912
978-0987654321  Gone with the   Margaret Mitchell   Macmillan      1936
978-1122334455  Moby Dick       Herman Melville     Harper & Brot  1851</pre></td>
</tr>
</table>

SQL Code:
```
INSERT INTO Books

SELECT * FROM out_of_print_books;
```

**Output:**

<img width="1317" height="186" alt="image" src="https://github.com/user-attachments/assets/b28d70b5-06df-451a-a3ee-93455bacc2ed" />


**Question 4**
---
Write an SQL query to add a new column `email` of type `TEXT` to the `Student_details` table, and ensure that this column cannot contain `NULL` values and make default value as 'Invalid'.

**For example:**

<table>
<tr><th>Test</th><th>Result</th></tr>
<tr>
<td><pre>INSERT INTO Student_details (RollNo, Name, Gender, Subject, email)
VALUES (1, 'John Doe', 'M', 'Math', 'john@example.com');
select * from Student_details;</pre></td>
<td><pre>RollN  Name   Gen  Subject     email
-----  -----  ---  ----------  ----------------
1      John   M    Math        john@example.com</pre></td>
</tr>
</table>

SQL Code:
```
ALTER TABLE Student_details ADD COLUMN email TEXT NOT NULL DEFAULT 'Invalid';
```

**Output:**

<img width="1312" height="151" alt="image" src="https://github.com/user-attachments/assets/eb398e13-c4ab-476f-94ed-e4e0d5b5e88f" />


**Question 5**
---
Create a table named `Bonuses` with the following constraints:

- `BonusID` as INTEGER should be the primary key.
- `EmployeeID` as INTEGER should be a foreign key referencing `Employees(EmployeeID)`.
- `BonusAmount` as REAL should be greater than 0.
- `BonusDate` as DATE.
- `Reason` as TEXT should not be NULL.

**For example:**

<table>
<tr><th>Test</th><th>Result</th></tr>
<tr>
<td><pre>INSERT INTO Bonuses (BonusID, EmployeeID, BonusAmount, BonusDate, Reason)
VALUES (1, 6, 1000.0, '2024-08-01', 'Outstanding performance');
SELECT * FROM Bonuses;</pre></td>
<td><pre>BonusID     EmployeeID  BonusAmount  BonusDate   Reason
----------  ----------  -----------  ----------  -----------------------
1           6           1000.0       2024-08-01  Outstanding performance</pre></td>
</tr>
</table>

SQL Code:
```
CREATE TABLE Bonuses(
BonusID INTEGER PRIMARY KEY,
EmployeeID INTEGER,
BonusAmount REAL CHECK(BonusAmount>0),
BonusDate DATE,
Reason TEXT NOT NULL,
FOREIGN KEY (EmployeeID) REFERENCES Employees(EmployeeID)
);
```

**Output:**

<img width="1806" height="182" alt="image" src="https://github.com/user-attachments/assets/5b48c0af-804c-4c75-a4a8-e5a9b6d150f9" />

**Question 6**
---
**Create a table named `Employees` with the following columns:**

- `EmployeeID` as `INTEGER`
- `FirstName` as `TEXT`
- `LastName` as `TEXT`
- `HireDate` as `DATE`

**For example:**

<table>
<tr><th>Test</th><th>Result</th></tr>
<tr>
<td><pre>pragma table_info('Employees');</pre></td>
<td><pre>cid   name        type        notnull  dflt_value  pk
----  ----------  ----------  -------  ----------  --
0     EmployeeID  INTEGER     0                    0
1     FirstName   TEXT        0                    0
2     LastName    TEXT        0                    0
3     HireDate    DATE        0                    0</pre></td>
</tr>
</table>

SQL Code:
```
CREATE TABLE Employees(
EmployeeID INTEGER,
FirstName TEXT,
LastName TEXT,
HireDate DATE
);
```

**Output:**

<img width="1067" height="167" alt="image" src="https://github.com/user-attachments/assets/849aa5da-306a-4029-b763-3d623e20b21a" />


**Question 7**
---
###### Create a table named `Invoices` with the following constraints:

- `InvoiceID` as INTEGER should be the primary key.
- `InvoiceDate` as DATE.
- `Amount` as REAL should be greater than 0.
- `DueDate` as DATE should be greater than the `InvoiceDate`.
- `OrderID` as INTEGER should be a foreign key referencing `Orders(OrderID)`.

**For example:**

<table>
<tr><th>Test</th><th>Result</th></tr>
<tr>
<td><pre>INSERT INTO Orders (OrderID, OrderDate, CustomerID) VALUES (1, '2024-08-01', 1);
INSERT INTO Invoices (InvoiceID, InvoiceDate, Amount, DueDate, OrderID) VALUES (1, '2024-08-01', 100.0, '2024-09-01', 1);
SELECT * FROM Invoices;</pre></td>
<td><pre>InvoiceID   InvoiceDate  Amount      DueDate     OrderID
----------  -----------  ----------  ----------  ----------
1           2024-08-01   100.0       2024-09-01  1</pre></td>
</tr>
</table>

SQL Code:
```
CREATE TABLE Invoices(
InvoiceID INTEGER PRIMARY KEY,
InvoiceDate DATE,
Amount REAL CHECK (Amount>0),
DueDate DATE CHECK(DueDate>InvoiceDate),
OrderID INTEGER,
FOREIGN KEY (OrderID) REFERENCES Orders(OrderID)
);

```

**Output:**

<img width="1347" height="142" alt="image" src="https://github.com/user-attachments/assets/e91e3728-cc1f-4798-899a-74eac802d8de" />


**Question 8**
---
###### Create a table named `ProjectAssignments` with the following constraints:

- `AssignmentID` as INTEGER should be the primary key.
- `EmployeeID` as INTEGER should be a foreign key referencing `Employees(EmployeeID)`.
- `ProjectID` as INTEGER should be a foreign key referencing `Projects(ProjectID)`.
- `AssignmentDate` as DATE should be NOT NULL.

**For example:**

<table>
<tr><th>Test</th><th>Result</th></tr>
<tr>
<td><pre>INSERT INTO ProjectAssignments (AssignmentID, EmployeeID, ProjectID, AssignmentDate) VALUES (2, 99, 1, '2024-01-03');</pre></td>
<td><pre>Error: FOREIGN KEY constraint failed</pre></td>
</tr>
</table>

SQL Code:
```
CREATE TABLE ProjectAssignments(
AssignmentID INTEGER PRIMARY KEY,
EmployeeID INTEGER,
ProjectID INTEGER,
AssignmentDate DATE NOT NULL,
FOREIGN KEY (EmployeeID) REFERENCES Employees(EmployeeID),
FOREIGN KEY (ProjectID) REFERENCES Projects(ProjectID)
);
```
**Output:**

<img width="1667" height="210" alt="image" src="https://github.com/user-attachments/assets/16a394eb-5bb5-458a-8eba-ee5dfc806c2c" />


**Question 9**
---
###### Create a table named `Department` with the following constraints:

- `DepartmentID` as INTEGER should be the primary key.
- `DepartmentName` as TEXT should be unique and not NULL.
- `Location` as TEXT.

**For example:**

<table>
<tr><th>Test</th><th>Result</th></tr>
<tr>
<td><pre>INSERT INTO Department (DepartmentID, DepartmentName, Location) VALUES (1, 'Human Resources', 'New York');
select * from Department;</pre></td>
<td><pre>DepartmentID  DepartmentName   Location
------------  ---------------  ----------
1             Human Resources  New York</pre></td>
</tr>
</table>

SQL Code:
```
CREATE TABLE Department(
DepartmentID INTEGER PRIMARY KEY,
DepartmentName TEXT UNIQUE NOT NULL,
Location TEXT
);
```

**Output:**

<img width="1766" height="201" alt="image" src="https://github.com/user-attachments/assets/d261584f-4278-4d34-bd0c-f3aea1e64654" />


**Question 10**
---
In the `Student_details` table, insert a student record where some fields are `NULL`, another record where all fields are filled without any `NULL` values, and a third record where some fields are filled, and others are left as `NULL`.

| RollNo | Name           | Gender | Subject      | MARKS |
|--------|----------------|--------|--------------|-------|
| 205    | Olivia Green   | F      |              |       |
| 207    | Liam Smith     | M      | Mathematics  | 85    |
| 208    | Sophia Johnson | F      | Science      |       |

**For example:**

<table>
<tr><th>Test</th><th>Result</th></tr>
<tr>
<td><pre>select * from Student_details;</pre></td>
<td><pre>RollNo      Name          Gender      Subject     MARKS
----------  ------------  ----------  ----------  ----------
205         Olivia Green  F
207         Liam Smith    M           Mathematic  85
208         Sophia Johns  F           Science</pre></td>
</tr>
</table>

SQL Code:
```
INSERT INTO Student_details (RollNo,Name,Gender,Subject,MARKS) VALUES (205,'Olivia Green','F',NULL,NULL);
INSERT INTO Student_details (RollNo,Name,Gender,Subject,MARKS) VALUES (207,'Liam Smith','M','Mathematics',85);
INSERT INTO Student_details (RollNo,Name,Gender,Subject,MARKS) VALUES (208,'Sophia Johnson','F','Science',NULL);  

```

**Output:**

<img width="1352" height="207" alt="image" src="https://github.com/user-attachments/assets/57cf4a2f-3c6b-4c3f-a709-b6ffe9a52a04" />



## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
