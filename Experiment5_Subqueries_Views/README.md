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
<img width="1362" height="572" alt="image" src="https://github.com/user-attachments/assets/7a6583c8-7911-4b6d-ae55-891706611d3b" />

**Output:**

<img width="566" height="385" alt="image" src="https://github.com/user-attachments/assets/bcb3bea6-a40c-4595-b3a8-26fca08c74d7" />

**Question 2**
<img width="1096" height="742" alt="image" src="https://github.com/user-attachments/assets/899111f6-4db4-4568-a355-07b3472d8695" />


**Output:**

<img width="427" height="412" alt="image" src="https://github.com/user-attachments/assets/5afd25d7-ee87-4451-97f5-17dafcc1ec47" />

**Question 3**
<img width="1417" height="802" alt="image" src="https://github.com/user-attachments/assets/f1561994-2df3-4b72-b3fb-50574bfa104f" />


**Output:**

<img width="1276" height="482" alt="image" src="https://github.com/user-attachments/assets/79a21575-fddf-42ea-a129-4c1fbe6fa991" />

**Question 4**
<img width="1142" height="730" alt="image" src="https://github.com/user-attachments/assets/2d6e0377-d24b-4c5e-930a-5e3b284a2ad3" />


**Output:**

<img width="620" height="482" alt="image" src="https://github.com/user-attachments/assets/312ef375-a5f4-40dc-be42-cbacdcaa68f4" />

**Question 5**
<img width="1422" height="841" alt="image" src="https://github.com/user-attachments/assets/11d60aa6-ab22-4a8f-8e62-d0f6a2900906" />


**Output:**

<img width="1095" height="487" alt="image" src="https://github.com/user-attachments/assets/a98fe45e-0f75-4ee9-92f5-7cc28a291fc0" />

**Question 6**
<img width="1067" height="597" alt="image" src="https://github.com/user-attachments/assets/e58bfb04-6199-4204-befc-b0ba66866e44" />


**Output:**

<img width="907" height="397" alt="image" src="https://github.com/user-attachments/assets/3064399d-fcb9-4de9-adc4-18c257648602" />

**Question 7**
<img width="1422" height="707" alt="image" src="https://github.com/user-attachments/assets/00339d2d-f222-4b8b-a9a4-05833bb678c4" />

**Output:**

<img width="1155" height="451" alt="image" src="https://github.com/user-attachments/assets/6e985f5e-be52-41ba-85c2-6ac35718f453" />

**Question 8**
<img width="1016" height="532" alt="image" src="https://github.com/user-attachments/assets/340a63dd-c283-4c24-bb2e-04894d2b2cc2" />


**Output:**

<img width="932" height="407" alt="image" src="https://github.com/user-attachments/assets/ee5f4111-e574-42d8-a9aa-66164c196243" />

**Question 9**
<img width="1172" height="795" alt="image" src="https://github.com/user-attachments/assets/2ef0c791-d983-48c7-8913-8d85cea88e01" />


**Output:**

<img width="575" height="471" alt="image" src="https://github.com/user-attachments/assets/ee80d5eb-4397-4213-98ec-087730725bc0" />

**Question 10**
<img width="1365" height="846" alt="image" src="https://github.com/user-attachments/assets/e466218e-b7ee-43af-aad0-232047435686" />


**Output:**

<img width="1227" height="432" alt="image" src="https://github.com/user-attachments/assets/041dd095-c55e-46d0-bc8a-4552ac7bb5d4" />


## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
