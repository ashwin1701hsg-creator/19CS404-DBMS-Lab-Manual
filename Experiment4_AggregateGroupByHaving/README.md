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
<img width="1372" height="751" alt="image" src="https://github.com/user-attachments/assets/b561fe06-f209-4a82-a601-554d8619e2b4" />


**Output:**

<img width="950" height="686" alt="image" src="https://github.com/user-attachments/assets/5b616597-a2b2-404a-8baa-00269b7cd9b4" />

**Question 2**
<img width="1100" height="606" alt="image" src="https://github.com/user-attachments/assets/cbfa999e-c0f8-4aa9-bbe3-ac39985fc6d8" />


**Output:**

<img width="647" height="640" alt="image" src="https://github.com/user-attachments/assets/3caa9ff9-f01f-482f-a2dd-925d2a558ecb" />

**Question 3**
<img width="1232" height="655" alt="image" src="https://github.com/user-attachments/assets/02024739-db2a-456c-b639-ab64cf47253d" />


**Output:**

<img width="802" height="430" alt="image" src="https://github.com/user-attachments/assets/a2c3eade-af33-488b-9131-ad9d20891974" />

**Question 4**
<img width="980" height="587" alt="image" src="https://github.com/user-attachments/assets/84a341b3-91da-4326-b351-3499268140b9" />


**Output:**

<img width="451" height="347" alt="image" src="https://github.com/user-attachments/assets/75bca24f-f6e4-4599-98fe-2e0ff75e45ba" />

**Question 5**
<img width="937" height="557" alt="image" src="https://github.com/user-attachments/assets/9cfaa151-3c90-422a-8ec6-1a6b205cf230" />


**Output:**

<img width="587" height="360" alt="image" src="https://github.com/user-attachments/assets/96be2903-c480-4ef3-8f43-d231babdfd9c" />

**Question 6**
<img width="880" height="550" alt="image" src="https://github.com/user-attachments/assets/730f6cee-5cda-483d-a2e2-282bb639ba87" />


**Output:**

<img width="456" height="357" alt="image" src="https://github.com/user-attachments/assets/30778a43-e03a-4408-ab4d-9e98b6a2eb16" />

**Question 7**
<img width="855" height="562" alt="image" src="https://github.com/user-attachments/assets/640eda21-4f97-45c6-9958-1192a108e6a3" />


**Output:**

<img width="421" height="355" alt="image" src="https://github.com/user-attachments/assets/fe58db4a-df34-42ab-aa14-b42c7e1f7665" />

**Question 8**
<img width="1395" height="597" alt="image" src="https://github.com/user-attachments/assets/41ecab3d-d587-43fa-83d3-da554ad432eb" />

**Output:**

<img width="672" height="411" alt="image" src="https://github.com/user-attachments/assets/bea263ca-1a4c-4c53-8094-1a6d729f2de2" />

**Question 9**
<img width="1397" height="622" alt="image" src="https://github.com/user-attachments/assets/d15fa2e5-b2a8-4026-9b7b-cd0b0991ebed" />


**Output:**

<img width="647" height="482" alt="image" src="https://github.com/user-attachments/assets/820ad3e4-bcb3-4a67-b372-fc147bc38e8f" />

**Question 10**
<img width="1007" height="632" alt="image" src="https://github.com/user-attachments/assets/6b08698d-239a-40ae-b0ce-669795cad4c3" />


**Output:**

<img width="730" height="397" alt="image" src="https://github.com/user-attachments/assets/c8ad1fb5-e5ec-4bda-bf4e-76a9a24745c7" />


## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
