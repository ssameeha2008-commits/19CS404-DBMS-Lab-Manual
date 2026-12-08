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
---


```
CREATE TABLE Bonuses(
BonusID INT PRIMARY KEY,
EmployeeID INT,
BonusAmount REAL CHECK(BonusAmount>0),
BonusDate DATE,
Reason TEXT NOT NULL
);
```

**Output:**

<img width="1457" height="321" alt="image" src="https://github.com/user-attachments/assets/b0e201b8-8f87-44d9-8c5d-aa21114f53fc" />


**Question 2**
---
<img width="920" height="199" alt="image" src="https://github.com/user-attachments/assets/ab26c8e1-d061-4924-9af1-044e9d382e65" />

```
INSERT INTO Products(ProductID,Name,Category,Price,Stock)
VALUES(101,'Laptop','Electronics',1500,50);
```

**Output:**
<img width="1462" height="213" alt="image" src="https://github.com/user-attachments/assets/c1b6deaa-f28a-43c5-a6c9-9d781bb023ea" />


**Question 3**
---
<img width="850" height="355" alt="image" src="https://github.com/user-attachments/assets/32d76caf-df1d-40d8-b418-a6fb248840e8" />


```
CREATE TABLE item(
item_id TEXT PRIMARY KEY,
item_desc TEXT NOT NULL,
rate INT NOT NULL,
icom_id TEXT(4),
FOREIGN KEY (icom_id) REFERENCES company(com_id)
ON UPDATE CASCADE
ON DELETE CASCADE
);
```

**Output:**
<img width="1256" height="260" alt="image" src="https://github.com/user-attachments/assets/0bc18c9f-bee0-477d-9359-94ca7ba5cb41" />


**Question 4**
---
<img width="1152" height="250" alt="image" src="https://github.com/user-attachments/assets/7a6af73f-6515-4ee2-93a2-2d1e25dc89ff" />


```
CREATE TABLE ProjectAssignments(
AssignmentID INT PRIMARY KEY,
EmployeeID INT,
ProjectID INT,
AssignmentDate DATE NOT NULL,
FOREIGN KEY (EmployeeID) REFERENCES Employees(EmployeeID),
FOREIGN KEY (ProjectID) REFERENCES Projects(ProjectID)
);
```

**Output:**
<img width="1246" height="211" alt="image" src="https://github.com/user-attachments/assets/7aa597df-4b14-48e4-9998-5d721a7b181f" />

**Question 5**
---
<img width="796" height="266" alt="image" src="https://github.com/user-attachments/assets/7ca626bc-a263-4239-9001-1483a8f3b971" />


```
INSERT INTO Books(ISBN,Title,Author,Publisher,YearPublished)
SELECT  ISBN, Title, Author, Publisher, YearPublished
FROM  Out_of_print_books;
```

**Output:**
<img width="1238" height="220" alt="image" src="https://github.com/user-attachments/assets/da081fa6-4369-421f-9807-644b4e77eef2" />


**Question 6**
---
<img width="754" height="313" alt="image" src="https://github.com/user-attachments/assets/dad631c5-2c22-4a46-a316-364cb4883062" />

```
CREATE TABLE Events(
EventID INTEGER,
EventName TEXT,
EventDate DATE
);
```

**Output:**
<img width="1245" height="294" alt="image" src="https://github.com/user-attachments/assets/ac9a47b6-84c1-4cb0-aece-b7ea228c6ce9" />


**Question 7**
---
<img width="1257" height="396" alt="image" src="https://github.com/user-attachments/assets/bbb86511-1b9f-4939-8548-e30d0cb3c3b3" />

```
INSERT INTO Products(ProductID,Name,Category,Price,Stock)
VALUES(106,'Fitness Tracker','Wearables',NULL,NULL);
INSERT INTO Products(ProductID,Name,Category,Price,Stock)
VALUES(107,'Laptop','Electronics',999.99,50);
INSERT INTO Products(ProductID,Name,Category,Price,Stock)
VALUES(108,'Wireless Earbuds','Accessories',NULL,100);
```

**Output:**
<img width="1244" height="201" alt="image" src="https://github.com/user-attachments/assets/baaa78a3-6a28-421b-8251-a15901dc014c" />


**Question 8**
---
<img width="846" height="467" alt="image" src="https://github.com/user-attachments/assets/e35515e5-259b-4c68-b9f7-da8c5bdc2f76" />


```
ALTER TABLE Companies ADD COLUMN designation varchar(50);
ALTER TABLE Companies ADD COLUMN net_salary number;
ALTER TABLE Companies ADD COLUMN dob date;
```

**Output:**

<img width="1247" height="321" alt="image" src="https://github.com/user-attachments/assets/19267a9f-9794-410b-ba4a-ce83018e6b8d" />


**Question 9**
---
<img width="1258" height="197" alt="image" src="https://github.com/user-attachments/assets/850ca713-5c0c-4030-be38-5f3bc6e33044" />


```
CREATE TABLE jobs(
job_id INT,
job_title TEXT DEFAULT '',
min_salary INT DEFAULT 8000,
max_salary INT DEFAULT NULL);
```

**Output:**

<img width="1249" height="252" alt="image" src="https://github.com/user-attachments/assets/8f286c9b-b4e7-4e57-92d3-84311762dc3f" />


**Question 10**
---
<img width="1210" height="182" alt="image" src="https://github.com/user-attachments/assets/577afeaa-9dba-4a71-b970-6e973f6a840a" />


```
ALTER TABLE Student_details ADD COLUMN Email VARCHAR(50);
ALTER TABLE Student_details ADD COLUMN MARKS INT DEFAULT 0;
```

**Output:**


<img width="1246" height="183" alt="image" src="https://github.com/user-attachments/assets/f6a6db64-4e1b-469e-a595-b65ee8be29a7" />


## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
