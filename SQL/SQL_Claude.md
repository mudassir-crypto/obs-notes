
---

tags:

- sql
- database
- postgres
- dbms
- notes aliases:
- SQL Notes
- Database Notes

---

# SQL & Databases: Complete Notes

> [!abstract] What's inside Database fundamentals → **Database Design** (ER model, keys, normalization) → SQL (queries, joins, window functions, views, indexes, subqueries) → **Database Management** (transactions, ACID, security, roles, backups).

## 📑 Contents

1. [[#1. Database Fundamentals]]
2. [[#2. Database Design]]
3. [[#3. SQL Basics]]
4. [[#4. Dates & Time]]
5. [[#5. Joins]]
6. [[#6. Grouping & Aggregation]]
7. [[#7. Window Functions]]
8. [[#8. CASE, NULLIF]]
9. [[#9. Views]]
10. [[#10. Indexes]]
11. [[#11. Subqueries]]
12. [[#12. Database Management]]
13. [[#13. Quick Reference]]

---

# 1. Database Fundamentals

> [!note] Database A database is a collection of data, plus a method for accessing and manipulating that data. It is a software or hardware system that lets users **store, organise and use** data.

> [!note] DBMS (Database Management System) The software used to manage databases. A DBMS does more than CRUD (Create, Read, Update, Delete). It also maintains **security** and makes sure the interactive user does the right things.

> [!note] SQL & Query
> 
> - **SQL** : a language to interact with a database
> - **Query** : an instruction sent to the database

## Types of Database

|Type|Examples|Simple idea|
|---|---|---|
|**Relational**|PostgreSQL, Microsoft SQL Server, Oracle|Data in tables (rows & columns) linked by keys|
|**Document model**|MongoDB, Firebase|Data stored as JSON-like documents|
|**Key-Value**|Redis|Like a dictionary: look up a value by its key|
|**Graph**|Neo4j|For data that should be connected in many different ways|
|**Wide Columnar**|Cassandra, HBase|Huge-scale data stored by column families|

> [!info] Older database models Hierarchical (like HTML tags, a tree) and Network models came before **Relational**.

## SQL is a Declarative Language

|Declarative (SQL)|Imperative (C++, Java, etc.)|
|---|---|
|Says **what** should happen|Says **how** it should happen|
|We have no idea how it will happen; the DB decides|We write every step ourselves|

## Table

> [!note] Table A table is a collection of **rows (tuples)** and **columns (attributes)**.

![[Table.jpg]]

## OLTP vs OLAP

|OLTP|OLAP|
|---|---|
|Online Transaction Processing|Online Analytical Processing|
|Day-to-day transactions|Supports analysis|
|Many small reads/writes (orders, payments)|Few heavy reads over large data (reports)|

---

# 2. Database Design

> [!note] Database Design Database design is the process of deciding **what data to store, in which tables, and how those tables relate**, so the data stays correct, has no needless duplication and is easy to query.

## 2.1 Design Process

```mermaid
flowchart LR
    A[Requirements] --> B[Conceptual design<br/>ER diagram]
    B --> C[Logical design<br/>tables, keys]
    C --> D[Normalization]
    D --> E[Physical design<br/>types, indexes]
```

1. **Requirements**: what data does the app need?
2. **Conceptual design**: draw entities and relationships (ER diagram).
3. **Logical design**: turn the ER diagram into tables, columns and keys.
4. **Normalization**: remove redundancy.
5. **Physical design**: choose data types, indexes, partitions.

## 2.2 ER Model (Entity-Relationship)

|Term|Simple definition|Example|
|---|---|---|
|**Entity**|A real-world thing we store data about (becomes a table)|`Student`, `Course`|
|**Attribute**|A property of an entity (becomes a column)|`name`, `dob`|
|**Relationship**|How two entities are connected|Student _enrols in_ Course|
|**Cardinality**|How many of one side relate to the other|1:1, 1:N, M:N|

### Relationship types

|Type|Meaning|Example|How to build it|
|---|---|---|---|
|**One-to-One (1:1)**|One row in A ↔ at most one row in B|User ↔ Passport|FK with `UNIQUE` on either side|
|**One-to-Many (1:N)**|One row in A ↔ many rows in B|Customer → Orders|FK on the "many" side|
|**Many-to-Many (M:N)**|Many in A ↔ many in B|Students ↔ Courses|A **junction (bridge) table** with two FKs|

```sql
-- 1:N : one customer, many orders
CREATE TABLE customers (
  customer_id SERIAL PRIMARY KEY,
  name        VARCHAR(100) NOT NULL
);

CREATE TABLE orders (
  order_id    SERIAL PRIMARY KEY,
  customer_id INT NOT NULL REFERENCES customers(customer_id),
  order_date  DATE NOT NULL DEFAULT CURRENT_DATE
);

-- M:N : students <-> courses, using a junction table
CREATE TABLE students (
  student_id SERIAL PRIMARY KEY,
  name       VARCHAR(100) NOT NULL
);

CREATE TABLE courses (
  course_id SERIAL PRIMARY KEY,
  title     VARCHAR(100) NOT NULL
);

CREATE TABLE enrollments (
  student_id INT REFERENCES students(student_id),
  course_id  INT REFERENCES courses(course_id),
  enrolled_on DATE DEFAULT CURRENT_DATE,
  PRIMARY KEY (student_id, course_id)      -- composite key
);
```

## 2.3 Keys

|Key|Simple definition|
|---|---|
|**Super key**|Any set of columns that uniquely identifies a row|
|**Candidate key**|A _minimal_ super key (no extra columns); a possible primary key|
|**Primary key (PK)**|The candidate key we chose to identify rows. Unique and never NULL.|
|**Alternate key**|A candidate key that was _not_ chosen as primary|
|**Composite key**|A key made of 2 or more columns|
|**Foreign key (FK)**|A column that points to the primary key of another table (creates the relationship)|
|**Surrogate key**|An artificial key with no business meaning (`id`, `SERIAL`, UUID)|
|**Natural key**|A real-world value used as key (email, passport number)|

> [!tip] Surrogate vs natural Surrogate keys are stable and compact. Natural keys can change (people change emails). Most designs use a surrogate PK and keep the natural key as `UNIQUE`.

## 2.4 Constraints (Rules the DB Enforces)

|Constraint|What it does|
|---|---|
|`NOT NULL`|Column cannot be empty|
|`UNIQUE`|No two rows can have the same value|
|`PRIMARY KEY`|`NOT NULL` + `UNIQUE`; identifies the row|
|`FOREIGN KEY`|Value must exist in the referenced table|
|`CHECK`|Value must satisfy a condition|
|`DEFAULT`|Value used when none is given|

```sql
CREATE TABLE employee (
  emp_id        SERIAL PRIMARY KEY,
  email         VARCHAR(255) NOT NULL UNIQUE,
  salary        NUMERIC(10,2) CHECK (salary > 0),
  status        VARCHAR(20) DEFAULT 'active',
  dept_id       INT REFERENCES department(dept_id)
                ON DELETE SET NULL          -- what happens if the department is deleted
                ON UPDATE CASCADE
);
```

> [!info] Referential actions for foreign keys `CASCADE` (delete/update children too) · `SET NULL` · `SET DEFAULT` · `RESTRICT` / `NO ACTION` (block the change)

## 2.5 Normalization

> [!note] Normalization Normalization is organising tables so that **each fact is stored in exactly one place**. We split big messy tables into smaller related tables. This removes duplicate data and prevents errors when inserting, updating or deleting.

### Why normalize? The 3 anomalies

|Anomaly|Problem|
|---|---|
|**Insert anomaly**|Can't add a fact without adding unrelated data (can't add a new product until someone orders it)|
|**Update anomaly**|Same fact stored in many rows; change one and forget the rest → inconsistent data|
|**Delete anomaly**|Deleting one row accidentally destroys other facts (delete the last order → lose the customer)|

### Functional dependency (FD)

> [!note] Functional dependency `A → B` means: if you know **A**, you can find exactly one **B**. Example: `customer_id → customer_name` (an ID tells you the name).

- **Determinant**: the left side (`A`)
- **Partial dependency**: a non-key column depends on _part_ of a composite key
- **Transitive dependency**: `A → B` and `B → C`, so `A → C` indirectly through a non-key column

### Running example (unnormalized table)

`orders_flat` has the composite key **(order_id, product_id)**:

|order_id|customer_id|customer_name|zip|city|product_id|product_name|price|qty|
|---|---|---|---|---|---|---|---|---|
|1|C1|Asha|400001|Mumbai|P1|Pen|10|5|
|1|C1|Asha|400001|Mumbai|P2|Book|50|1|
|2|C2|Ravi|110001|Delhi|P1|Pen|10|2|

Notice that Asha's name and city, and the Pen's name and price, repeat. That is redundancy. Let's fix it step by step.

### 1NF: First Normal Form

> [!note] 1NF Every cell holds **one single value** (atomic), there are **no repeating groups** or lists in a column, and every row is unique (has a primary key).

❌ Bad:

|order_id|products|
|---|---|
|1|Pen, Book|

✅ Good: one row per product in the order (as in the table above).

### 2NF: Second Normal Form

> [!note] 2NF Must be in 1NF **and** have **no partial dependency**. Every non-key column must depend on the **whole** primary key, not just part of it. (Only matters for composite keys.)

In `orders_flat` with key `(order_id, product_id)`:

- `customer_id`, `customer_name`, `zip`, `city` depend only on `order_id` ❌
- `product_name`, `price` depend only on `product_id` ❌
- `qty` depends on both ✅

Split them out:

```sql
orders      (order_id PK, customer_id, customer_name, zip, city)
products    (product_id PK, product_name, price)
order_items (order_id, product_id, qty)          -- PK (order_id, product_id)
```

### 3NF: Third Normal Form

> [!note] 3NF Must be in 2NF **and** have **no transitive dependency**. A non-key column must depend on the key and **nothing but the key**.

In `orders`: `order_id → customer_id → customer_name` and `zip → city`. Customer details depend on `customer_id`, not on the order. Split again:

```sql
customers   (customer_id PK, customer_name, zip)
zip_codes   (zip PK, city)
orders      (order_id PK, customer_id FK)
products    (product_id PK, product_name, price)
order_items (order_id FK, product_id FK, qty)
```

Now every fact lives in exactly one place.

### BCNF: Boyce-Codd Normal Form

> [!note] BCNF A stricter 3NF. For every functional dependency `A → B`, **A must be a candidate key** (every determinant must be a key).

Example: `teaching(student, course, instructor)` where each instructor teaches only one course (`instructor → course`). `instructor` is not a key but determines `course` ❌ → split:

```sql
instructor_course (instructor PK, course)
student_instructor (student, instructor)
```

### 4NF: Fourth Normal Form

> [!note] 4NF Must be in BCNF **and** have **no multi-valued dependencies**. One table should not store two _independent_ lists about the same thing.

Example: `employee_info(emp, skill, language)`. Skills and languages are independent, so storing both forces a row for every combination. Split into `employee_skills(emp, skill)` and `employee_languages(emp, language)`.

### 5NF: Fifth Normal Form

> [!note] 5NF Must be in 4NF **and** have **no join dependency**. A table is split into smaller tables only when the original can be rebuilt _exactly_ by joining them back. It is rare in practice.

### Summary

|Form|Rule in one line|Removes|
|---|---|---|
|**1NF**|Atomic values, no repeating groups|Lists in a cell|
|**2NF**|Depend on the _whole_ key|Partial dependency|
|**3NF**|Depend on _nothing but_ the key|Transitive dependency|
|**BCNF**|Every determinant is a candidate key|Remaining FD anomalies|
|**4NF**|No independent multi-valued facts together|Multi-valued dependency|
|**5NF**|No lossy-join splits|Join dependency|

> [!tip] Easy way to remember (up to 3NF) Every non-key column must give a fact about **the key** (1NF), **the whole key** (2NF) and **nothing but the key** (3NF), _so help me Codd_.

### Denormalization

> [!note] Denormalization Deliberately adding duplicate data back to avoid expensive joins and speed up reads.

- Good for: reporting / OLAP, read-heavy systems, caching summary values
- Cost: more storage, harder updates, risk of inconsistent data
- Rule of thumb: **normalize first (up to 3NF), denormalize only when you have measured a performance problem.**

### Design best practices

- One table = one subject (entity)
- Always have a primary key
- Use correct data types (don't store dates as `varchar`)
- Name consistently (`snake_case`, singular or plural, but be consistent)
- Use foreign keys to protect integrity
- Index foreign keys and columns used often in `WHERE`/`JOIN`/`ORDER BY` (see [[#10. Indexes]])
- Don't store calculated values you can compute (e.g. age from `dob`)

---

# 3. SQL Basics

## Creating & inserting into a table

```sql
CREATE TABLE User (
  id   varchar(255) NOT NULL,
  name varchar(255) NOT NULL,
  dob  varchar(255) NOT NULL,
  sex  varchar(1)   NOT NULL,
  role varchar(255) NOT NULL,
  PRIMARY KEY (id)
);

INSERT INTO User
VALUES ('u1', 'Tate', '1992-01-19', 'm', 'employee');

INSERT INTO User
VALUES ('u2', 'Tina', '1992-02-19', 'f', 'manager');

INSERT INTO User
VALUES ('u3', 'John', '1992-01-19', 'm', 'manager');

INSERT INTO User
VALUES ('u4', 'Jana', '1992-01-19', 'f', 'employee');
```

## Renaming columns (aliases)

```sql
SELECT column AS "new_name"
```

## Concatenating two columns

```sql
SELECT CONCAT(emp_no, ' ', title) AS emp FROM titles
SELECT CONCAT(emp_no, ' is a ', title) AS emp FROM titles
```

## Quotes

```sql
SELECT emp_name AS "Employee name" FROM "employees"
```

> [!warning] Quotes rule
> 
> - `"double"` → names of tables, columns, aliases (identifiers)
> - `'single'` → text values
> - Always use **single quotes** for text values.

## Scalar vs Aggregate functions

> [!note] Scalar function Takes input from a **single row** and returns a value for that row.

> [!note] Aggregate function Computes a **single result from a set of rows** (takes input of all the rows). `min`, `max`, `avg`, `sum`, `count`

> [!warning] Aggregate functions are **not allowed in the `WHERE` clause**. Use `HAVING` (see [[#Having]]).

## SELECT

```sql
SELECT * FROM salaries WHERE salary = (SELECT max(salary) FROM salaries);

SELECT * FROM employees WHERE birth_date = (SELECT min(birth_date) FROM employees);

SELECT e.emp_no, s.salary FROM employees AS e
INNER JOIN salaries AS s USING (emp_no)
ORDER BY s.salary DESC
LIMIT 1 OFFSET 3   -- LIMIT = how many rows, OFFSET = from which row to start
```

## Logical operators

`AND`, `OR`, `NOT`

```sql
SELECT * FROM employees WHERE first_name = 'Mayumi' AND last_name = 'Schueller';

SELECT * FROM employees WHERE (state = 'OR' OR state = 'NY') AND gender = 'F';

SELECT * FROM employees WHERE NOT age = 55;
```

## Comparison operators

`=`, `>`, `<`, `>=`, `<=`, `<>` or `!=`

![[comparison_operator.jpg]]

> [!info] `!>` and `!<` exist only in SQL Server, not in PostgreSQL.

## Operator precedence

A statement with multiple operators is evaluated by **priority**:

`Parenthesis → * / % → + - → comparison → NOT → AND → OR`

If operators have equal precedence they are evaluated left to right (or right to left, depending on the operator).

```sql
SELECT firstname, age, income, country FROM customers
WHERE income > 50000 AND (age < 30 OR age > 50) AND (country = 'Japan' OR country = 'Australia');

SELECT * FROM orders
WHERE (orderdate >= '2004-04-01' AND orderdate <= '2004-04-30') AND totalamount > 100;
```

## NULL

> [!warning] NULL rules
> 
> - Any operation on a NULL value gives NULL
> - Always check for NULL when necessary
> - Comparison operators (`=`) **cannot** find NULLs. Use the `IS` operator instead.

```sql
SELECT * FROM User WHERE name IS NULL;
SELECT * FROM User WHERE name IS NOT NULL;
```

### COALESCE: replace NULL with a given value

```sql
SELECT coalesce(name, 'no name available') FROM User;

SELECT id, coalesce(name, 'no name available') AS name, age FROM User;

SELECT id, coalesce(age, 52) AS age, name FROM User;

-- returns the first non-null value in the list
SELECT id, coalesce(name, email, 'no name or email available') AS name, age FROM User;

SELECT avg(coalesce(age, 15)) FROM "Student";

SELECT id, coalesce(name, 'default'), coalesce(lastname, 'lastname'), age FROM "Student";
```

## BETWEEN AND

Shorthand to match against a range of values (inclusive).

```sql
SELECT * FROM <table> WHERE <column> BETWEEN x AND y
```

## IN

Like a series of `OR`s. Checks if a field matches any value in the list.

```sql
SELECT * FROM <table> WHERE <column> IN (val1, val2, ....)
```

## Casting

```sql
CAST(salary AS text)
salary::text
```

## LIKE / ILIKE

- `LIKE`: pattern match; works only on **text**, so cast other types first
- `ILIKE`: **case-insensitive** match
- `%` = any number of characters, `_` = exactly one character

```sql
SELECT * FROM customers WHERE zip::text LIKE '%2%';

SELECT * FROM customers WHERE name LIKE 'Gr%';

SELECT emp_no, first_name, EXTRACT(YEAR FROM AGE(birth_date)) AS "age" FROM employees
WHERE first_name ILIKE 'M%';
```

## DISTINCT

Eliminates duplicate data.

```sql
SELECT DISTINCT birth_date FROM employees;
```

## ORDER BY

Sorts data in ascending (default) or descending order.

```sql
SELECT emp_no, first_name, last_name FROM employees
ORDER BY first_name, last_name DESC;

SELECT emp_no, first_name, last_name FROM employees
ORDER BY length(first_name) DESC;
```

---

# 4. Dates & Time

## Timezones

```sql
SHOW TIMEZONE;

SET TIME ZONE 'UTC';   -- sets the timezone for the current session only

ALTER USER postgres SET timezone = 'UTC';
```

> [!tip] Always use UTC Postgres uses the **ISO-8601** format for dates and times: `YYYY-MM-DDTHH:MM:SS`

## Current date

```sql
SELECT now()::date;

SELECT CURRENT_DATE;

SELECT TO_CHAR(CURRENT_DATE, 'dd/mm/yyyy');   -- defining a format for the current date

SELECT TO_CHAR(CURRENT_DATE, 'dd');

-- Difference: subtracting two dates returns the difference in days
SELECT CURRENT_DATE - date '1800-09-23';

SELECT date '1800/01/01';   -- => 1800-01-01
```

## Age calculation

```sql
SELECT AGE('1800-01-01');            -- ❌ wrong, cast it into a date

SELECT AGE(date '1800-01-01');

SELECT AGE(date '2001-04-14', '1900-01-01');   -- difference between the two dates

SELECT emp_no, first_name, EXTRACT(YEAR FROM AGE(birth_date)) AS "age" FROM employees
WHERE first_name ILIKE 'M%';         -- in place of YEAR we can use DAY, MONTH

SELECT EXTRACT(MONTH FROM date '1900-01-01') AS month;
```

## DATE_TRUNC: rounds a date down

```sql
SELECT DATE_TRUNC('year', date '1900-04-26') AS year;     -- => 1900-01-01

SELECT DATE_TRUNC('month', date '1900-04-26') AS month;   -- => 1900-04-01
```

## INTERVAL

Stores and manipulates a period of time in years, months, days, hours, minutes, seconds.

```sql
INTERVAL '1 year 2 months 3 days'

INTERVAL '2 weeks ago'

INTERVAL '1 year 3 hours 20 minutes'

SELECT EXTRACT(YEAR FROM INTERVAL '24 months');

SELECT * FROM orders WHERE purchaseDate <= now() - interval '30 days';
```

## Practice questions

> [!question] Get all the employees above 60, use the appropriate date functions
> 
> ```sql
> SELECT *, age(birth_date) FROM employees
> WHERE (EXTRACT(YEAR FROM age(birth_date))) > 60;
> ```

> [!question] How many employees were hired in February?
> 
> ```sql
> SELECT * FROM employees
> WHERE EXTRACT(MONTH FROM hire_date) = 2;
> ```

> [!question] How many employees were born in November?
> 
> ```sql
> SELECT * FROM employees
> WHERE EXTRACT(MONTH FROM birth_date) = 11;
> ```

> [!question] Who is the oldest employee? (Use the analytical function MAX)
> 
> ```sql
> SELECT MAX(AGE(birth_date)) FROM employees;
> ```

> [!question] How many orders were made in January 2004?
> 
> ```sql
> SELECT * FROM orders
> WHERE date_trunc('month', orderdate) = date '2004-01-01';
> ```

---

# 5. Joins

> [!note] Join A join combines rows from two or more tables based on a matching condition.

## Multiple tables in SELECT (old style)

```sql
SELECT e.first_name, e.last_name, s.salary FROM employees AS e, salaries AS s
WHERE e.emp_no = s.emp_no;
```

## Inner Join

Retrieves only the **matching** rows.

```sql
SELECT e.emp_no, CONCAT(e.first_name, ' ', e.last_name) AS name, s.salary FROM employees AS e
INNER JOIN salaries AS s
ON e.emp_no = s.emp_no
ORDER BY e.emp_no;
```

> [!tip] Best practice Always use inner joins for best practices.

### Chaining 3 tables

> Give salary when their title changed

```sql
SELECT e.emp_no, s.salary, s.from_date, t.title FROM employees AS e
INNER JOIN salaries AS s ON e.emp_no = s.emp_no
INNER JOIN titles AS t ON t.emp_no = e.emp_no
  AND t.from_date = s.from_date + interval '2 days'
ORDER BY e.emp_no;
```

> When did they get hired and when did their title change?

```sql
SELECT e.emp_no, s.salary, s.from_date, t.title FROM employees AS e
INNER JOIN salaries AS s ON e.emp_no = s.emp_no
INNER JOIN titles AS t ON t.emp_no = e.emp_no
  AND (t.from_date = s.from_date OR t.from_date = s.from_date + interval '2 days')
ORDER BY e.emp_no;
```

### USING keyword

Works when the joining column has the **same name** in both tables.

```sql
SELECT emp.emp_no, emp.first_name, dep.dept_no FROM employee AS emp
INNER JOIN dept AS dep USING (emp_no);

SELECT emp.emp_no, emp.first_name, dep.dept_no, d.dept_name FROM employees AS emp
INNER JOIN dept_emp AS dep USING (emp_no)
INNER JOIN departments AS d USING (dept_no);
```

## Self Join

A type of inner join but **within the same table**. Used when a table has a foreign key referencing its own primary key.

```sql
SELECT a.id, a.name AS emp_name, b.name AS supervisor_name FROM
employee AS a, employee AS b
WHERE a.supervisor_id = b.id;
```

## Outer Join

Retrieves rows that **do not match** too: `LEFT`, `RIGHT`, `FULL`.

```sql
SELECT emp.emp_no, dept.emp_no FROM employees AS emp
LEFT JOIN dept_manager AS dept
ON emp.emp_no = dept.emp_no
WHERE dept.emp_no IS NOT NULL;
```

> [!tip] Find rows with no match (anti-join)
> 
> ```sql
> SELECT emp.emp_no FROM employees AS emp
> LEFT JOIN dept_manager AS dept ON emp.emp_no = dept.emp_no
> WHERE dept.emp_no IS NULL;     -- employees who are not managers
> ```

## Less common joins

- **CROSS JOIN**: every row of A paired with every row of B (a Cartesian product). Very rare in the industry, and it takes no `ON` clause.
- **FULL JOIN**: all rows from both tables, matched where possible.

```sql
SELECT * FROM tableA CROSS JOIN tableB;
```

![[joins.png]]

## Exercises on Inner Join

> [!question] Get all orders from customers who live in Ohio (OH), New York (NY) or Oregon (OR)
> 
> ```sql
> SELECT cust.firstname, cust.lastname, cust.state, ord.orderid, ord.totalamount FROM customers AS cust
> INNER JOIN orders AS ord ON cust.customerid = ord.customerid
> WHERE cust.state IN ('OH', 'NY', 'OR')
> ORDER BY ord.orderid;
> ```

> [!question] Show me the inventory for each product
> 
> ```sql
> SELECT prod.prod_id, prod.price, inv.quan_in_stock FROM products AS prod
> INNER JOIN inventory AS inv ON prod.prod_id = inv.prod_id
> ORDER BY prod.prod_id;
> ```

> [!question] Show me for each employee which department they work in
> 
> ```sql
> SELECT emp.emp_no, dep.dept_no, d.dept_name FROM employees AS emp
> INNER JOIN dept_emp AS dep ON dep.emp_no = emp.emp_no
> INNER JOIN departments AS d ON d.dept_no = dep.dept_no
> ORDER BY emp.emp_no;
> ```

---

# 6. Grouping & Aggregation

## GROUP BY

> [!note] GROUP BY
> 
> - Splits data into groups (chunks) so we can apply functions against each group rather than the entire table
> - Used almost exclusively with **aggregate functions**
> - Reduces all records of a matching group into a **single record**
> - Uses the **split → apply → combine** strategy
> - It is stricter than it looks: every selected column must be in `GROUP BY` or inside an aggregate

```sql
SELECT dept_no, count(emp_no) FROM dept_emp
GROUP BY dept_no;
```

> [!info] Logical order of a query `FROM` → `JOIN` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `DISTINCT` → `ORDER BY` → `LIMIT / OFFSET`

## Having

- `WHERE` applies a filter to **rows** (before grouping)
- `HAVING` applies a filter to **groups** (after grouping)

```sql
SELECT d.dept_name, count(emp.emp_no) AS "emp count" FROM employees AS emp
INNER JOIN dept_emp AS dep ON dep.emp_no = emp.emp_no
INNER JOIN departments AS d ON d.dept_no = dep.dept_no
GROUP BY d.dept_name;
```

```sql
SELECT dep.dept_no, d.dept_name, count(emp.emp_no) AS "emp count" FROM employees AS emp
INNER JOIN dept_emp AS dep ON dep.emp_no = emp.emp_no
INNER JOIN departments AS d ON d.dept_no = dep.dept_no
GROUP BY d.dept_name, dep.dept_no
HAVING count(emp.emp_no) > 25000;
```

```sql
SELECT dep.dept_no, d.dept_name, count(emp.emp_no) AS "emp count" FROM employees AS emp
INNER JOIN dept_emp AS dep ON dep.emp_no = emp.emp_no
INNER JOIN departments AS d ON d.dept_no = dep.dept_no
WHERE emp.gender = 'F'
GROUP BY d.dept_name, dep.dept_no
HAVING count(emp.emp_no) > 25000;
```

```sql
SELECT d.dept_name, count(emp.emp_no) AS "emp count" FROM employees AS emp
INNER JOIN dept_emp AS dep ON dep.emp_no = emp.emp_no
INNER JOIN departments AS d ON d.dept_no = dep.dept_no
GROUP BY d.dept_name, emp.gender
HAVING count(emp.emp_no) > 25000 AND emp.gender = 'F';
-- Same result as above. Don't use the line after AND if the attribute is not in GROUP BY.
-- HAVING works on every group; if the filter is in WHERE it works on individual rows before grouping.
```

## ORDER BY with GROUP BY

It always comes **after** `GROUP BY`.

```sql
SELECT d.dept_name, count(emp.emp_no) AS "emp count" FROM employees AS emp
INNER JOIN dept_emp AS dep ON dep.emp_no = emp.emp_no
INNER JOIN departments AS d ON d.dept_no = dep.dept_no
GROUP BY d.dept_name
ORDER BY d.dept_name DESC, count(emp.emp_no);
```

## Exercises on GROUP BY

> [!question] How many people were hired on any given hire date?
> 
> ```sql
> SELECT hire_date, count(emp_no) AS "emp_count" FROM employees
> GROUP BY hire_date
> ORDER BY emp_count DESC;
> ```

> [!question] Show me all the employees hired after 1991 and count the number of positions they had
> 
> ```sql
> SELECT emp.emp_no, count(t.title) AS "amount of position" FROM employees AS emp
> INNER JOIN titles AS t ON t.emp_no = emp.emp_no
> WHERE EXTRACT(YEAR FROM hire_date) > 1991
> GROUP BY emp.emp_no;
> ```

> [!bug] Find the latest salary of an employee Both queries below **do not work** for getting the latest salary of an employee, so we need another way (window functions or views, see later sections).
> 
> ```sql
> SELECT emp_no, max(from_date) FROM salaries
> GROUP BY emp_no;
> 
> SELECT emp_no, max(from_date), salary FROM salaries
> GROUP BY emp_no, salary;
> ```

## UNION

Combines the results of two `SELECT` statements.

> [!info] UNION vs UNION ALL `UNION ALL` does **not** remove duplicate records. `UNION` does.

```sql
SELECT null AS prod_id, sum(quantity) FROM orderlines
UNION
SELECT prod_id, sum(quantity) FROM orderlines
GROUP BY prod_id
ORDER BY prod_id DESC;
```

## GROUPING SETS

A subclause of `GROUP BY` that lets us define **multiple groupings** in one query (as we did with `UNION`).

```sql
-- gives the same output as the UNION query above
SELECT prod_id, sum(quantity) FROM orderlines
GROUP BY
  GROUPING SETS (
    (),
    (prod_id)
  )
ORDER BY prod_id DESC;

SELECT prod_id, orderlineid, sum(quantity) FROM orderlines
GROUP BY
  GROUPING SETS (
    (),
    (prod_id),
    (orderlineid)
  )
ORDER BY prod_id DESC;
```

## ROLLUP

```sql
ROLLUP ( a, (b, c), d )
-- is equivalent to
GROUPING SETS (
  ( a, b, c, d ),
  ( a, b, c    ),
  ( a          ),
  (            )
)
```

```sql
SELECT EXTRACT(YEAR FROM orderdate), EXTRACT(MONTH FROM orderdate), EXTRACT(DAY FROM orderdate), sum(quantity)
FROM orderlines
GROUP BY
  ROLLUP (
    EXTRACT(YEAR FROM orderdate),
    EXTRACT(MONTH FROM orderdate),
    EXTRACT(DAY FROM orderdate)
  );
```

> [!success] What we have learned so far
> 
> 1. Grouping data is useful
> 2. Grouping happens **after** `FROM` / `WHERE`
> 3. `HAVING` is a special filter for groups
> 4. `GROUPING SETS` and `ROLLUP` are useful

---

# 7. Window Functions

> [!note] Window function A window function creates a **new column** by applying a function over a subset (a "window") of rows, **without collapsing the rows** like `GROUP BY` does.

Starting problem: average salary per department.

```sql
SELECT d.dept_name, round(avg(salary)) FROM salaries AS sal
INNER JOIN dept_emp AS dep ON dep.emp_no = sal.emp_no
INNER JOIN departments AS d ON d.dept_no = dep.dept_no
GROUP BY d.dept_name;
```

Now add the average next to **every salary**, so we can visually see how much each employee earns compared to the average of their dept. This is where window functions come into play.

## Syntax

```sql
window_function(arg1, arg2, ..) OVER (
  [PARTITION BY partition_expression]
  [ORDER BY sort_expression [ASC | DESC] [NULLS { FIRST | LAST }]]
)
```

```sql
SELECT *, max(salary) OVER () FROM salaries;

SELECT *, max(salary) OVER () FROM salaries LIMIT 100;               -- the max value remains the same

SELECT *, max(salary) OVER () FROM salaries WHERE salary < 70000;    -- the max value changes because of the filter
```

## PARTITION BY

Divides rows into groups to apply the function against (optional). It is like `GROUP BY`, but used **inside** a window function.

```sql
SELECT *, avg(salary) OVER () FROM salaries AS sal
JOIN dept_emp AS dep USING (emp_no)
JOIN departments AS d USING (dept_no);
```

Average salary of employees of each department:

```sql
SELECT *,
  avg(salary) OVER (
    PARTITION BY dep.dept_no     -- does the grouping and then finds the avg of each group
  )
FROM salaries AS sal
JOIN dept_emp AS dep USING (emp_no)
JOIN departments AS d USING (dept_no);
```

## ORDER BY in a window function

> [!warning] It acts strange It creates a **running (cumulative)** calculation. Each row's result includes the rows before it.

```sql
SELECT *,
  count(salary) OVER (
    ORDER BY emp_no     -- only creates one copy of count and adds the count of each next row, like a cumulative sum
  ) AS emp_count
FROM salaries
ORDER BY emp_count;
```

## FRAME clause

When using a window function we can create a **subrange or frame**.

|Key|Meaning|
|---|---|
|`ROWS` or `RANGE`|Whether you want to use rows or a range as the frame|
|`PRECEDING`|Rows before the current one|
|`FOLLOWING`|Rows after the current one|
|`UNBOUNDED PRECEDING` / `UNBOUNDED FOLLOWING`|Returns all rows before / after|
|`CURRENT ROW`|Your current row|

```sql
-- e.g.
PARTITION BY category ORDER BY price RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
```

> [!info] Without `ORDER BY`, the frame is by default **all rows of the partition**.

```sql
SELECT *,
  count(salary) OVER (
    PARTITION BY emp_no
    ORDER BY salary
  )
FROM salaries;

SELECT *,
  count(salary) OVER (
    PARTITION BY emp_no
    ORDER BY salary
    RANGE BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
  )
FROM salaries;

SELECT *,
  count(salary) OVER (
    PARTITION BY emp_no
    ORDER BY salary
    ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
  )
FROM salaries;

-- ROWS or RANGE does not change the result here, both work the same
```

## Finding the current salary of an employee

```sql
SELECT emp.emp_no, emp.first_name, d.dept_name, max(sal.salary) FROM salaries AS sal
JOIN employees AS emp USING (emp_no)
JOIN dept_emp AS dep USING (emp_no)
JOIN departments AS d USING (dept_no)
GROUP BY emp.emp_no, emp.first_name, d.dept_name
ORDER BY emp_no;
-- ❌ the max salary isn't necessarily what the employee makes now.
-- There could be a demotion too... what if the employee takes a salary cut?
```

✅ Correct answer:

```sql
SELECT DISTINCT emp.emp_no, emp.first_name, d.dept_name,
  LAST_VALUE(sal.salary) OVER (
    PARTITION BY emp.emp_no
    ORDER BY sal.from_date
    RANGE BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
  )
FROM salaries AS sal
JOIN employees AS emp USING (emp_no)
JOIN dept_emp AS dep USING (emp_no)
JOIN departments AS d USING (dept_no)
ORDER BY emp.emp_no;
```

## FIRST_VALUE

Returns a value evaluated against the **first row** within its partition.

> I want to know how my price compares to the item with the lowest price in the same category.

Two ways:

```sql
SELECT p.prod_id, p.price, p.category, c.categoryname,
  first_value(price) OVER (
    PARTITION BY p.category
    ORDER BY price
    RANGE BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
  )
FROM products AS p
JOIN categories AS c USING (category);

SELECT p.prod_id, p.price, p.category, c.categoryname,
  min(price) OVER (
    PARTITION BY p.category
  )
FROM products AS p
JOIN categories AS c USING (category);
```

## LAST_VALUE

Returns a value evaluated against the **last row** within its partition.

> I want to know how my price compares to the item with the highest price in the same category.

```sql
SELECT p.prod_id, p.price, p.category, c.categoryname,
  last_value(price) OVER (            -- we can use max like we did in the previous one
    PARTITION BY p.category
    ORDER BY price
    RANGE BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
  )
FROM products AS p
JOIN categories AS c USING (category);
```

## Cumulative sum

> How much has a particular customer spent over their orders?

```sql
SELECT customerid, orderid, totalamount,
  sum(totalamount) OVER (
    PARTITION BY customerid
    ORDER BY orderid
  ) AS "cum sum"
FROM orders;
```

## ROW_NUMBER

Numbers the current row within its partition, starting from 1.

> I want to know where my product is positioned in its category by price.

```sql
SELECT p.prod_id, p.category, c.categoryname,
  row_number() OVER (
    PARTITION BY category
    ORDER BY price
  ) AS "position in category"
FROM products AS p
JOIN categories AS c USING (category);
```

> [!tip] Related ranking functions `RANK()` (ties share a rank, leaves gaps), `DENSE_RANK()` (ties share a rank, no gaps), `LAG()` / `LEAD()` (previous / next row's value).

## Exercises on window functions

> [!question] Show the population per continent
> 
> ```sql
> SELECT DISTINCT continent,
>   sum(population) OVER (
>     PARTITION BY continent
>   ) AS "continent population"
> FROM country;
> ```

> [!question] Add the percentage of the world population Divide the population of that continent by the total population and multiply by 100. Convert the population to float using `population::float`, otherwise you may see zero pop up.
> 
> ```sql
> SELECT DISTINCT continent,
>   sum(population) OVER (
>     PARTITION BY continent
>   ) AS "continent population",
>   concat(
>     round(
>       (sum(population::float4) OVER (PARTITION BY continent) / sum(population::float4) OVER ()) * 100
>     ), '%'
>   ) AS "percentage of population"
> FROM country;
> ```

> [!question] Count the number of towns per region
> 
> ```sql
> SELECT DISTINCT r.id, "r"."name",
>   count(t.id) OVER (
>     PARTITION BY r.id
>     ORDER BY "r"."name"
>   )
> FROM regions AS r
> JOIN departments AS d ON d.region = r.code
> JOIN towns AS t ON t.department = d.code;
> ```

---

# 8. CASE, NULLIF

## CASE statements

```sql
SELECT a,
  CASE
    WHEN a = 1 THEN 'first'
    WHEN a = 2 THEN 'second'
    ELSE 'other'
  END
FROM test;
```

```sql
SELECT orderid, customerid,
  CASE
    WHEN customerid = 1 THEN 'first customer'
    ELSE 'not first customer'
  END, netamount
FROM orders;
```

```sql
SELECT orderid, customerid, netamount FROM orders
WHERE CASE WHEN customerid > 10 THEN netamount < 100 ELSE netamount > 100 END
ORDER BY customerid;
```

## NULLIF

```sql
NULLIF(val1, val2)    -- if val1 equals val2 return NULL

NULLIF(0, 0)          -- NULL
NULLIF('ABC', 'DEF')  -- ABC
```

> [!tip] Use case Turn empty values into NULL to **avoid divide-by-zero** errors: `total / NULLIF(count, 0)`

---

# 9. Views

> [!note] View A view lets us store and query a **previously written query** as if it were a table. A view is the output of the query we ran.

There are 2 types:

|Non-materialized (normal)|Materialized|
|---|---|
|Query is **re-run** each time the view is called|Stores the data **physically**; must be refreshed when tables change|
|Takes very little space (only the definition is stored, not the data)|Takes space but is fast to read|

```sql
CREATE VIEW view_name AS query;                  -- creating a view

CREATE OR REPLACE VIEW view_name AS query;       -- updating a view

ALTER VIEW view_name RENAME TO new_name;         -- rename a view

DROP VIEW IF EXISTS view_name;                   -- deleting a view
DROP VIEW view_name;

-- materialized
CREATE MATERIALIZED VIEW mv_name AS query;
REFRESH MATERIALIZED VIEW mv_name;
```

Example:

```sql
CREATE VIEW last_salary_change AS
  SELECT emp.emp_no, max(sal.from_date)
  FROM employees AS emp
  JOIN salaries AS sal USING (emp_no)
  GROUP BY emp.emp_no;

SELECT * FROM last_salary_change;

SELECT * FROM salaries AS sal
JOIN last_salary_change AS l USING (emp_no)
WHERE sal.from_date = l.max;
```

Finding the current salary of an employee (**2nd way**):

```sql
SELECT l.emp_no, l.max, s.from_date, d.dept_name, s.salary
FROM last_salary_change AS l
JOIN salaries AS s USING (emp_no)
JOIN dept_emp AS dep USING (emp_no)
JOIN departments AS d USING (dept_no)
WHERE l.max = s.from_date;
```

---

# 10. Indexes

> [!note] Index An index is a construct to improve **query performance**. It is a pointer to data in a table. Think of it like the **table of contents** of a book: it helps find where a piece of data is without reading every page.

**What does it do?**

- ✅ Speeds up queries (reads)
- ❌ Slows down inserts and updates (the index must be maintained too)

## Types of indexes

|Type|Use when|
|---|---|
|**Single-column**|Only one condition in the `WHERE` clause|
|**Multi-column**|More than one condition in the `WHERE` clause|
|**Unique**|For speed **and** integrity|
|**Partial**|An index over a subset of a table|
|**Implicit**|Created automatically by the DB (primary key, unique key)|

```sql
CREATE UNIQUE INDEX name ON table_name (col1, col2, ...);   -- creating

DROP INDEX name;                                            -- deleting

CREATE INDEX idx_name ON table_name (col) WHERE <condition>;   -- partial index
```

## When to use / not use

|✅ Use an index on|❌ Don't use|
|---|---|
|Foreign keys|Just to add an index|
|Primary keys and unique columns|Small tables|
|Columns that often end up in `ORDER BY` / `WHERE`|Tables that are updated frequently|
||Columns that contain many NULL values|
||Columns with large values (description, etc.)|

## Step-by-step: seeing an index help

```sql
-- step 1
EXPLAIN ANALYZE
SELECT * FROM city
WHERE countrycode IN ('TUN', 'BE', 'NL');

-- step 2
CREATE INDEX idx_countrycode ON city (countrycode);

-- step 3 (run the same query again)
EXPLAIN ANALYZE
SELECT * FROM city
WHERE countrycode IN ('TUN', 'BE', 'NL');
-- it speeds up our query

-- partial index
CREATE INDEX idx_countrycode ON city (countrycode) WHERE countrycode IN ('TUN', 'BE', 'NL');
```

## Index algorithms

Each index type uses a different algorithm: **B-tree, Hash, GIN, GiST**.

```sql
CREATE UNIQUE INDEX name ON table_name USING method (col1, col2, ...);

CREATE INDEX idx_countrycode ON city USING HASH (countrycode);
```

|Algorithm|Notes|
|---|---|
|**B-tree**|**Default.** Best for `<`, `<=`, `=`, `>=`, `>`, `BETWEEN`, `IN`, `IS NULL`, `IS NOT NULL`|
|**Hash**|Can only handle **equality** (`=`)|
|**GIN** (Generalized Inverted Index)|Best when multiple values are stored in a single field, e.g. arrays|
|**GiST** (Generalized Search Tree)|Useful for geometric data and full-text search|

---

# 11. Subqueries

> [!note] Subquery A query **within another SQL query**, most often found in the `WHERE` clause. Also called an _inner query_ or _inner select_. It allows us to build extremely complex queries.

```sql
SELECT * FROM <table> WHERE <column> <condition> (
  SELECT <col1>, <col2>, ... FROM <table> [WHERE | GROUP BY | ORDER BY]
);
```

We can also use it in the `SELECT`, `FROM` and `HAVING` clauses:

```sql
-- in SELECT
SELECT (
  SELECT <col1> FROM <table> [WHERE | GROUP BY | ORDER BY]
) FROM <table> AS <name>;

-- in FROM
SELECT * FROM (
  SELECT <col1>, <col2>, ... FROM <table> [WHERE | GROUP BY | ORDER BY]
) AS <name>;

-- in HAVING
SELECT <col>, count(*) FROM <table>
GROUP BY <col>
HAVING count(*) > (
  SELECT avg(<col2>) FROM <table>
);
```

## Subquery vs JOIN

|Subquery|JOIN|
|---|---|
|A query that could **stand alone**|Combines rows from one or more tables based on a match condition|
|Returns a **single result or a row set**|Can only return a row set|

```sql
SELECT title, price, (SELECT avg(price) FROM products) AS "global avg"
FROM products;

SELECT title, price, (SELECT avg(price) FROM products) AS "global avg"
FROM (
  SELECT * FROM products
) AS "products sub";

SELECT title, price, (SELECT avg(price) FROM products) AS "global avg"
FROM (
  SELECT * FROM products WHERE price < 10
) AS "products sub";
-- global avg remains the same, but the table only shows products with price < 10
```

## Guidelines

> [!warning]
> 
> - A subquery must be enclosed in **parentheses**
> - Put the subquery on the **right-hand side** of the comparison
> - `ORDER BY` inside a subquery gets **ignored**
> - Subqueries that return `NULL` may not return results

## Types of subquery

1. Single row
2. Multiple row
3. Multiple column
4. Correlated
5. Nested

### Single row

```sql
SELECT name, salary FROM salaries WHERE salary >= (SELECT avg(salary) FROM salaries);

SELECT name, salary, (
  SELECT avg(salary) FROM salaries
) AS "avg sal"
FROM salaries;
```

### Multiple row

Returns one or more rows.

```sql
SELECT title, price, category FROM products
WHERE category IN (
  SELECT category FROM categories WHERE categoryname IN ('Comedy', 'Family', 'Classics')
);
```

### Multiple column

Returns one or more columns.

```sql
SELECT s.emp_no, s.salary, dea.avg AS "Dept avg sal"
FROM salaries AS s
JOIN dept_emp AS de USING (emp_no)
JOIN (
  SELECT dept_no, avg(salary) FROM salaries AS s2
  JOIN dept_emp AS e USING (emp_no)
  GROUP BY dept_no
) AS dea USING (dept_no)
WHERE salary > dea.avg;
```

### Correlated

> [!note] The inner query **refers to a column of the outer query**, so it runs once for each outer row.

```sql
-- employees earning more than the average of their own department
SELECT e.emp_no, e.salary FROM salaries AS e
WHERE e.salary > (
  SELECT avg(s.salary) FROM salaries AS s
  WHERE s.dept_no = e.dept_no
);
```

### Nested

A subquery inside another subquery.

```sql
SELECT * FROM products
WHERE category IN (
  SELECT category FROM categories
  WHERE categoryid IN (SELECT categoryid FROM featured_categories)
);
```

---

# 12. Database Management

> [!note] Database Management Everything involved in **running, protecting and maintaining** a database: creating structures, controlling who can access what, keeping data consistent during concurrent use, and making sure it can be recovered.

## 12.1 What a DBMS does

|Function|Simple meaning|
|---|---|
|**Data storage & retrieval**|Store data and fetch it quickly|
|**Data integrity**|Keep data correct (constraints, keys)|
|**Security**|Control who can see or change what|
|**Concurrency control**|Many users at once without corrupting data|
|**Transaction management**|All-or-nothing changes (ACID)|
|**Backup & recovery**|Restore data after failure|
|**Query processing & optimisation**|Find the fastest way to run a query|

## 12.2 SQL command categories

|Category|Full form|Purpose|Commands|
|---|---|---|---|
|**DDL**|Data Definition Language|Create, modify, delete **structures** (databases, tables, roles)|`CREATE`, `ALTER`, `DROP`, `TRUNCATE`|
|**DML**|Data Manipulation Language|Add, delete, modify **data**|`INSERT`, `UPDATE`, `DELETE`|
|**DQL**|Data Query Language|Read data|`SELECT`|
|**DCL**|Data Control Language|Permissions|`GRANT`, `REVOKE`|
|**TCL**|Transaction Control Language|Manage transactions|`BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`|

```sql
-- DDL
ALTER TABLE employee ADD COLUMN phone VARCHAR(15);
ALTER TABLE employee DROP COLUMN phone;
ALTER TABLE employee RENAME COLUMN name TO full_name;
TRUNCATE TABLE logs;        -- removes all rows fast, keeps the table
DROP TABLE IF EXISTS logs;  -- removes the table itself

-- DML
UPDATE employee SET salary = salary * 1.10 WHERE dept_id = 3;
DELETE FROM employee WHERE emp_id = 10;   -- always use WHERE!
```

> [!warning] `UPDATE` or `DELETE` **without a `WHERE`** affects every row. Test with a `SELECT` first, or run it inside a transaction.

## 12.3 Transactions

> [!note] Transaction A group of SQL statements treated as **one unit of work**: either **all succeed** or **none** are applied. Classic example: transferring money. Debit from A and credit to B must both happen or neither.

```sql
BEGIN;

UPDATE accounts SET balance = balance - 500 WHERE id = 1;
UPDATE accounts SET balance = balance + 500 WHERE id = 2;

COMMIT;       -- make it permanent
-- ROLLBACK;  -- or undo everything since BEGIN
```

```sql
BEGIN;
UPDATE accounts SET balance = balance - 500 WHERE id = 1;
SAVEPOINT after_debit;
UPDATE accounts SET balance = balance + 500 WHERE id = 99;   -- oops, wrong id
ROLLBACK TO after_debit;                                     -- undo only this part
COMMIT;
```

### ACID properties

|Property|Simple meaning|Example|
|---|---|---|
|**A**tomicity|All or nothing|Both the debit and credit happen, or neither|
|**C**onsistency|Data always moves from one valid state to another (constraints hold)|Balance can't go negative if a `CHECK` forbids it|
|**I**solation|Concurrent transactions don't see each other's half-finished work|Two people booking the last seat don't both succeed|
|**D**urability|Once committed, it survives crashes|Power cut after `COMMIT` → data is still there|

## 12.4 Concurrency & isolation levels

> [!note] Concurrency control Managing many users reading and writing the same data at the same time so results stay correct.

**Problems that can happen:**

|Problem|Meaning|
|---|---|
|**Dirty read**|Reading data another transaction hasn't committed yet|
|**Non-repeatable read**|Reading the same row twice and getting different values|
|**Phantom read**|Running the same query twice and getting different _rows_|

|Isolation level|Dirty read|Non-repeatable read|Phantom read|
|---|---|---|---|
|Read Uncommitted|possible*|possible|possible|
|**Read Committed** (PostgreSQL default)|no|possible|possible|
|Repeatable Read|no|no|no in PostgreSQL|
|Serializable|no|no|no|

* PostgreSQL treats Read Uncommitted the same as Read Committed.

```sql
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;
-- ...
COMMIT;
```

- **MVCC** (Multi-Version Concurrency Control): PostgreSQL keeps multiple versions of a row so **readers don't block writers**
- **Locks**: row-level or table-level locks stop conflicting writes. A **deadlock** happens when two transactions wait on each other forever (the DB detects it and aborts one).

## 12.5 Database types in PostgreSQL: regular & template

> [!info] Default `postgres` database This is the default database created when we set up Postgres (`initdb`).
> 
> ```
> psql -U <user> <database>
> ```
> 
> Postgres by default assumes a connection to a database **with the same name as the user** if no database is supplied:
> 
> ```
> psql -U postgres
> ```
> 
> ✅ Always supply the database name.

### Template databases

A template database is a **blueprint for regular databases**.

- `template0` is the pristine original. **Never change `template0`.**
- `template1` is created from `template0`. Any change we make to `template1` is **automatically applied to all new databases**.

```sql
CREATE DATABASE superdupertemplate;
-- (connect to it and add objects)
CREATE TABLE superdupertable();

CREATE DATABASE superduperdatabase WITH TEMPLATE superdupertemplate;
```

### Creating a database

```sql
CREATE DATABASE <name>
  [ [WITH]
    [OWNER user_name]
    [TEMPLATE template]
    [ENCODING encoding]
    [LC_COLLATE lc_collate]
    [LC_CTYPE lc_ctype]
    [TABLESPACE tablespace]
    [CONNECTION LIMIT connlimit] ]
```

|Option|Default|
|---|---|
|Template|`template1`|
|Encoding|`UTF8`|
|Connection limit|`-1` (no per-database limit, bounded by the server's `max_connections`, 100 by default)|
|Owner|Current user|

> [!warning] Creating a database is a **restricted action**; not everyone is allowed to do it.

## 12.6 Database organisation: Schemas

> [!note] Schema Postgres offers the concept of **schemas**. Think of a schema as a **box** in which we organise tables, views, indexes, etc.

- Postgres creates a `public` schema by default
- `SELECT * FROM emp` is the same as `SELECT * FROM public.emp`
- `\dn` shows all schemas

```sql
CREATE SCHEMA sales;
CREATE TABLE sales.invoices (...);
```

**Reasons to use schemas:**

- To allow multiple users to use one database **without interfering** with each other
- To **organise** database objects into logical groups so they are more manageable

## 12.7 Roles in PostgreSQL

> [!note] Role Roles are vital to any DBMS: they determine **what is allowed**. A role can be a **user** or a **group**, depending on how you set it up. Roles can grant membership to other roles.

- Roles have **attributes** and **privileges**
- Attributes define special privileges, like `SUPERUSER`
- When a role is created, it is given certain attributes
- By default, only the **creator** of the database or a **superuser** has access to all its objects

Attributes: `CREATEDB` / `NOCREATEDB`, `SUPERUSER` / `NOSUPERUSER`, `CREATEROLE` / `NOCREATEROLE`, `LOGIN` / `NOLOGIN`

```sql
-- creating a role
CREATE ROLE readonly WITH LOGIN ENCRYPTED PASSWORD 'readonly';
CREATE ROLE employee_read;

-- creating a user
-- Role and user are the same thing; the only difference is that a user assumes LOGIN by default
CREATE USER user1 WITH ENCRYPTED PASSWORD 'user1';

-- altering a role
ALTER ROLE testuser WITH ENCRYPTED PASSWORD 'password';
```

Command line:

```bash
createuser --interactive
createuser -U postgres --interactive
```

Useful config locations:

```sql
SHOW hba_file;      -- has all the authentication configuration
SHOW config_file;   -- main Postgres config file, contains everything
```

## 12.8 Granting privileges

```sql
GRANT ALL PRIVILEGES ON <table> TO <user>;

GRANT ALL ON ALL TABLES IN SCHEMA <schema> TO <user>;

GRANT SELECT, UPDATE, INSERT ON <table> TO <user>;
```

Examples:

```sql
GRANT SELECT ON titles TO privtest;
REVOKE SELECT ON titles FROM privtest;

GRANT ALL ON ALL TABLES IN SCHEMA public TO privtest;
REVOKE ALL ON ALL TABLES IN SCHEMA public FROM privtest;
```

Using a role as a group:

```sql
CREATE ROLE employee_read;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO employee_read;

GRANT employee_read TO privtest;      -- add the user to the group
REVOKE employee_read FROM privtest;   -- remove the user from the group
```

> [!success] Best practice for role management
> 
> - Always follow the **principle of least privilege**: give only the access that is needed
> - Give **specific** privileges to users
> - Don't use superuser/admin privileges by default

## 12.9 Security

|Area|What to do|
|---|---|
|**Authentication**|Verify who you are (passwords, `pg_hba.conf` rules)|
|**Authorization**|Control what you can do (roles, `GRANT`/`REVOKE`)|
|**SQL injection**|Never build queries by gluing user input into strings. Use **parameterized / prepared statements**.|
|**Encryption**|TLS for data in transit; disk encryption for data at rest|
|**Auditing**|Log who did what|

## 12.10 Backup & recovery

> [!note] A **backup** is a copy of the data we can restore after hardware failure, a bad deployment or an accidental `DELETE`.

```bash
# logical backup of one database
pg_dump -U postgres mydb > mydb.sql

# compressed custom format (restore with pg_restore)
pg_dump -U postgres -Fc mydb > mydb.dump

# backup all databases + roles
pg_dumpall -U postgres > all.sql

# restore
psql -U postgres -d mydb -f mydb.sql
pg_restore -U postgres -d mydb mydb.dump
```

- **Logical backup**: SQL statements / data export (`pg_dump`)
- **Physical backup**: copy of the data files (`pg_basebackup`)
- **Point-in-time recovery (PITR)**: restore to an exact moment using WAL (Write-Ahead Log) archives
- **Replication**: keep a live copy on another server for failover and read scaling

## 12.11 Maintenance & performance

```sql
VACUUM;               -- clean up dead rows left behind by updates/deletes
ANALYZE;              -- refresh table statistics for the query planner
VACUUM ANALYZE;

EXPLAIN SELECT ...;           -- show the query plan
EXPLAIN ANALYZE SELECT ...;   -- run it and show real timings
```

---

# 13. Quick Reference

## Useful `psql` commands

|Command|Does|
|---|---|
|`\l`|List databases|
|`\c <db>`|Connect to a database|
|`\dt`|List tables|
|`\d <table>`|Describe a table|
|`\dn`|List schemas|
|`\du`|List roles/users|
|`\dv`|List views|
|`\di`|List indexes|
|`\x`|Toggle expanded output|
|`\q`|Quit|

## SELECT clause order (how we write it)

```sql
SELECT   columns / expressions
FROM     table
JOIN     other_table ON ...
WHERE    row filter
GROUP BY grouping columns
HAVING   group filter
ORDER BY sort columns
LIMIT    n OFFSET m;
```

## Normalization cheat sheet

`1NF` atomic values → `2NF` no partial dependency → `3NF` no transitive dependency → `BCNF` every determinant is a key → `4NF` no multi-valued dependency → `5NF` no join dependency

## ACID cheat sheet

**A**tomicity (all or nothing) · **C**onsistency (rules always hold) · **I**solation (no interference) · **D**urability (survives crashes)