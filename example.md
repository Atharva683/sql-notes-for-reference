# Detailed SQL, PL/SQL, and T-SQL Examples

---

## 1. SQL (Oracle Live SQL)

### A. Basics

#### 1. SELECT Statement

**Standalone:**
```sql
SELECT first_name, last_name FROM employees;
```
*Retrieves the first and last names of all employees.*

**Combined (with WHERE and ORDER BY):**
```sql
SELECT first_name, last_name
FROM employees
WHERE department_id = 10
ORDER BY last_name ASC;
```
*Retrieves and sorts employees in department 10 by last name.*

---

#### 2. WHERE Clause

**Standalone:**
```sql
SELECT * FROM employees WHERE salary > 5000;
```
*Finds all employees with a salary greater than 5000.*

**Combined (with AND/OR):**
```sql
SELECT * FROM employees
WHERE salary > 5000 AND department_id = 20;
```
*Finds employees with salary > 5000 in department 20.*

---

#### 3. ORDER BY

**Standalone:**
```sql
SELECT first_name, salary FROM employees ORDER BY salary DESC;
```
*Lists employees by salary, highest first.*

**Combined (with LIMIT):**
```sql
SELECT first_name, salary FROM employees
ORDER BY salary DESC
FETCH FIRST 5 ROWS ONLY;
```
*Top 5 highest-paid employees.*

---

#### 4. GROUP BY and HAVING

**Standalone:**
```sql
SELECT department_id, COUNT(*) AS emp_count
FROM employees
GROUP BY department_id;
```
*Counts employees in each department.*

**Combined (with HAVING):**
```sql
SELECT department_id, COUNT(*) AS emp_count
FROM employees
GROUP BY department_id
HAVING COUNT(*) > 5;
```
*Departments with more than 5 employees.*

---

#### 5. JOINs

**Standalone (INNER JOIN):**
```sql
SELECT e.first_name, d.department_name
FROM employees e
INNER JOIN departments d ON e.department_id = d.department_id;
```
*Shows each employee and their department name.*

**Combined (LEFT JOIN with WHERE):**
```sql
SELECT e.first_name, d.department_name
FROM employees e
LEFT JOIN departments d ON e.department_id = d.department_id
WHERE d.department_name IS NULL;
```
*Employees not assigned to any department.*

---

### B. Intermediate SQL

#### 1. Subqueries

**Standalone:**
```sql
SELECT first_name FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
*Employees earning above average salary.*

**Combined (with JOIN):**
```sql
SELECT e.first_name, d.department_name
FROM employees e
JOIN departments d ON e.department_id = d.department_id
WHERE e.salary > (SELECT AVG(salary) FROM employees);
```
*Above-average earners with department names.*

---

#### 2. UNION and UNION ALL

**Standalone:**
```sql
SELECT first_name FROM employees
UNION
SELECT first_name FROM customers;
```
*All unique first names from employees and customers.*

**Combined (with WHERE):**
```sql
SELECT first_name FROM employees WHERE department_id = 10
UNION ALL
SELECT first_name FROM customers WHERE city = 'London';
```
*All first names from department 10 and London customers (duplicates allowed).*

---

#### 3. CASE Statement

**Standalone:**
```sql
SELECT first_name,
  CASE
    WHEN salary > 5000 THEN 'High'
    ELSE 'Low'
  END AS salary_grade
FROM employees;
```
*Labels each employee’s salary as High or Low.*

**Combined (with GROUP BY):**
```sql
SELECT
  CASE
    WHEN salary > 5000 THEN 'High'
    ELSE 'Low'
  END AS salary_grade,
  COUNT(*) AS count
FROM employees
GROUP BY
  CASE
    WHEN salary > 5000 THEN 'High'
    ELSE 'Low'
  END;
```
*Counts of High and Low salary employees.*

---

### C. Advanced SQL

#### 1. Window Functions

**Standalone:**
```sql
SELECT first_name, salary,
  RANK() OVER (ORDER BY salary DESC) AS salary_rank
FROM employees;
```
*Ranks employees by salary.*

**Combined (with PARTITION BY):**
```sql
SELECT first_name, department_id, salary,
  RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) AS dept_salary_rank
FROM employees;
```
*Ranks employees by salary within each department.*

---

#### 2. Common Table Expressions (CTE)

**Standalone:**
```sql
WITH dept_count AS (
  SELECT department_id, COUNT(*) AS emp_count
  FROM employees
  GROUP BY department_id
)
SELECT * FROM dept_count;
```
*Temporary table of employee counts per department.*

**Combined (with JOIN):**
```sql
WITH dept_count AS (
  SELECT department_id, COUNT(*) AS emp_count
  FROM employees
  GROUP BY department_id
)
SELECT d.department_name, dc.emp_count
FROM departments d
JOIN dept_count dc ON d.department_id = dc.department_id;
```
*Department names with employee counts.*

---

#### 3. Recursive CTE

**Standalone:**
```sql
WITH RECURSIVE nums AS (
  SELECT 1 AS n FROM dual
  UNION ALL
  SELECT n + 1 FROM nums WHERE n < 5
)
SELECT * FROM nums;
```
*Generates numbers 1 to 5.*

**Combined (hierarchical data):**
```sql
WITH RECURSIVE emp_hierarchy AS (
  SELECT employee_id, manager_id, first_name, 1 AS level
  FROM employees
  WHERE manager_id IS NULL
  UNION ALL
  SELECT e.employee_id, e.manager_id, e.first_name, eh.level + 1
  FROM employees e
  JOIN emp_hierarchy eh ON e.manager_id = eh.employee_id
)
SELECT * FROM emp_hierarchy;
```
*Shows employee hierarchy levels.*

---

#### 4. Pivoting Data

**Standalone:**
```sql
SELECT * FROM (
  SELECT department_id, job_id, salary FROM employees
)
PIVOT (
  SUM(salary) FOR job_id IN ('IT_PROG', 'SA_REP')
);
```
*Shows total salary for each job in each department.*

**Combined (with WHERE):**
```sql
SELECT * FROM (
  SELECT department_id, job_id, salary FROM employees WHERE department_id = 10
)
PIVOT (
  SUM(salary) FOR job_id IN ('IT_PROG', 'SA_REP')
);
```
*Pivot for department 10 only.*

---

## 2. PL/SQL (Oracle)

### A. PL/SQL Block Structure

**Standalone:**
```sql
DECLARE
  v_salary NUMBER;
BEGIN
  SELECT salary INTO v_salary FROM employees WHERE employee_id = 100;
  DBMS_OUTPUT.PUT_LINE('Salary: ' || v_salary);
END;
```
*Fetches and prints salary for employee 100.*

**Combined (with IF):**
```sql
DECLARE
  v_salary NUMBER;
BEGIN
  SELECT salary INTO v_salary FROM employees WHERE employee_id = 100;
  IF v_salary > 5000 THEN
    DBMS_OUTPUT.PUT_LINE('High salary');
  ELSE
    DBMS_OUTPUT.PUT_LINE('Low salary');
  END IF;
END;
```
*Prints if salary is high or low.*

---

### B. Procedures

**Standalone:**
```sql
CREATE OR REPLACE PROCEDURE raise_salary(emp_id NUMBER, amount NUMBER) AS
BEGIN
  UPDATE employees SET salary = salary + amount WHERE employee_id = emp_id;
END;
```
*Procedure to raise salary.*

**Combined (with exception handling):**
```sql
CREATE OR REPLACE PROCEDURE safe_raise_salary(emp_id NUMBER, amount NUMBER) AS
BEGIN
  UPDATE employees SET salary = salary + amount WHERE employee_id = emp_id;
  IF SQL%ROWCOUNT = 0 THEN
    DBMS_OUTPUT.PUT_LINE('No employee found.');
  END IF;
EXCEPTION
  WHEN OTHERS THEN
    DBMS_OUTPUT.PUT_LINE('Error occurred.');
END;
```
*Handles errors and missing employees.*

---

### C. Functions

**Standalone:**
```sql
CREATE OR REPLACE FUNCTION get_salary(emp_id NUMBER) RETURN NUMBER IS
  v_salary NUMBER;
BEGIN
  SELECT salary INTO v_salary FROM employees WHERE employee_id = emp_id;
  RETURN v_salary;
END;
```
*Returns salary for an employee.*

**Combined (used in SELECT):**
```sql
SELECT first_name, get_salary(employee_id) AS salary
FROM employees;
```
*Uses function in a query.*

---

### D. Triggers

**Standalone:**
```sql
CREATE OR REPLACE TRIGGER trg_audit_salary
AFTER UPDATE OF salary ON employees
FOR EACH ROW
BEGIN
  INSERT INTO audit_table(emp_id, old_salary, new_salary)
  VALUES (:OLD.employee_id, :OLD.salary, :NEW.salary);
