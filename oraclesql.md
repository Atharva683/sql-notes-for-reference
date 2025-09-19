# Oracle SQL Functions: Detailed Examples

Here are practical examples for each of the Oracle SQL functions previously mentioned.

---

### 1. Basic Concepts & Single-Row Functions

#### a. Character Functions

| Function | Example | Result |
| :--- | :--- | :--- |
| `UPPER('learning sql')` | `SELECT UPPER('learning sql') FROM DUAL;` | `LEARNING SQL` |
| `LOWER('ORACLE DATABASE')` | `SELECT LOWER('ORACLE DATABASE') FROM DUAL;` | `oracle database` |
| `INITCAP('hello world')` | `SELECT INITCAP('hello world') FROM DUAL;` | `Hello World` |
| `SUBSTR('Oracle SQL', 8, 3)` | `SELECT SUBSTR('Oracle SQL', 8, 3) FROM DUAL;` | `SQL` |
| `INSTR('Corporate Floor', 'or')`| `SELECT INSTR('Corporate Floor', 'or') FROM DUAL;` | `2` |
| `LENGTH('Database')` | `SELECT LENGTH('Database') FROM DUAL;` | `8` |
| `LPAD('Page 1', 10, '.')` | `SELECT LPAD('Page 1', 10, '.') FROM DUAL;` | `....Page 1` |
| `RPAD('ID-45', 10, '0')` | `SELECT RPAD('ID-45', 10, '0') FROM DUAL;` | `ID-4500000` |
| `TRIM('  Hello  ')` | `SELECT TRIM('  Hello  ') FROM DUAL;` | `Hello` |
| `REPLACE('Good morning', 'morning', 'evening')` | `SELECT REPLACE('Good morning', 'morning', 'evening') FROM DUAL;` | `Good evening` |

#### b. Numeric Functions

| Function | Example | Result |
| :--- | :--- | :--- |
| `ROUND(45.923, 2)` | `SELECT ROUND(45.923, 2) FROM DUAL;` | `45.92` |
| `TRUNC(45.928, 2)` | `SELECT TRUNC(45.928, 2) FROM DUAL;` | `45.92` |
| `MOD(17, 5)` | `SELECT MOD(17, 5) FROM DUAL;` | `2` |
| `CEIL(29.1)` | `SELECT CEIL(29.1) FROM DUAL;` | `30` |
| `FLOOR(29.9)` | `SELECT FLOOR(29.9) FROM DUAL;` | `29` |

#### c. Date Functions

*(Assuming `SYSDATE` is '19-SEP-2025')*

| Function | Example | Result |
| :--- | :--- | :--- |
| `SYSDATE` | `SELECT SYSDATE FROM DUAL;` | `19-SEP-25` |
| `ADD_MONTHS(SYSDATE, 3)` | `SELECT ADD_MONTHS(SYSDATE, 3) FROM DUAL;` | `19-DEC-25` |
| `MONTHS_BETWEEN('19-DEC-25', '19-SEP-25')` | `SELECT MONTHS_BETWEEN('19-DEC-25', '19-SEP-25') FROM DUAL;` | `3` |
| `NEXT_DAY(SYSDATE, 'MONDAY')` | `SELECT NEXT_DAY(SYSDATE, 'MONDAY') FROM DUAL;` | `22-SEP-25` |
| `LAST_DAY(SYSDATE)` | `SELECT LAST_DAY(SYSDATE) FROM DUAL;` | `30-SEP-25` |
| `ROUND(SYSDATE, 'MONTH')` | `SELECT ROUND(TO_DATE('19-SEP-25'), 'MONTH') FROM DUAL;` | `01-OCT-25` |
| `TRUNC(SYSDATE, 'YEAR')` | `SELECT TRUNC(SYSDATE, 'YEAR') FROM DUAL;` | `01-JAN-25` |

#### d. Conversion Functions

| Function | Example | Result |
| :--- | :--- | :--- |
| `TO_CHAR(SYSDATE, 'Day, DD-Mon-YYYY')` | `SELECT TO_CHAR(SYSDATE, 'Day, DD-Mon-YYYY') FROM DUAL;` | `Friday   , 19-Sep-2025` |
| `TO_DATE('July 4, 2025', 'Month DD, YYYY')` | `SELECT TO_DATE('July 4, 2025', 'Month DD, YYYY') FROM DUAL;` | `04-JUL-25` |
| `TO_NUMBER('$1,250.75', '$9,999.99')` | `SELECT TO_NUMBER('$1,250.75', '$9,999.99') FROM DUAL;` | `1250.75` |

#### e. General/Conditional Functions

*(Assuming an `employees` table where `commission_pct` can be NULL)*

| Function | Example |
| :--- | :--- |
| `NVL(commission_pct, 0)` | `SELECT last_name, NVL(commission_pct, 0) FROM employees;` (Replaces NULL commission with 0) |
| `NVL2(commission_pct, 'Has Commission', 'No Commission')` | `SELECT last_name, NVL2(commission_pct, 'Has Commission', 'No Commission') FROM employees;` |
| `NULLIF(LENGTH(first_name), LENGTH(last_name))` | `SELECT NULLIF(LENGTH(first_name), LENGTH(last_name)) FROM employees;` (Returns NULL if first and last names have the same length) |
| `COALESCE(commission_pct, salary, 1000)` | `SELECT COALESCE(commission_pct, salary, 1000) FROM employees;` (Returns commission; if NULL, returns salary; if both are NULL, returns 1000) |
| `CASE` | `SELECT last_name, CASE WHEN salary > 10000 THEN 'High' ELSE 'Normal' END as salary_grade FROM employees;` |
| `DECODE` | `SELECT last_name, DECODE(job_id, 'IT_PROG', 'Programmer', 'SA_REP', 'Sales Rep', 'Other') FROM employees;` |

---

### 2. Aggregate (Group) Functions

**Scenario:** Find the number of employees, total salary, average salary, and the highest/lowest salary for each department that has more than 5 employees.

```sql
SELECT
    department_id,
    COUNT(*) AS number_of_employees,
    SUM(salary) AS total_salary,
    ROUND(AVG(salary), 2) AS average_salary,
    MAX(salary) AS highest_salary,
    MIN(salary) AS lowest_salary
FROM
    employees
GROUP BY
    department_id
HAVING
    COUNT(*) > 5
ORDER BY
    department_id;
```

---

### 3. Advanced Functions

#### a. Analytic Functions

**Scenario:** For each department, rank employees by salary and show the salary of the next lower-paid employee.

```sql
SELECT
    last_name,
    department_id,
    salary,
    -- Ranks employees within their department by salary
    RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) as salary_rank,
    -- Shows the salary of the previous employee in the ordered set
    LAG(salary, 1, 0) OVER (PARTITION BY department_id ORDER BY salary DESC) as previous_employee_salary,
    -- Shows the salary of the next employee in the ordered set
    LEAD(salary, 1, 0) OVER (PARTITION BY department_id ORDER BY salary DESC) as next_employee_salary
FROM
    employees
WHERE
    department_id IN (30, 60);
```

#### b. Hierarchical Queries

**Scenario:** Display the reporting structure starting from employee 'King'.

```sql
SELECT
    LEVEL,
    employee_id,
    LPAD(' ', 2 * (LEVEL - 1)) || last_name as employee_name,
    manager_id
FROM
    employees
START WITH
    last_name = 'King'
CONNECT BY
    PRIOR employee_id = manager_id;
```

#### c. PIVOT

**Scenario:** Count the number of employees for specific jobs ('IT_PROG', 'SA_REP') in each department.

```sql
SELECT * FROM (
    SELECT department_id, job_id
    FROM employees
)
PIVOT (
    COUNT(*)
    FOR job_id IN ('IT_PROG' AS "Programmers", 'SA_REP' AS "Sales_Reps")
)
ORDER BY department_id;
```

#### d. Regular Expressions

| Function | Example | Description |
| :--- | :--- | :--- |
| `REGEXP_LIKE` | `SELECT last_name FROM employees WHERE REGEXP_LIKE(last_name, '^S[a-z]*n$');` | Finds last names that start with 'S' and end with 'n'. |
| `REGEXP_REPLACE`| `SELECT REGEXP_REPLACE('123-456-7890', '(\d{3})-(\d{3})-(\d{4})', '(\1) \2-\3') FROM DUAL;` | Reformats a phone number. Result: `(123) 456-7890`. |
| `REGEXP_INSTR` | `SELECT REGEXP_INSTR('one two three', '\w+$') FROM DUAL;` | Finds the starting position of the last word. Result: `9`. |
| `REGEXP_SUBSTR`| `SELECT REGEXP_SUBSTR('user@example.com', '@[a-zA-Z0-9.-]+') FROM DUAL;` | Extracts the domain name from an email. Result: `@example.com`. |

---

### 4. DML and TCL

| Type | Example |
| :--- | :--- |
| `INSERT` | `INSERT INTO departments (department_id, department_name) VALUES (280, 'Public Relations');` |
| `UPDATE` | `UPDATE employees SET salary = salary * 1.05 WHERE job_id = 'IT_PROG';` |
| `DELETE` | `DELETE FROM employees WHERE employee_id = 206;` |
| `MERGE` | `MERGE INTO employees_copy c USING employees e ON (c.employee_id = e.employee_id) WHEN MATCHED THEN UPDATE SET c.salary = e.salary WHEN NOT MATCHED THEN INSERT VALUES (e.employee_id, e.first_name, ...);` |
| `COMMIT` | `COMMIT;` (Saves all changes made in the transaction to the database) |
| `ROLLBACK`| `ROLLBACK;` (Discards all changes made in the transaction) |
