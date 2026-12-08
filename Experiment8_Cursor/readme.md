# **EXPERIMENT 8: PL/SQL CURSOR PROGRAMS**

## **AIM**

To write and execute PL/SQL programs using cursors and exception handling to manage runtime errors effectively and display appropriate messages.

## **THEORY**

In PL/SQL, cursors are used to handle query result sets row by row.

There are two types of cursors:

1. **Implicit Cursor:** Automatically created by PL/SQL for single-row queries and DML statements.
2. **Explicit Cursor:** Declared and controlled by the programmer to process multiple rows.

### **Types of Explicit Cursors**

1. **Simple Cursor:** Used to retrieve multiple rows from a table one by one.
2. **Parameterized Cursor:** Accepts parameters to filter records dynamically.
3. **Cursor FOR Loop:** Automatically opens, fetches, and closes the cursor.
4. **%ROWTYPE Cursor:** Fetches an entire row into a record variable.
5. **Cursor with FOR UPDATE:** Locks selected rows and allows updating them.

### **Syntax of PL/SQL Block**

```
DECLARE
   -- Declaration section
BEGIN
   -- Executable statements
EXCEPTION
   -- Exception handling
END;
/
```

### **Basic Components of PL/SQL Block**

- **DECLARE:** Used to declare variables and cursors.
- **BEGIN:** Contains executable statements.
- **EXCEPTION:** Handles runtime errors.
- **END:** Marks the end of the PL/SQL block.

### **Exception Handling**

Exception handling is used to manage runtime errors in PL/SQL programs.

Types of exceptions:

1. **Predefined Exceptions:** Automatically raised by PL/SQL.
   - NO_DATA_FOUND
   - TOO_MANY_ROWS
   - ZERO_DIVIDE
2. **User-defined Exceptions:** Created by the programmer.
3. **WHEN OTHERS:** Handles all other unexpected errors.

**Syntax:**

```
BEGIN
   -- Statements
EXCEPTION
   WHEN NO_DATA_FOUND THEN
      DBMS_OUTPUT.PUT_LINE('No data found');

   WHEN OTHERS THEN
      DBMS_OUTPUT.PUT_LINE('Error occurred');
END;
/
```

## **QUESTION 1: SIMPLE CURSOR WITH EXCEPTION HANDLING**

**Program:**

```
CREATE TABLE employees (
    emp_id NUMBER PRIMARY KEY,
    emp_name VARCHAR2(30),
    designation VARCHAR2(30)
);

INSERT INTO employees VALUES (101, 'Ashwin', 'Developer');
INSERT INTO employees VALUES (102, 'Arun', 'Tester');
INSERT INTO employees VALUES (103, 'Kumar', 'Manager');

DECLARE
    CURSOR emp_cur IS
        SELECT emp_name, designation FROM employees;

    v_name employees.emp_name%TYPE;
    v_designation employees.designation%TYPE;
BEGIN
    OPEN emp_cur;

    LOOP
        FETCH emp_cur INTO v_name, v_designation;
        EXIT WHEN emp_cur%NOTFOUND;

        DBMS_OUTPUT.PUT_LINE(
            'Name: ' || v_name ||
            ' Designation: ' || v_designation
        );
    END LOOP;

    CLOSE emp_cur;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('No data found');

    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/
```

**Output:**

```
Name: Ashwin Designation: Developer
Name: Arun Designation: Tester
Name: Kumar Designation: Manager

PL/SQL procedure successfully completed.
```

## **QUESTION 2: PARAMETERIZED CURSOR WITH EXCEPTION HANDLING**

**Program:**

```
ALTER TABLE employees ADD salary NUMBER;

UPDATE employees SET salary = 30000 WHERE emp_id = 101;
UPDATE employees SET salary = 40000 WHERE emp_id = 102;
UPDATE employees SET salary = 50000 WHERE emp_id = 103;

DECLARE
    CURSOR emp_cur(low_sal NUMBER, high_sal NUMBER) IS
        SELECT emp_name, salary
        FROM employees
        WHERE salary BETWEEN low_sal AND high_sal;

    v_name employees.emp_name%TYPE;
    v_salary employees.salary%TYPE;
    v_count NUMBER := 0;
BEGIN
    OPEN emp_cur(30000, 45000);

    LOOP
        FETCH emp_cur INTO v_name, v_salary;
        EXIT WHEN emp_cur%NOTFOUND;

        v_count := v_count + 1;

        DBMS_OUTPUT.PUT_LINE(
            'Name: ' || v_name ||
            ' Salary: ' || v_salary
        );
    END LOOP;

    CLOSE emp_cur;

    IF v_count = 0 THEN
        DBMS_OUTPUT.PUT_LINE('No employees found in this salary range');
    END IF;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('No data found');

    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/
```

**Output:**

```
Name: Ashwin Salary: 30000
Name: Arun Salary: 40000

PL/SQL procedure successfully completed.
```

## **QUESTION 3: CURSOR FOR LOOP WITH EXCEPTION HANDLING**

**Program:**

```
ALTER TABLE employees ADD dept_no NUMBER;

UPDATE employees SET dept_no = 10 WHERE emp_id = 101;
UPDATE employees SET dept_no = 20 WHERE emp_id = 102;
UPDATE employees SET dept_no = 30 WHERE emp_id = 103;

DECLARE
    v_count NUMBER := 0;
BEGIN
    FOR emp IN (SELECT emp_name, dept_no FROM employees)
    LOOP
        v_count := v_count + 1;

        DBMS_OUTPUT.PUT_LINE(
            'Name: ' || emp.emp_name ||
            ' Department: ' || emp.dept_no
        );
    END LOOP;

    IF v_count = 0 THEN
        DBMS_OUTPUT.PUT_LINE('No employees found');
    END IF;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('No data found');

    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/
```

**Output:**

```
Name: Ashwin Department: 10
Name: Arun Department: 20
Name: Kumar Department: 30

PL/SQL procedure successfully completed.
```

## **QUESTION 4: CURSOR WITH %ROWTYPE AND EXCEPTION HANDLING**

**Program:**

```
DECLARE
    CURSOR emp_cur IS
        SELECT emp_id, emp_name, designation, salary
        FROM employees;

    v_emp employees%ROWTYPE;
    v_count NUMBER := 0;
BEGIN
    OPEN emp_cur;

    LOOP
        FETCH emp_cur INTO v_emp.emp_id,
                           v_emp.emp_name,
                           v_emp.designation,
                           v_emp.salary;

        EXIT WHEN emp_cur%NOTFOUND;

        v_count := v_count + 1;

        DBMS_OUTPUT.PUT_LINE(
            'ID: ' || v_emp.emp_id ||
            ' Name: ' || v_emp.emp_name ||
            ' Designation: ' || v_emp.designation ||
            ' Salary: ' || v_emp.salary
        );
    END LOOP;

    CLOSE emp_cur;

    IF v_count = 0 THEN
        DBMS_OUTPUT.PUT_LINE('No employees found');
    END IF;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('No data found');

    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/
```

**Output:**

```
ID: 101 Name: Ashwin Designation: Developer Salary: 30000
ID: 102 Name: Arun Designation: Tester Salary: 40000
ID: 103 Name: Kumar Designation: Manager Salary: 50000

PL/SQL procedure successfully completed.
```

## **QUESTION 5: CURSOR WITH FOR UPDATE CLAUSE AND EXCEPTION HANDLING**

**Program:**

```
DECLARE
    CURSOR emp_cur IS
        SELECT emp_id, emp_name, salary
        FROM employees
        WHERE dept_no = 10
        FOR UPDATE;

    v_count NUMBER := 0;
BEGIN
    FOR emp IN emp_cur
    LOOP
        UPDATE employees
        SET salary = salary + 5000
        WHERE CURRENT OF emp_cur;

        v_count := v_count + 1;

        DBMS_OUTPUT.PUT_LINE(
            'Updated Employee: ' || emp.emp_name
        );
    END LOOP;

    IF v_count = 0 THEN
        DBMS_OUTPUT.PUT_LINE('No employees found in this department');
    ELSE
        DBMS_OUTPUT.PUT_LINE('Salary updated successfully');
    END IF;

    COMMIT;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('No data found');

    WHEN OTHERS THEN
        ROLLBACK;
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/
```

**Output:**

```
Updated Employee: Ashwin
Salary updated successfully

PL/SQL procedure successfully completed.
```

## **RESULT**

Thus, the PL/SQL cursor programs were successfully executed using Simple Cursor, Parameterized Cursor, Cursor FOR Loop, %ROWTYPE Cursor, and Cursor with FOR UPDATE. Exception handling was implemented to manage runtime errors and display appropriate messages.
