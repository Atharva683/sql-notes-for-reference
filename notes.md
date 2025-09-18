# SQL, PL/SQL, and T-SQL Notes

---

## 1. SQL (Structured Query Language)

### A. Basics

#### 1. SELECT Statement
Retrieves data from a database.
```sql
SELECT column1, column2 FROM table_name;
```
- `SELECT` specifies the columns to retrieve.
- `FROM` specifies the table.

#### 2. WHERE Clause
Filters rows based on a condition.
```sql
SELECT * FROM employees WHERE department_id = 10;
```
- `*` selects all columns.
- `WHERE` filters rows where `department_id` is 10.

#### 3. ORDER BY Clause
Sorts the result set.
```sql
SELECT name, salary FROM employees ORDER BY salary DESC;
```
- `ORDER BY` sorts by `salary` in descending order.

#### 4. GROUP BY and HAVING
Groups rows and filters groups.
```sql
SELECT department_id, COUNT(*) AS emp_count
FROM employees
GROUP BY department_id
HAVING COUNT(*) > 5;
```
- `GROUP BY` groups rows by `department_id`.
- `COUNT(*)` counts rows in each group.
- `HAVING` filters groups (like `WHERE` but for groups).

#### 5. JOINs
Combines rows from two or more tables.
```sql
SELECT e.name, d.department_name
FROM employees e
JOIN departments d ON e.department_id = d.department_id;
```
- `JOIN` combines rows where the condition matches.
- `e` and `d` are table aliases.

##### Types of JOINs
- **INNER JOIN**: Only matching rows.
- **LEFT JOIN**: All rows from left table, matched rows from right.
- **RIGHT JOIN**: All rows from right table, matched rows from left.
- **FULL OUTER JOIN**: All rows from both tables.

---

### B. Intermediate SQL

#### 1. Subqueries
A query inside another query.
```sql
SELECT name FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
- The subquery calculates the average salary.
- The outer query selects employees with salary above average.

#### 2. UNION and UNION ALL
Combines results from multiple queries.
```sql
SELECT name FROM employees
UNION
SELECT name FROM customers;
```
- `UNION` removes duplicates.
- `UNION ALL` keeps duplicates.

#### 3. CASE Statement
Conditional logic in queries.
```sql
SELECT name,
  CASE
    WHEN salary > 5000 THEN 'High'
    ELSE 'Low'
  END AS salary_grade
FROM employees;
```
- `CASE` checks conditions and returns values accordingly.

---

### C. Advanced SQL

#### 1. Window Functions
Perform calculations across a set of rows related to the current row.
```sql
SELECT name, salary,
  RANK() OVER (ORDER BY salary DESC) AS salary_rank
FROM employees;
```
- `RANK()` assigns a rank based on salary.
- `OVER` defines the window (set of rows).

##### Common Window Functions
- `ROW_NUMBER()`: Unique row number per row.
- `RANK()`: Rank with gaps for ties.
- `DENSE_RANK()`: Rank without gaps.
- `SUM() OVER()`: Running total.
- `AVG() OVER()`: Running average.

#### 2. Common Table Expressions (CTE)
Temporary result set for use within a query.
```sql
WITH dept_count AS (
  SELECT department_id, COUNT(*) AS emp_count
  FROM employees
  GROUP BY department_id
)
SELECT * FROM dept_count WHERE emp_count > 5;
```
- `WITH` defines the CTE.
- The main query uses the CTE as a table.

#### 3. Recursive CTE
Used for hierarchical or recursive data.
```sql
WITH RECURSIVE nums AS (
  SELECT 1 AS n
  UNION ALL
  SELECT n + 1 FROM nums WHERE n < 5
)
SELECT * FROM nums;
```
- The CTE calls itself to generate numbers 1 to 5.

#### 4. Pivoting Data
Transforms rows into columns.
```sql
SELECT * FROM (
  SELECT department_id, job_id, salary FROM employees
)
PIVOT (
  SUM(salary) FOR job_id IN ('IT_PROG', 'SA_REP')
);
```
- `PIVOT` aggregates data and turns unique values into columns.

---

## 2. PL/SQL (Oracle Procedural Language SQL)

PL/SQL is Oracle’s procedural extension to SQL, allowing variables, loops, and logic.

### A. PL/SQL Block Structure
```sql
DECLARE
  v_salary NUMBER;
BEGIN
  SELECT salary INTO v_salary FROM employees WHERE employee_id = 100;
  DBMS_OUTPUT.PUT_LINE('Salary: ' || v_salary);
END;
```
- `DECLARE`: Declare variables.
- `BEGIN ... END`: Main code block.
- `DBMS_OUTPUT.PUT_LINE`: Prints output.

### B. Procedures
Reusable code blocks for actions.
```sql
CREATE OR REPLACE PROCEDURE raise_salary(emp_id NUMBER, amount NUMBER) AS
BEGIN
  UPDATE employees SET salary = salary + amount WHERE employee_id = emp_id;
END;
```
- `PROCEDURE` defines a named block.
- Parameters are inputs.

### C. Functions
Return a value.
```sql
CREATE OR REPLACE FUNCTION get_salary(emp_id NUMBER) RETURN NUMBER IS
  v_salary NUMBER;
BEGIN
  SELECT salary INTO v_salary FROM employees WHERE employee_id = emp_id;
  RETURN v_salary;
END;
```
- `FUNCTION` returns a value.

### D. Triggers
Code that runs automatically on data changes.
```sql
CREATE OR REPLACE TRIGGER trg_audit_salary
AFTER UPDATE OF salary ON employees
FOR EACH ROW
BEGIN
  INSERT INTO audit_table(emp_id, old_salary, new_salary)
  VALUES (:OLD.employee_id, :OLD.salary, :NEW.salary);
END;
```
- `TRIGGER` runs after salary updates.
- `:OLD` and `:NEW` refer to old and new values.

---

## 3. T-SQL (Transact-SQL, Microsoft SQL Server)

T-SQL is Microsoft’s extension to SQL, adding procedural programming.

### A. Variables
```sql
DECLARE @salary INT;
SET @salary = 5000;
```
- `DECLARE` creates a variable.
- `SET` assigns a value.

### B. IF...ELSE
Conditional logic.
```sql
IF @salary > 4000
  PRINT 'High Salary';
ELSE
  PRINT 'Low Salary';
```
- Executes code based on conditions.

### C. Stored Procedures
Reusable code blocks.
```sql
CREATE PROCEDURE GetEmployeeSalary @emp_id INT
AS
BEGIN
  SELECT salary FROM employees WHERE employee_id = @emp_id;
END;
```
- `PROCEDURE` defines a named block.

### D. Functions
Return a value.
```sql
CREATE FUNCTION dbo.GetDepartmentName(@dept_id INT)
RETURNS VARCHAR(50)
AS
BEGIN
  DECLARE @dept_name VARCHAR(50);
  SELECT @dept_name = department_name FROM departments WHERE department_id = @dept_id;
  RETURN @dept_name;
END;
```
- `FUNCTION` returns a value.

### E. TRY...CATCH
Error handling.
```sql
BEGIN TRY
  -- code that might fail
END TRY
BEGIN CATCH
  -- error handling
END CATCH
```
- Handles errors gracefully.

### F. Window Functions
Same as standard SQL.
```sql
SELECT name, salary,
  ROW_NUMBER() OVER (ORDER BY salary DESC) AS row_num
FROM employees;
```

### G. CTEs
Temporary result sets.
```sql
WITH DeptCTE AS (
  SELECT department_id, COUNT(*) AS emp_count
  FROM employees
  GROUP BY department_id
)
SELECT * FROM DeptCTE WHERE emp_count > 5;
```

---

## Summary Table

| Feature         | SQL | PL/SQL | T-SQL |
|-----------------|-----|--------|-------|
| Variables       | No  | Yes    | Yes   |
| Procedures      | No  | Yes    | Yes   |
| Functions       | No  | Yes    | Yes   |
| Triggers        | No  | Yes    | Yes   |
| Error Handling  | No  | Yes    | Yes   |
| Window Funcs    | Yes | No     | Yes   |
| CTEs            | Yes | No     | Yes   |

---

**If you want more details or examples on any specific topic, let
