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
<img width="1260" height="407" alt="image" src="https://github.com/user-attachments/assets/be8ff7c1-fc0e-4474-b3f1-28448b2a37a6" />


**Output:**

<img width="1167" height="267" alt="image" src="https://github.com/user-attachments/assets/58c79eb8-3f18-48fd-9da4-c0e00015ec83" />


**Question 2**
<img width="1052" height="566" alt="image" src="https://github.com/user-attachments/assets/36ee9648-c6e4-4244-a0d5-64a1b758c0fe" />

**Output:**

<img width="1165" height="395" alt="image" src="https://github.com/user-attachments/assets/43baf6cd-7baa-4cb9-bcc0-cbd0812aeff2" />


**Question 3**
<img width="1172" height="617" alt="image" src="https://github.com/user-attachments/assets/7a03c5cd-7f1c-4cb8-a787-74ed7e29c879" />


**Output:**

<img width="1245" height="485" alt="image" src="https://github.com/user-attachments/assets/e9081357-31b8-4561-9cce-0b34b59af394" />


**Question 4**
<img width="1382" height="707" alt="image" src="https://github.com/user-attachments/assets/fc2dee85-c473-4ee4-b8ec-89f64f2cea19" />


**Output:**

<img width="1277" height="345" alt="image" src="https://github.com/user-attachments/assets/70e23685-30a6-464c-b9b7-d2dbb5ff537f" />


**Question 5**
<img width="1415" height="636" alt="image" src="https://github.com/user-attachments/assets/ee77c091-ff0a-4087-8bf0-466f3bac1466" />


**Output:**

<img width="1287" height="352" alt="image" src="https://github.com/user-attachments/assets/5b11e578-b4c1-4f31-a7e9-1f0f829a1674" />


**Question 6**
<img width="887" height="525" alt="image" src="https://github.com/user-attachments/assets/d8ca46b7-220f-43f6-b91a-df916dc6fa6a" />


**Output:**

<img width="1282" height="330" alt="image" src="https://github.com/user-attachments/assets/505b2ef3-dabb-4641-9afc-1805c48d804c" />


**Question 7**
<img width="1112" height="665" alt="image" src="https://github.com/user-attachments/assets/2cf997a2-b684-4bb2-bc19-817d29362972" />


**Output:**

<img width="1282" height="411" alt="image" src="https://github.com/user-attachments/assets/c037ac9c-d4e6-4ae1-acdb-56439b2bf521" />

**Question 8**
<img width="1091" height="600" alt="image" src="https://github.com/user-attachments/assets/823062e8-b056-4e19-8866-1537ad3ed50b" />


**Output:**

<img width="1292" height="462" alt="image" src="https://github.com/user-attachments/assets/18c2b826-b315-4c89-9c7b-4bbe8dbea2a9" />

**Question 9**
<img width="1365" height="537" alt="image" src="https://github.com/user-attachments/assets/5bbd8610-2359-4bf3-8691-ac94509fd217" />


**Output:**

<img width="1280" height="305" alt="image" src="https://github.com/user-attachments/assets/b83c91ed-8834-4e5d-8b8c-7038d4940f25" />

**Question 10**
<img width="1037" height="555" alt="image" src="https://github.com/user-attachments/assets/745a848d-1352-457d-b87c-d204498a00dd" />


**Output:**

<img width="1262" height="337" alt="image" src="https://github.com/user-attachments/assets/05d66330-b7f9-403f-9c06-8acc55898aa4" />


## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
