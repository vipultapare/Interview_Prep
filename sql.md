# PostgreSQL: Views, Materialized Views & Functions

## 1. Overview

In PostgreSQL, Views, Materialized Views and Functions help us organize, reuse and manage database logic.

Although they can all be used to work with data, they serve different purposes.

- **View:** A saved SQL query.
- **Materialized View:** A saved SQL query result stored physically.
- **Function:** A reusable block of database logic that can accept parameters, perform operations and return results.

---

## 2. View

### What is a View?

A View is a virtual table created using a SQL query. It stores the query definition rather than storing the query result physically in the standard PostgreSQL implementation.

Whenever we query a View, PostgreSQL uses the underlying query to retrieve the data.

### Example Tables

Suppose we have an `employees` table:

| id | name | department | salary |
|---|---|---|---|
| 1 | Rahul | IT | 50000 |
| 2 | Amit | HR | 40000 |
| 3 | Priya | IT | 60000 |

### Creating a View

```sql
CREATE VIEW it_employees AS
SELECT id, name, salary
FROM employees
WHERE department = 'IT';
```

### Querying the View

```sql
SELECT * FROM it_employees;
```

### What happens?

The View stores the SQL query definition. When we query the View, PostgreSQL retrieves the data from the underlying table according to the View definition.

If a new IT employee is inserted into the `employees` table, the View generally reflects that change when queried.

### Advantages

- Reuse SQL queries.
- Simplify complex SQL queries.
- Reduce query duplication.
- Hide selected columns from consumers.
- Provide a simplified data representation.
- Can help organize database access.

### When to use a View?

Use a View when:

- You frequently execute the same query.
- You want to simplify complex joins.
- You want to provide a simplified representation of multiple tables.
- You want to expose selected columns or rows.

---

## 3. Materialized View

### What is a Materialized View?

A Materialized View stores the result of a SQL query physically in the database.

Unlike a standard View, it does not need to execute the complete underlying query every time we read its stored result.

This can improve read performance for expensive queries, joins and aggregations.

### Creating a Materialized View

```sql
CREATE MATERIALIZED VIEW department_salary_summary AS
SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department;
```

### Querying the Materialized View

```sql
SELECT * FROM department_salary_summary;
```

PostgreSQL reads the stored result.

### Refreshing the Materialized View

In standard PostgreSQL, a Materialized View does not automatically update its stored result when the underlying tables change.

We need to refresh it:

```sql
REFRESH MATERIALIZED VIEW department_salary_summary;
```

This re-executes the defining query and updates the stored result.

### Advantages

- Can improve read performance.
- Useful for expensive joins.
- Useful for aggregations and reporting.
- Reduces repeated computation for read-heavy workloads.

### Disadvantages

- Stored results can become stale.
- Refreshing requires resources.
- Additional storage is required.
- Refresh strategies need to be planned.

### When to use a Materialized View?

Use a Materialized View when:

- Queries involve expensive joins.
- Queries perform large aggregations.
- Data does not need to be refreshed on every read.
- Reporting and dashboard queries repeatedly execute the same expensive computation.

---

## 4. Function

### What is a Function?

A Function is a reusable block of logic defined inside the database.

It can accept parameters, perform calculations, execute SQL statements or procedural logic, and return a value or result set.

### Creating a Function

```sql
CREATE FUNCTION calculate_annual_salary(monthly_salary NUMERIC)
RETURNS NUMERIC
LANGUAGE SQL
AS $$
    SELECT monthly_salary * 12;
$$;
```

### Calling the Function

```sql
SELECT calculate_annual_salary(50000);
```

Result:

```text
600000
```

### Function returning data from multiple tables

```sql
CREATE FUNCTION get_customer_sales_by_id(p_customer_id INT)
RETURNS TABLE (
    customer_name TEXT,
    total_amount NUMERIC
)
LANGUAGE SQL
AS $$
    SELECT
        c.name,
        COALESCE(SUM(oi.price), 0)
    FROM customers c
    LEFT JOIN orders o ON o.customer_id = c.id
    LEFT JOIN order_items oi ON oi.order_id = o.id
    WHERE c.id = p_customer_id
    GROUP BY c.name;
$$;
```

### Calling the Function

```sql
SELECT * FROM get_customer_sales_by_id(101);
```

### Advantages

- Reusable database logic.
- Supports parameters.
- Can return values or result sets.
- Can centralize shared SQL logic.
- Can perform calculations and procedural operations.
- Can be used by multiple applications or queries.

### When to use a Function?

Use a Function when:

- You need reusable database logic.
- You need parameterized database operations.
- You want to centralize shared SQL calculations.
- You need logic that can be called from different queries or application consumers.

---

## 5. Difference Between View, Materialized View and Function

| Feature | View | Materialized View | Function |
|---|---|---|---|
| Definition | Saved SQL query | Saved query result | Reusable database logic |
| Stores query definition | Yes | Yes | Yes |
| Stores result physically | Generally no | Yes | Not inherently |
| Automatically reflects source changes | Generally yes | No, requires refresh | Depends on logic when executed |
| Accepts parameters | No, in standard PostgreSQL views | No, in standard PostgreSQL materialized views | Yes |
| Performs calculations | Yes | Yes | Yes |
| Returns data | Yes | Yes | Yes |
| Can contain reusable procedural logic | No, not as a procedural block | No | Yes |
| Performance | Depends on underlying query | Often faster for repeated reads | Depends on implementation |
| Refresh required | No | Yes | No stored-result refresh |
| Main purpose | Query abstraction | Read performance | Logic reuse |

---

## 6. Real-world example

### View

Suppose an application needs customer order details from multiple tables.

```sql
CREATE VIEW customer_order_details AS
SELECT
    c.name,
    o.id AS order_id,
    oi.product_name,
    oi.price
FROM customers c
JOIN orders o ON o.customer_id = c.id
JOIN order_items oi ON oi.order_id = o.id;
```

Purpose: Simplify and reuse the query.

### Materialized View

Suppose a dashboard repeatedly needs customer sales summaries.

```sql
CREATE MATERIALIZED VIEW customer_sales_summary AS
SELECT
    c.id,
    c.name,
    SUM(oi.price) AS total_sales
FROM customers c
JOIN orders o ON o.customer_id = c.id
JOIN order_items oi ON oi.order_id = o.id
GROUP BY c.id, c.name;
```

Purpose: Store an expensive aggregation result for faster repeated reads.

### Function

Suppose we need to calculate discounts.

```sql
CREATE FUNCTION calculate_discount(amount NUMERIC)
RETURNS NUMERIC
LANGUAGE SQL
AS $$
    SELECT amount * 0.10;
$$;
```

Purpose: Reuse a calculation or database-side logic.

---

## 7. Why use a Function if SQL can be written directly inside an API?

We do not necessarily need a database Function for every API query.

For example, in a NestJS backend, we can directly execute a SQL query using TypeORM:

```typescript
async getCustomerReport() {
  return this.dataSource.query(`
    SELECT
        c.id,
        c.name,
        COUNT(DISTINCT o.id) AS total_orders,
        SUM(oi.price) AS total_amount
    FROM customers c
    LEFT JOIN orders o ON o.customer_id = c.id
    LEFT JOIN order_items oi ON oi.order_id = o.id
    GROUP BY c.id, c.name
  `);
}
```

This is completely valid.

### Why create a Function?

If the same complex database logic is required by multiple APIs or applications, we can centralize it inside a Function instead of duplicating the SQL logic.

For example:

- Customer Dashboard API
- Admin Dashboard API
- Sales Report API
- Analytics API

All can call the same Function.

### Important

A Function is not mandatory just because an API joins multiple tables.

Use it when reusable or database-side logic justifies it.

Application-specific business logic should generally remain in the backend.

---

## 8. Interview-ready explanation

If an interviewer asks:

"What is the difference between View, Materialized View and Function?"

I would answer:

A View is basically a saved SQL query. It doesn't generally store the actual result physically. Whenever we query the View, the database executes the underlying query and returns the result based on the current data.

A Materialized View, on the other hand, stores the result of the query physically in the database. This can improve performance when we are dealing with expensive queries, multiple joins or aggregations. However, in PostgreSQL, we need to refresh the Materialized View to update its stored result when the underlying data changes.

A Function is different from both because it is a reusable block of logic inside the database. It can accept parameters, perform calculations, execute SQL or procedural logic, and return a value or result set.

So, I would use a View to simplify and reuse queries, a Materialized View to improve read performance for expensive queries, and a Function when I need reusable logic or parameterized operations inside the database.

---

## 9. Quick memory trick

- **View = Saved Query**
- **Materialized View = Stored Query Result**
- **Function = Reusable Logic**


# Database Indexing and B-Tree Index

## 1. What is an Index?

An index is a data structure that helps a database find records faster without checking every row in a table.

### Real-life Example

Imagine you have a book containing 1,000 pages.

If you want to find a particular topic, you could:
- Read every page one by one.
- Use the index at the end of the book to find the page number directly.

A database index works in a similar way.

Instead of searching every row in a table, the database can use an index to locate the required records more efficiently.

---

## 2. Why Do We Need Indexes?

Consider a `users` table:

| ID | Name | Email |
|---|---|---|
| 1 | Rahul | rahul@gmail.com |
| 2 | Amit | amit@gmail.com |
| 3 | Vipul | vipul@gmail.com |
| 4 | Neha | neha@gmail.com |
| 5 | Zara | zara@gmail.com |

Suppose we execute:

```sql
SELECT *
FROM users
WHERE email = 'vipul@gmail.com';
```

### Without an Index

The database may check records one by one:

1. Check Rahul's email.
2. Check Amit's email.
3. Check Vipul's email.
4. Match found!

This is called a Sequential Scan (or Table Scan).

For a large table, checking many rows can take more time.

### With an Index

We can create an index on the email column:

```sql
CREATE INDEX idx_users_email
ON users(email);
```

Now the database has an additional data structure that can help it locate the matching email without scanning every table row.

**Important:** An index does not guarantee that the database will always use it. The query planner decides whether using the index is efficient.

---

## 3. What is a B-Tree Index?

B-tree stands for Balanced Tree.

It is a data structure commonly used by databases to organize index entries and search them efficiently.

In PostgreSQL, B-tree is the default index type.

It is useful for:
- Equality searches (`=`)
- Range searches (`>`, `<`, `BETWEEN`)
- Sorting (`ORDER BY`)
- Checking minimum and maximum values

Example:

```sql
CREATE INDEX idx_users_email
ON users USING BTREE(email);
```

The following is also valid because B-tree is the default:

```sql
CREATE INDEX idx_users_email
ON users(email);
```

---

## 4. How Does a B-Tree Work?

Let's understand it using email addresses.

Suppose our table contains:

| ID | Email |
|---|---|
| 1 | rahul@gmail.com |
| 2 | amit@gmail.com |
| 3 | vipul@gmail.com |
| 4 | neha@gmail.com |
| 5 | zebra@gmail.com |

When we create an index on the email column, the database organizes the index entries according to their sorted order.

For understanding, imagine the sorted values are:

```text
amit@gmail.com
neha@gmail.com
rahul@gmail.com
vipul@gmail.com
zebra@gmail.com
```

The index maintains an ordering that helps the database navigate to the required value.

### Important B-Tree Components

**1. Root Page**

- The starting point of the tree.
- Helps the database decide which direction to follow.
- Contains navigation information.

**2. Internal Pages**

- Help the database navigate through the tree.
- Contain values used to decide which page to search next.

**3. Leaf Pages**

- Contain the actual index entries.
- These entries are associated with the corresponding table rows.

### Simplified Structure

```text
                ROOT
                 |
          Navigation Value
             /       \
            /         \
      LEFT PAGE     RIGHT PAGE
          |              |
       Smaller         Larger
       Values          Values
```

This is a simplified illustration. Real B-trees can have many levels and many entries per page.

---

## 5. How Does Searching Work in a B-Tree?

Suppose we execute:

```sql
SELECT *
FROM users
WHERE email = 'vipul@gmail.com';
```

The database uses the index to navigate towards the matching entry.

Conceptually:

1. Start at the root page.
2. Compare the requested email with the navigation value.
3. Decide which direction to follow.
4. Move to the appropriate page.
5. Continue searching until the matching index entry is found.
6. Use its row reference to retrieve the actual table record when necessary.

### Example

Suppose the root contains:

```text
rahul@gmail.com
```

We want to search for:

```text
vipul@gmail.com
```

Comparison:

```text
vipul@gmail.com > rahul@gmail.com
```

Therefore, follow the right branch in our simplified example.

Continue searching until the matching entry is found.

**The main idea:** The B-tree helps the database navigate towards the required value instead of checking every record.

---

## 6. How Are Duplicate Values Handled?

Suppose two users have the same email address:

| ID | Email |
|---|---|
| 3 | vipul@gmail.com |
| 6 | vipul@gmail.com |

If we create a normal index:

```sql
CREATE INDEX idx_users_email
ON users(email);
```

Both entries can exist in the index.

Conceptually, they can be represented as:

```text
vipul@gmail.com → Row 3
vipul@gmail.com → Row 6
```

The database keeps track of the corresponding table rows.

### What Happens When We Search?

```sql
SELECT *
FROM users
WHERE email = 'vipul@gmail.com';
```

Both matching records can be returned.

### Important Points

- A normal index allows duplicate values.
- Multiple table rows can have the same indexed value.
- The database can locate all matching entries.
- PostgreSQL uses row-location information to distinguish matching index entries.
- PostgreSQL also supports B-tree deduplication to store repeated index values more compactly when applicable.

---

## 7. Normal Index vs Unique Index

### Normal Index

```sql
CREATE INDEX idx_users_email
ON users(email);
```

Allows duplicate email values.

### Unique Index

```sql
CREATE UNIQUE INDEX idx_users_email_unique
ON users(email);
```

Prevents duplicate non-NULL email values.

For example:

| ID | Email |
|---|---|
| 1 | vipul@gmail.com |
| 2 | vipul@gmail.com |

This duplicate value would not be allowed when creating or maintaining a unique index.

PostgreSQL allows multiple NULL values in a normal unique index by default.

---

## 8. What Happens When We Insert New Records?

Suppose our index currently contains:

```text
amit@gmail.com
rahul@gmail.com
vipul@gmail.com
```

Now we insert:

```text
neha@gmail.com
```

The database maintains the sorted order of the index entries.

Conceptually:

```text
amit@gmail.com
neha@gmail.com
rahul@gmail.com
vipul@gmail.com
```

If an index page becomes full, PostgreSQL can split the page and adjust the tree structure.

This helps the B-tree remain balanced and efficient as more records are inserted.

---

## 9. Important Terms to Remember

| Term | Meaning |
|---|---|
| Index | Structure used to find records efficiently |
| B-Tree | Balanced tree data structure used for indexing |
| Root Page | Starting point of the tree |
| Internal Page | Helps navigate through the tree |
| Leaf Page | Contains index entries |
| Duplicate Index Values | Multiple rows with the same indexed value |
| Unique Index | Prevents duplicate indexed values |
| Sequential Scan | Checks table rows one by one |
| Index Scan | Uses an index to locate matching records |

---

## 10. Practical SQL Examples

### Create an Index

```sql
CREATE INDEX idx_users_email
ON users(email);
```

### Create a B-Tree Index Explicitly

```sql
CREATE INDEX idx_users_email
ON users USING BTREE(email);
```

### Search Using Email

```sql
SELECT *
FROM users
WHERE email = 'vipul@gmail.com';
```

### Create a Unique Index

```sql
CREATE UNIQUE INDEX idx_users_email_unique
ON users(email);
```

### Delete an Index

```sql
DROP INDEX idx_users_email;
```

### Check Query Execution

```sql
EXPLAIN ANALYZE
SELECT *
FROM users
WHERE email = 'vipul@gmail.com';
```

`EXPLAIN ANALYZE` helps us understand how PostgreSQL actually executes a query, including whether it uses an index or performs a sequential scan.

---

## 11. Interview Questions

**Q1. What is an index in a database?**

An index is a data structure that helps the database locate records faster without scanning the entire table.

**Q2. What is a B-tree index?**

A B-tree is a balanced tree structure that organizes index entries and allows efficient searching, sorting, and range queries.

**Q3. What is the difference between a root page and a leaf page?**

The root page helps navigate through the tree, whereas leaf pages contain the index entries associated with table rows.

**Q4. Can a normal index contain duplicate values?**

Yes. A normal index allows multiple rows to have the same indexed value. A unique index enforces uniqueness.

**Q5. What happens when we search for a duplicate value?**

The database can find multiple matching index entries and retrieve the corresponding table rows.

**Q6. Does creating an index always improve query performance?**

No. Indexes require additional storage and maintenance during INSERT, UPDATE, and DELETE operations. The query planner decides whether using an index is beneficial.

**Q7. Why is B-tree called a balanced tree?**

Because it maintains a balanced structure so that searches do not become unnecessarily deep as more entries are added.

---

## 12. Key Takeaways

1. An index helps the database find records efficiently.
2. B-tree is PostgreSQL's default index type.
3. B-tree organizes values in sorted order.
4. Root and internal pages help navigate the tree.
5. Leaf pages contain index entries.
6. Duplicate values are allowed in normal indexes.
7. Unique indexes enforce uniqueness.
8. Indexes improve some read queries but add storage and write overhead.
9. `EXPLAIN ANALYZE` helps us understand query execution.

**Next Topics to Learn:**

- Composite Index
- Index on Multiple Columns
- Index Selectivity
- Indexing Trade-offs
- When Indexes Become Inefficient



# SQL ORDER BY, LIMIT, OFFSET, GROUP BY and HAVING

## 1. Introduction

In SQL, different clauses are used to retrieve, filter, group, sort and limit records.

The most commonly used clauses are:

- `ORDER BY` - Sorts records.
- `LIMIT` - Restricts the number of records returned.
- `OFFSET` - Skips a specified number of records.
- `GROUP BY` - Groups records with matching values.
- `HAVING` - Filters grouped records.

These clauses are frequently used in backend APIs, dashboards, reports and pagination.

---

## 2. Sample Orders Table

Let's use the following table throughout this README.

### orders

| order_id | customer | city | amount |
|---|---|---|---:|
| 101 | Vipul | Bangalore | 500 |
| 102 | Rahul | Mumbai | 1200 |
| 103 | Vipul | Bangalore | 800 |
| 104 | Amit | Delhi | 700 |
| 105 | Rahul | Mumbai | 300 |
| 106 | Amit | Delhi | 1500 |
| 107 | Neha | Bangalore | 900 |
| 108 | Neha | Bangalore | 200 |

---

# 3. ORDER BY

## What is ORDER BY?

`ORDER BY` is used to sort the records returned by a SQL query.

Records can be sorted in:

- Ascending order (`ASC`)
- Descending order (`DESC`)

### Ascending Order

```sql
SELECT *
FROM orders
ORDER BY amount ASC;
```

`ASC` sorts values from smallest to largest.

| order_id | amount |
|---|---:|
| 108 | 200 |
| 105 | 300 |
| 101 | 500 |
| 104 | 700 |
| 103 | 800 |
| 107 | 900 |
| 102 | 1200 |
| 106 | 1500 |

### Descending Order

```sql
SELECT *
FROM orders
ORDER BY amount DESC;
```

`DESC` sorts values from largest to smallest.

| order_id | amount |
|---|---:|
| 106 | 1500 |
| 102 | 1200 |
| 107 | 900 |
| 103 | 800 |
| 104 | 700 |
| 101 | 500 |
| 105 | 300 |
| 108 | 200 |

### ASC vs DESC

| Keyword | Meaning |
|---|---|
| ASC | Ascending order |
| DESC | Descending order |

If neither is specified, ascending order is the default.

### Sorting by Multiple Columns

```sql
SELECT *
FROM orders
ORDER BY city ASC, amount DESC;
```

This query:

1. Sorts records by city alphabetically.
2. Within each city, sorts orders from highest amount to lowest.

### Why do we use ORDER BY?

- Fetch latest records first.
- Sort products by price.
- Sort employees alphabetically.
- Sort transactions by date.
- Display highest-value orders first.

---

# 4. LIMIT

## What is LIMIT?

`LIMIT` restricts the number of rows returned by a query.

Suppose our table contains 8 records, but we only want 3 records.

```sql
SELECT *
FROM orders
LIMIT 3;
```

The database returns only 3 records.

### LIMIT with ORDER BY

```sql
SELECT *
FROM orders
ORDER BY amount DESC
LIMIT 3;
```

This query returns the three highest-amount orders.

| order_id | amount |
|---|---:|
| 106 | 1500 |
| 102 | 1200 |
| 107 | 900 |

### Important

Without `ORDER BY`, the database does not guarantee which rows will be returned by `LIMIT`.

Therefore, when retrieving a specific subset of records, using `ORDER BY` is generally important.

---

# 5. OFFSET

## What is OFFSET?

`OFFSET` tells the database how many rows to skip before returning the results.

### Example

```sql
SELECT *
FROM orders
OFFSET 3;
```

The database skips the first 3 rows and returns the remaining rows.

Conceptually:

| Record | Status |
|---|---|
| Order 101 | Skipped |
| Order 102 | Skipped |
| Order 103 | Skipped |
| Order 104 | Returned |
| Order 105 | Returned |
| Order 106 | Returned |
| Order 107 | Returned |
| Order 108 | Returned |

### OFFSET with ORDER BY

```sql
SELECT *
FROM orders
ORDER BY order_id ASC
OFFSET 3;
```

The database sorts the results by order ID and skips the first 3 records.

---

# 6. LIMIT and OFFSET Together

LIMIT and OFFSET are commonly used for pagination.

Pagination means retrieving records in smaller batches instead of fetching all records at once.

For example, suppose an application has 1,000 orders.

Instead of fetching all 1,000 records, we fetch 10 records per page.

### Page 1

```sql
SELECT *
FROM orders
ORDER BY order_id ASC
LIMIT 10 OFFSET 0;
```

- LIMIT = 10
- OFFSET = 0

Returns the first 10 records.

### Page 2

```sql
SELECT *
FROM orders
ORDER BY order_id ASC
LIMIT 10 OFFSET 10;
```

- LIMIT = 10
- OFFSET = 10

Skips the first 10 records and returns the next 10.

### Page 3

```sql
SELECT *
FROM orders
ORDER BY order_id ASC
LIMIT 10 OFFSET 20;
```

- LIMIT = 10
- OFFSET = 20

Skips the first 20 records and returns the next 10.

### Pagination Formula

```text
OFFSET = (Page Number - 1) * Page Size
```

Example:

```text
Page Number = 3
Page Size = 10

OFFSET = (3 - 1) * 10

OFFSET = 20
```

| Page | Page Size | OFFSET |
|---|---:|---:|
| 1 | 10 | 0 |
| 2 | 10 | 10 |
| 3 | 10 | 20 |
| 4 | 10 | 30 |
| 5 | 10 | 40 |

---

# 7. Pagination in Backend APIs

Suppose a frontend sends:

```text
GET /orders?page=3&limit=10
```

The backend receives:

- Page = 3
- Limit = 10

The backend calculates:

```typescript
const page = 3;
const limit = 10;

const offset = (page - 1) * limit;
```

The result:

```text
offset = 20
```

The SQL query becomes:

```sql
SELECT *
FROM orders
ORDER BY order_id ASC
LIMIT 10 OFFSET 20;
```

## NestJS Pagination Example

```typescript
async findOrders(page: number, limit: number) {
  const offset = (page - 1) * limit;

  return this.orderRepository.find({
    skip: offset,
    take: limit,
    order: {
      id: 'ASC',
    },
  });
}
```

In TypeORM:

- `skip` generally corresponds to OFFSET.
- `take` generally corresponds to LIMIT.

### Why is Pagination Important?

- Avoids returning too many records in a single API response.
- Reduces the amount of data transferred.
- Improves frontend loading experience.
- Makes large data sets easier to navigate.

---

# 8. GROUP BY

## What is GROUP BY?

`GROUP BY` groups records that have the same values in one or more columns.

It is commonly used with aggregate functions.

### Example

Suppose we want to calculate the total sales generated by each city.

```sql
SELECT city, SUM(amount) AS total_amount
FROM orders
GROUP BY city;
```

### What happens?

The database:

1. Reads the records.
2. Groups records having the same city.
3. Calculates the total amount for each city.
4. Returns one row per city.

### Result

| city | total_amount |
|---|---:|
| Bangalore | 2400 |
| Mumbai | 1500 |
| Delhi | 2200 |

### Why use GROUP BY?

Instead of getting individual orders, we get summarized information for each group.

For example:

- Total sales per city.
- Number of orders per customer.
- Average salary per department.
- Total revenue per product category.

---

# 9. Aggregate Functions

Aggregate functions perform calculations on multiple rows.

| Function | Purpose |
|---|---|
| COUNT() | Counts records |
| SUM() | Calculates total |
| AVG() | Calculates average |
| MAX() | Finds maximum |
| MIN() | Finds minimum |

## COUNT

Count orders per city:

```sql
SELECT city, COUNT(*) AS total_orders
FROM orders
GROUP BY city;
```

| city | total_orders |
|---|---:|
| Bangalore | 4 |
| Mumbai | 2 |
| Delhi | 2 |

## SUM

Calculate total sales per city:

```sql
SELECT city, SUM(amount) AS total_amount
FROM orders
GROUP BY city;
```

## AVG

Calculate the average order amount per city:

```sql
SELECT city, AVG(amount) AS average_amount
FROM orders
GROUP BY city;
```

## MAX

Find the highest order amount per city:

```sql
SELECT city, MAX(amount) AS highest_order
FROM orders
GROUP BY city;
```

## MIN

Find the lowest order amount per city:

```sql
SELECT city, MIN(amount) AS lowest_order
FROM orders
GROUP BY city;
```

---

# 10. WHERE with GROUP BY

WHERE filters individual rows before grouping.

### Example

Suppose we want to calculate total sales per city, but only for orders above 500.

```sql
SELECT city, SUM(amount) AS total_amount
FROM orders
WHERE amount > 500
GROUP BY city;
```

### Processing

1. WHERE removes orders whose amount is 500 or less.
2. GROUP BY groups the remaining records by city.
3. SUM calculates the total amount for each city.

### Important

WHERE filters individual records before grouping.

---

# 11. HAVING

## What is HAVING?

HAVING filters groups created using GROUP BY.

### Example

Suppose we want to find cities where total sales exceed 2,000.

```sql
SELECT city, SUM(amount) AS total_amount
FROM orders
GROUP BY city
HAVING SUM(amount) > 2000;
```

### Result

| city | total_amount |
|---|---:|
| Bangalore | 2400 |
| Delhi | 2200 |

Mumbai is excluded because its total sales are 1,500.

### WHERE vs HAVING

| WHERE | HAVING |
|---|---|
| Filters individual rows | Filters groups |
| Applied before grouping | Applied after grouping |
| Filters normal column values | Commonly filters aggregate results |
| `WHERE amount > 500` | `HAVING SUM(amount) > 2000` |

### Example Using Both

```sql
SELECT city, SUM(amount) AS total_amount
FROM orders
WHERE amount > 300
GROUP BY city
HAVING SUM(amount) > 1000;
```

This query:

1. Removes orders with amounts of 300 or less.
2. Groups the remaining orders by city.
3. Calculates total sales per city.
4. Removes groups whose total sales are 1,000 or less.

---

# 12. SQL Logical Execution Order

SQL is written in one order, but its logical processing order is different.

### SQL Query

```sql
SELECT city, SUM(amount) AS total_sales
FROM orders
WHERE amount > 300
GROUP BY city
HAVING SUM(amount) > 1000
ORDER BY total_sales DESC
LIMIT 2
OFFSET 0;
```

### Logical Execution Sequence

| Sequence | Clause | Purpose |
|---|---|---|
| 1 | FROM | Identify source table |
| 2 | WHERE | Filter individual rows |
| 3 | GROUP BY | Group records |
| 4 | HAVING | Filter groups |
| 5 | SELECT | Select and calculate output |
| 6 | ORDER BY | Sort the output |
| 7 | LIMIT | Restrict the number of rows |
| 8 | OFFSET | Skip rows |

### Visual Flow

```text
FROM
  |
  v
WHERE
  |
  v
GROUP BY
  |
  v
HAVING
  |
  v
SELECT
  |
  v
ORDER BY
  |
  v
LIMIT
  |
  v
OFFSET
```

This is the logical processing sequence for understanding SELECT queries. The database optimizer may execute operations differently physically.

---

# 13. Complete Practical Example

```sql
SELECT city, SUM(amount) AS total_sales
FROM orders
WHERE amount > 300
GROUP BY city
HAVING SUM(amount) > 1000
ORDER BY total_sales DESC
LIMIT 2
OFFSET 0;
```

### Step 1: FROM

Read records from the orders table.

### Step 2: WHERE

Remove orders whose amount is 300 or less.

### Step 3: GROUP BY

Group the remaining records by city.

### Step 4: Calculate SUM

Calculate total sales for each city.

### Step 5: HAVING

Keep only groups whose total sales exceed 1,000.

### Step 6: SELECT

Return city and total_sales.

### Step 7: ORDER BY

Sort the cities from highest sales to lowest.

### Step 8: LIMIT

Return only two records.

### Step 9: OFFSET

Skip zero records.

### Final Result

| city | total_sales |
|---|---:|
| Delhi | 2200 |
| Bangalore | 1700 |

---

# 14. Important Interview Questions

### Q1. What is the difference between LIMIT and OFFSET?

LIMIT restricts how many rows are returned, whereas OFFSET specifies how many rows to skip before returning the results.

### Q2. Why is ORDER BY important when using LIMIT?

Without ORDER BY, the database does not guarantee which rows will be returned. ORDER BY makes the result ordering explicit.

### Q3. What is GROUP BY?

GROUP BY combines records having the same values in specified columns and is commonly used with aggregate functions.

### Q4. What is the difference between WHERE and HAVING?

WHERE filters individual rows before grouping, while HAVING filters groups after GROUP BY.

### Q5. What is pagination?

Pagination retrieves records in smaller batches instead of fetching an entire data set at once.

### Q6. How do you calculate OFFSET?

```text
OFFSET = (Page Number - 1) * Page Size
```

### Q7. Why can large OFFSET values become inefficient?

The database may need to process and skip many preceding rows before returning the requested page. This can become expensive for deep pagination.

### Q8. What is an alternative to OFFSET pagination?

Keyset pagination, also called cursor pagination, uses the last seen ordering value or values to fetch the next page.

### Q9. Can GROUP BY be used without aggregate functions?

Yes. It can group rows by distinct combinations of specified columns, though DISTINCT may be more appropriate for some queries.

### Q10. What is the logical SQL execution order?

FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT → OFFSET.

---

# 15. Key Takeaways

- ORDER BY sorts records.
- ASC sorts from smallest to largest.
- DESC sorts from largest to smallest.
- LIMIT restricts the number of returned records.
- OFFSET skips a specified number of records.
- LIMIT and OFFSET are commonly used for pagination.
- GROUP BY groups records with matching values.
- Aggregate functions calculate values across groups.
- WHERE filters rows before grouping.
- HAVING filters groups after grouping.
- ORDER BY should generally be used when predictable ordering is required.
- Large OFFSET values can become inefficient.
- Keyset pagination can be a better approach for deep pagination.

## Next Topics

- SQL JOINs
- INNER JOIN
- LEFT JOIN
- RIGHT JOIN
- FULL OUTER JOIN
- JOINs with multiple tables
- Indexes on JOIN columns

# SQL NULL Handling: COALESCE, NULLIF & ISNULL

## 1. Understanding NULL

`NULL` represents a missing, unknown, or unavailable value in a database.

It is different from:

- `0` – a numeric value
- `''` – an empty string
- `'NULL'` – a string containing the word NULL

Example:

| employee_name | salary |
|---|---:|
| Rahul | 50000 |
| Amit | NULL |
| Priya | 0 |

Here:
- Rahul has a salary of 50000.
- Amit's salary is unknown or missing.
- Priya's salary is explicitly 0.

---

# 2. COALESCE()

## Definition

`COALESCE()` returns the first non-NULL value from a list of expressions.

## Syntax

```sql
COALESCE(value1, value2, value3, ...)
```

## Example

```sql
SELECT COALESCE(NULL, NULL, 100, 200);
```

Output:

```text
100
```

It checks values from left to right and returns the first value that is not NULL.

## Example: Replacing NULL with 0

```sql
SELECT
    employee_name,
    COALESCE(salary, 0) AS salary
FROM employees;
```

If salary is NULL, it returns 0.

## Example: Multiple fallback values

```sql
SELECT
    employee_name,
    COALESCE(phone, alternate_phone, emergency_phone, 'Not Available') AS contact
FROM employees;
```

It checks:

1. Primary phone
2. Alternate phone
3. Emergency phone
4. Default text

It returns the first available value.

## Common Use Cases

- Replacing NULL with default values.
- Handling missing data after LEFT JOIN.
- Providing fallback values.
- Handling data in reporting and dashboards.
- Selecting values from multiple columns.

---

# 3. NULLIF()

## Definition

`NULLIF()` compares two expressions.

If both expressions are equal, it returns NULL.

If they are different, it returns the first expression.

## Syntax

```sql
NULLIF(expression1, expression2)
```

## Examples

```sql
SELECT NULLIF(10, 10);
```

Output:

```text
NULL
```

```sql
SELECT NULLIF(10, 20);
```

Output:

```text
10
```

| Expression | Output |
|---|---|
| NULLIF(10, 10) | NULL |
| NULLIF(10, 20) | 10 |
| NULLIF(0, 0) | NULL |
| NULLIF('A', 'A') | NULL |
| NULLIF('A', 'B') | A |

## Use Case: Preventing division by zero

Without NULLIF:

```sql
SELECT current_sales / previous_sales
FROM sales;
```

If previous_sales is 0, a division-by-zero error may occur.

Using NULLIF:

```sql
SELECT
    current_sales / NULLIF(previous_sales, 0) AS growth
FROM sales;
```

When previous_sales is 0:

```sql
NULLIF(0, 0)
```

Returns NULL.

The calculation becomes division by NULL instead of division by zero.

## Common Use Cases

- Preventing division-by-zero errors.
- Converting zero into NULL.
- Removing unwanted values from calculations.
- Comparing values and returning NULL when they match.

---

# 4. ISNULL()

## Definition

In SQL Server, `ISNULL()` replaces a NULL value with a specified replacement value.

## Syntax

```sql
ISNULL(expression, replacement_value)
```

## Example

```sql
SELECT ISNULL(NULL, 100);
```

Output:

```text
100
```

## Example: Salary

```sql
SELECT
    employee_name,
    ISNULL(salary, 0) AS salary
FROM employees;
```

If salary is NULL, it returns 0.

| employee_name | salary |
|---|---:|
| Rahul | 50000 |
| Amit | 0 |
| Priya | 45000 |

## Common Use Cases

- Replacing NULL values.
- Providing default values.
- Handling missing values in SQL Server queries.
- Formatting data for reports.

**Note:** `ISNULL()` behaves differently across database systems. In SQL Server, it takes two arguments for replacement. In MySQL, `ISNULL(expression)` checks whether an expression is NULL and returns a boolean result. In PostgreSQL, use COALESCE for NULL replacement.

---

# 5. Difference Between COALESCE, NULLIF, and ISNULL

| Function | Purpose | Example | Output |
|---|---|---|---|
| COALESCE | Returns the first non-NULL value | COALESCE(NULL, 10, 20) | 10 |
| NULLIF | Returns NULL if two values are equal | NULLIF(10, 10) | NULL |
| ISNULL (SQL Server) | Replaces NULL with a specified value | ISNULL(NULL, 10) | 10 |

## Remember

- COALESCE = First non-NULL value.
- NULLIF = NULL if values are equal.
- ISNULL = Replace NULL (SQL Server).

---

# 6. Combining COALESCE and NULLIF

These functions can be used together.

```sql
SELECT
    COALESCE(NULLIF(amount, 0), 100) AS final_amount
FROM payments;
```

How it works:

1. NULLIF(amount, 0) converts amount to NULL if amount is 0.
2. COALESCE checks the resulting value.
3. If it is NULL, COALESCE returns 100.
4. Otherwise, it returns the original amount.

| amount | NULLIF(amount, 0) | Final result |
|---:|---:|---:|
| 500 | 500 | 500 |
| 0 | NULL | 100 |
| NULL | NULL | 100 |

---

# 7. Interview Questions

## Q1. What is COALESCE?

COALESCE returns the first non-NULL value from a list of expressions. It is used for handling NULL values and providing fallback values.

## Q2. What is NULLIF?

NULLIF compares two expressions. If both are equal, it returns NULL. Otherwise, it returns the first expression.

## Q3. How can NULLIF prevent division by zero?

NULLIF converts a denominator of zero into NULL. Dividing by NULL avoids the division-by-zero error.

```sql
SELECT amount / NULLIF(quantity, 0)
FROM sales;
```

## Q4. What is ISNULL?

In SQL Server, ISNULL replaces a NULL value with a specified replacement value.

## Q5. What is the difference between COALESCE and ISNULL?

COALESCE can accept multiple expressions and returns the first non-NULL value. SQL Server ISNULL accepts two arguments and replaces NULL with the second argument.

COALESCE is also supported across several SQL database systems, although behavior and typing rules can differ.

## Q6. Can COALESCE replace NULL after a LEFT JOIN?

Yes.

```sql
SELECT
    e.employee_name,
    COALESCE(d.department_name, 'Not Assigned') AS department
FROM employees e
LEFT JOIN departments d
    ON e.department_id = d.id;
```

If no matching department exists, department_name will be NULL and COALESCE replaces it with 'Not Assigned'.

---

# 8. Quick Revision

| Function | Remember |
|---|---|
| COALESCE | First non-NULL value |
| NULLIF | NULL when both values are equal |
| ISNULL | Replace NULL (SQL Server) |
| NULL | Missing or unknown value |
| LEFT JOIN | Can produce NULL for unmatched rows |
| NULLIF(x, 0) | Useful for preventing division by zero |

These functions are commonly used in real-world SQL queries, backend APIs, dashboards, data processing, and interviews.


# SQL Subqueries & Correlated Subqueries

## 1. What is a Subquery?

A subquery is a SQL query nested inside another SQL query.

It is also known as:

- Inner query
- Nested query

The query containing the subquery is called the outer query.

### Syntax

```sql
SELECT column_name
FROM table_name
WHERE column_name = (
    SELECT column_name
    FROM another_table
);
```

---

# 2. Types of Subqueries

## A. Scalar Subquery

A scalar subquery returns a single value (one row and one column).

### Example: Find employees earning more than the average salary.

```sql
SELECT name, salary
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);
```

The inner query calculates the average salary.

The outer query retrieves employees whose salary is greater than that average.

### Common operators

- =
- >
- <
- >=
- <=
- <>

---

## B. Subquery using IN

`IN` is used when a subquery returns multiple values.

### Example: Find employees working in IT or HR.

```sql
SELECT name, department_id
FROM employees
WHERE department_id IN (
    SELECT id
    FROM departments
    WHERE department_name IN ('IT', 'HR')
);
```

The inner query returns department IDs.

The outer query finds employees whose department ID matches any of those IDs.

### Use cases

- Matching multiple values.
- Filtering based on another table.
- Finding rows belonging to a specific group.

---

## C. Subquery using EXISTS

`EXISTS` checks whether a subquery returns at least one row.

### Example: Find departments having employees.

```sql
SELECT d.id, d.department_name
FROM departments d
WHERE EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.department_id = d.id
);
```

If the subquery returns at least one matching row, EXISTS evaluates to TRUE.

### Use cases

- Checking whether related records exist.
- Filtering rows based on relationships.
- Avoiding unnecessary retrieval of related values.

---

## D. Subquery inside FROM

A subquery inside FROM creates a derived table.

### Example: Find departments with average salary greater than 60000.

```sql
SELECT *
FROM (
    SELECT
        department_id,
        AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department_id
) AS department_salary
WHERE avg_salary > 60000;
```

The inner query calculates the average salary for each department.

The outer query filters the calculated averages.

### Use cases

- Filtering aggregated results.
- Creating temporary result sets.
- Breaking complex queries into logical steps.

---

# 3. What is a Correlated Subquery?

A correlated subquery is a subquery that references a column from the outer query.

Unlike an independent subquery, it depends on the outer query's current row.

### Example

```sql
SELECT
    e.name,
    e.salary,
    e.department_id
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

The inner query references:

```sql
e.department_id
```

This column belongs to the outer query.

Therefore, the subquery is correlated.

---

# 4. Understanding Correlated Subqueries

Suppose we have:

| id | name | salary | department_id |
|---|---|---:|---:|
| 1 | Rahul | 50000 | 1 |
| 2 | Amit | 70000 | 1 |
| 3 | Priya | 60000 | 2 |
| 4 | Sneha | 90000 | 2 |
| 5 | Karan | 40000 | 3 |

We want employees whose salaries are higher than their department's average salary.

### Conceptual process

1. Consider an employee from the outer query.
2. Identify that employee's department.
3. Calculate the average salary for that department.
4. Compare the employee's salary against that average.
5. Return the employee if the condition is true.

### Result

| name | salary | department_id |
|---|---:|---:|
| Amit | 70000 | 1 |
| Sneha | 90000 | 2 |

The database optimizer may optimize this execution, so the inner query is not necessarily physically executed once per outer row.

---

# 5. Real-world Correlated Subquery Examples

## Example 1: Find the highest-paid employee in each department.

```sql
SELECT
    e.name,
    e.salary,
    e.department_id
FROM employees e
WHERE e.salary = (
    SELECT MAX(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

This calculates the maximum salary for each employee's department.

Employees matching the department's maximum salary are returned.

---

## Example 2: Find departments that have employees.

```sql
SELECT d.id, d.department_name
FROM departments d
WHERE EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.department_id = d.id
);
```

---

## Example 3: Find departments with no employees.

```sql
SELECT d.id, d.department_name
FROM departments d
WHERE NOT EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.department_id = d.id
);
```

NOT EXISTS returns departments for which no matching employee exists.

---

## Example 4: Find employees earning more than their department's average salary.

```sql
SELECT e.name, e.salary, e.department_id
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

---

# 6. Subquery vs Correlated Subquery

| Feature | Subquery | Correlated Subquery |
|---|---|---|
| Definition | Query inside another query | Query dependent on outer query |
| Outer column reference | Not required | Required |
| Independent execution | Can often be evaluated independently | Conceptually depends on outer row |
| Example | Global average salary | Department-specific average salary |
| Complexity | Often simpler | Often more complex |

---

# 7. Subquery vs JOIN vs Window Function

### Correlated subquery

```sql
SELECT e.name, e.salary, e.department_id
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

### JOIN

```sql
SELECT
    e.name,
    e.salary,
    e.department_id
FROM employees e
JOIN (
    SELECT
        department_id,
        AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department_id
) d
    ON d.department_id = e.department_id
WHERE e.salary > d.avg_salary;
```

### Window function

```sql
SELECT name, salary, department_id
FROM (
    SELECT
        name,
        salary,
        department_id,
        AVG(salary) OVER (PARTITION BY department_id) AS avg_salary
    FROM employees
) t
WHERE salary > avg_salary;
```

| Approach | Use |
|---|---|
| Correlated subquery | Row-specific comparison |
| JOIN | Combining tables and derived results |
| Window function | Group calculations while preserving rows |

---

# 8. Common Mistakes

## Mistake 1: Scalar subquery returning multiple rows

```sql
SELECT *
FROM employees
WHERE salary = (
    SELECT salary
    FROM employees
    WHERE department_id = 1
);
```

This may fail because the subquery can return multiple rows.

Use IN when multiple values are expected:

```sql
SELECT *
FROM employees
WHERE salary IN (
    SELECT salary
    FROM employees
    WHERE department_id = 1
);
```

## Mistake 2: NOT IN with NULL

If a subquery used with NOT IN returns NULL, the result may be unexpected.

Consider NOT EXISTS as an alternative.

## Mistake 3: Assuming correlated subqueries are always slow

Correlated subqueries can be optimized by the database engine.

Always evaluate the execution plan and actual performance.

---

# 9. Interview Questions

### Q1. What is a subquery?

A subquery is a query nested inside another SQL query. It is used to retrieve or calculate information that the outer query uses.

### Q2. What is a correlated subquery?

A correlated subquery references a column from the outer query. Its result depends on the outer query's row.

### Q3. What is the difference between a subquery and a correlated subquery?

A regular subquery can often be evaluated independently, while a correlated subquery depends on a value from the outer query.

### Q4. What is EXISTS?

EXISTS checks whether the subquery returns at least one row.

### Q5. What is NOT EXISTS?

NOT EXISTS checks whether the subquery returns no matching rows.

### Q6. What is a scalar subquery?

A scalar subquery returns a single value, one row and one column.

### Q7. Can subqueries be used in the FROM clause?

Yes. They can be used as derived tables.

### Q8. Are correlated subqueries slow?

Not always. The query optimizer may transform and optimize them. Performance depends on the query, indexes, data size, database engine, and execution plan.

### Q9. When should you use a correlated subquery?

When a condition or calculation needs to be evaluated relative to a row from the outer query, such as comparing an employee's salary to their department's average salary.

### Q10. Can correlated subqueries be replaced with joins?

Many correlated subqueries can be rewritten using JOINs, aggregation, or window functions, but the best approach depends on the requirement and execution plan.

---

# 10. Quick Revision

| Concept | Meaning |
|---|---|
| Subquery | Query inside another query |
| Inner query | Query inside the outer query |
| Outer query | Query that uses the inner query's result |
| Scalar subquery | Returns one value |
| IN subquery | Checks against multiple possible values |
| EXISTS | Checks whether rows exist |
| NOT EXISTS | Checks whether rows do not exist |
| Derived table | Subquery inside FROM |
| Correlated subquery | Inner query references the outer query |
| JOIN | Combines rows from multiple tables |
| Window function | Calculates across a group without collapsing rows |

## Remember

- Subquery = Query inside query.
- Correlated subquery = Inner query depends on outer query.
- IN = Match against a list.
- EXISTS = Check whether matching records exist.
- NOT EXISTS = Check whether matching records don't exist.
- Scalar subquery = One value.
- Derived table = Subquery in FROM.

# PostgreSQL FDW (Foreign Data Wrapper)

## 1. What is PostgreSQL FDW?

**FDW (Foreign Data Wrapper)** is a PostgreSQL feature that allows us to access data stored in an external database or data source using SQL, as if that data were available in our own database.

FDW acts as a bridge between PostgreSQL and an external data source.

Instead of copying remote data into our database, we can access it through Foreign Tables.

### Simple Example

Suppose we have two PostgreSQL databases:

**Database A (Application Database)**
- `projects`
- `clients`

**Database B (HR Database)**
- `employees`
- `departments`

If we want to fetch project information along with employee details, FDW allows us to query data from both databases using a single SQL query.

---

## 2. Why do we use FDW?

Without FDW, we might need to:

- Create an API in the remote application.
- Call the API from our backend.
- Transfer data between databases manually.
- Maintain duplicate copies of data.

With FDW, we can access remote tables directly through SQL.

### Use Cases

- Accessing data from another PostgreSQL database.
- Reporting across multiple databases.
- Integrating data from different systems.
- Joining local and remote tables.
- Avoiding unnecessary data duplication.

---

## 3. How FDW Works

The flow is:

1. Local PostgreSQL receives the SQL query.
2. PostgreSQL identifies the foreign table.
3. FDW communicates with the remote database.
4. The remote database processes the request.
5. Results are returned to the local PostgreSQL database.

The remote data is not normally copied into the local database simply by creating a foreign table.

---

## 4. PostgreSQL FDW Setup

We will connect:

| | Local Database | Remote Database |
|---|---|---|
| Host | localhost | 192.168.1.100 |
| Database | app_db | hr_db |
| Table | projects | employees |

### Step 1: Enable the FDW Extension

```sql
CREATE EXTENSION IF NOT EXISTS postgres_fdw;
```

This enables the PostgreSQL Foreign Data Wrapper functionality.

### Step 2: Create a Foreign Server

```sql
CREATE SERVER hr_server
FOREIGN DATA WRAPPER postgres_fdw
OPTIONS (
    host '192.168.1.100',
    port '5432',
    dbname 'hr_db'
);
```

A Foreign Server defines the connection information for the remote database.

### Step 3: Create User Mapping

```sql
CREATE USER MAPPING FOR postgres
SERVER hr_server
OPTIONS (
    user 'hr_user',
    password 'your_password'
);
```

A User Mapping defines which remote credentials PostgreSQL should use to connect to the external database.

### Step 4: Import Foreign Tables

```sql
IMPORT FOREIGN SCHEMA public
FROM SERVER hr_server
INTO public;
```

This imports foreign table definitions from the remote database schema.

We can also import only selected tables:

```sql
IMPORT FOREIGN SCHEMA public
LIMIT TO (employees, departments)
FROM SERVER hr_server
INTO public;
```

### Step 5: Query the Foreign Table

```sql
SELECT *
FROM employees;
```

PostgreSQL accesses the remote table through the FDW.

---

## 5. Joining Local and Foreign Tables

Suppose:

- `projects` is a local table.
- `employees` is a foreign table.

We can join both tables:

```sql
SELECT
    p.project_name,
    e.employee_name
FROM projects p
JOIN employees e
    ON p.employee_id = e.employee_id;
```

We can use:

- INNER JOIN
- LEFT JOIN
- RIGHT JOIN
- Other SQL operations supported by PostgreSQL and the FDW

---

## 6. Local Table vs Foreign Table

| Feature | Local Table | Foreign Table |
|---|---|---|
| Data stored locally | Yes | No, normally |
| Data stored remotely | No | Yes, in the external source |
| Query using SQL | Yes | Yes |
| Join with local tables | Yes | Yes |
| Data automatically copied | No | No |
| Remote database connection | Not required | Required when accessing remote data |

---

## 7. FDW vs API vs Replication

| Feature | FDW | API | Replication |
|---|---|---|---|
| Access remote data | SQL-based | HTTP/API-based | Local copied data |
| Data copied | Normally no | Depends | Yes |
| SQL joins across sources | Supported | Application-managed | Supported after replication |
| Remote data access | Query time | API request time | Depends on synchronization |
| Main purpose | Database integration | Application integration | Data synchronization |

---

## 8. FDW vs dblink

Both `dblink` and `postgres_fdw` allow PostgreSQL to access data from remote PostgreSQL databases.

### dblink

- Uses explicit remote SQL queries.
- Less transparent integration.
- Requires manually managing query calls.

### postgres_fdw

- Provides foreign tables.
- Allows remote tables to be queried more naturally.
- Integrates with PostgreSQL query planning.
- Generally preferred for foreign-table-based integration.

---

## 9. Performance Considerations

FDW does not mean every query will be fast.

Performance depends on:

- Network latency.
- Remote database performance.
- Amount of data retrieved.
- Query complexity.
- Whether query conditions can be pushed down to the remote server.
- Remote indexes.
- Join strategy.

### Good Practice

Filter remote data whenever possible.

Instead of:

```sql
SELECT *
FROM employees;
```

Prefer:

```sql
SELECT *
FROM employees
WHERE department_id = 10;
```

The PostgreSQL planner may push suitable filters to the remote database, reducing the amount of data transferred.

---

## 10. When Should We Use FDW?

Use FDW when:

- We need to access data from another PostgreSQL database.
- We need SQL-based integration between databases.
- We want to query remote data without building an API for every query.
- We need reporting across different databases.
- We want to avoid maintaining unnecessary duplicate data.

Avoid relying on FDW as the primary solution when:

- The query requires huge amounts of remote data frequently.
- Network latency is significant.
- The workload requires extremely low latency.
- A dedicated data warehouse or replication architecture is more suitable.
- The remote database cannot reliably handle the additional query load.

---

## 11. Interview Questions

### Q1. What is PostgreSQL FDW?

FDW stands for Foreign Data Wrapper. It allows PostgreSQL to access external data sources through foreign tables and query them using SQL.

### Q2. Does FDW copy the remote data?

No. Creating a foreign table does not normally copy the remote data. It provides a way to access the data from its source.

### Q3. Can we join local and foreign tables?

Yes. PostgreSQL allows us to join local tables and foreign tables using SQL JOIN operations.

### Q4. What is a Foreign Server?

A Foreign Server is a PostgreSQL object that defines the connection information for an external data source.

### Q5. What is User Mapping?

User Mapping specifies the credentials or user identity used when accessing the remote data source.

### Q6. What is `postgres_fdw`?

`postgres_fdw` is a PostgreSQL extension that allows us to access tables stored in external PostgreSQL servers.

### Q7. What is the difference between FDW and replication?

FDW accesses data from the remote source when queries are executed, while replication maintains copies of data in another database or system.

### Q8. Can we INSERT, UPDATE, and DELETE using FDW?

Yes, `postgres_fdw` supports operations such as INSERT, UPDATE, and DELETE, provided the remote user has the required permissions and the operation is supported.

### Q9. What are the disadvantages of FDW?

- Network dependency.
- Remote database dependency.
- Query performance can be affected by latency.
- Complex queries may transfer large amounts of data.
- Remote database load can increase.

### Q10. Is FDW suitable for microservices?

It can be useful in specific integration or reporting scenarios, but it can introduce database coupling between services. In a microservices architecture, APIs, events, or data replication may be preferable when services need to remain independently managed.

---

## 12. Interview Summary

> PostgreSQL FDW, or Foreign Data Wrapper, allows us to access external database tables as foreign tables in our local PostgreSQL database. We can query and join remote tables with local tables using SQL without necessarily copying the data. It is useful for reporting, database integration, and accessing external data, but we need to consider network latency, remote database load, and query performance.


# SQL Query Optimization Techniques

## 1. What is Query Optimization?

Query optimization is the process of improving SQL queries so they execute efficiently.

The goal is to reduce:

- Query execution time
- CPU usage
- Memory consumption
- Disk I/O
- Unnecessary data retrieval
- Database workload

Query optimization doesn't mean simply writing fewer lines of SQL. It means reducing unnecessary work performed by the database.

---

## 2. Indexing

Indexes help PostgreSQL find rows efficiently without necessarily scanning the entire table.

### Example

```sql
SELECT *
FROM employees
WHERE email = 'vipul@example.com';
```

Create an index:

```sql
CREATE INDEX idx_employees_email
ON employees(email);
```

### Indexes are commonly useful for:

- WHERE conditions
- JOIN conditions
- ORDER BY
- Certain GROUP BY operations

### Important

Indexes aren't always beneficial.

They:

- Consume disk space.
- Increase INSERT overhead.
- Increase UPDATE overhead.
- Increase DELETE overhead.
- Require maintenance.

Create indexes based on actual query patterns.

---

## 3. Avoid SELECT *

Instead of:

```sql
SELECT *
FROM employees;
```

Prefer:

```sql
SELECT employee_id, employee_name, salary
FROM employees;
```

Benefits:

- Less data transfer.
- Less memory consumption.
- Less processing.
- Potential for index-only scans.

---

## 4. Avoid Functions on Indexed Columns

### Poor approach

```sql
SELECT *
FROM orders
WHERE DATE(order_date) = '2026-11-29';
```

### Better approach

```sql
SELECT *
FROM orders
WHERE order_date >= '2026-11-29 00:00:00'
  AND order_date < '2026-11-30 00:00:00';
```

Applying functions to indexed columns can prevent the usual index access path from being used.

Prefer index-friendly conditions when possible.

This is known as writing SARGable conditions.

---

## 5. EXISTS vs IN

### IN

```sql
SELECT *
FROM customers
WHERE customer_id IN (
    SELECT customer_id
    FROM orders
);
```

### EXISTS

```sql
SELECT c.*
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);
```

EXISTS is useful when we only need to check whether matching records exist.

However, IN and EXISTS may both be optimized efficiently by PostgreSQL. Always evaluate actual execution plans.

---

## 6. Avoid Unnecessary DISTINCT

```sql
SELECT DISTINCT department_id
FROM employees;
```

DISTINCT removes duplicate rows and may require additional processing.

Avoid using DISTINCT unnecessarily to fix duplicate rows caused by incorrect joins.

---

## 7. JOIN Optimization

### Example

```sql
SELECT
    c.customer_name,
    o.order_id
FROM customers c
JOIN orders o
    ON c.customer_id = o.customer_id;
```

Optimization considerations:

- Use proper join conditions.
- Avoid accidental Cartesian joins.
- Index frequently used join columns where appropriate.
- Fetch only required columns.
- Filter data appropriately.
- Analyze the execution plan.

---

## 8. Composite Indexes

### Query

```sql
SELECT *
FROM orders
WHERE customer_id = 101
AND status = 'COMPLETED';
```

### Index

```sql
CREATE INDEX idx_orders_customer_status
ON orders(customer_id, status);
```

Composite indexes contain multiple columns.

The order of columns matters.

An index on `(customer_id, status)` is generally more useful for queries filtering by the leading column, such as `customer_id`, or by both columns, than for queries filtering only by `status`.

Design composite indexes based on actual query patterns.

---

## 9. LIMIT

```sql
SELECT *
FROM products
ORDER BY created_at DESC
LIMIT 20;
```

LIMIT restricts the number of returned rows.

It is useful for:

- Pagination
- Dashboards
- Latest records
- Top-N queries

An appropriate index can sometimes avoid unnecessary sorting or scanning.

---

## 10. OFFSET vs Keyset Pagination

### OFFSET

```sql
SELECT *
FROM products
ORDER BY product_id
LIMIT 20 OFFSET 100000;
```

Large offsets may require PostgreSQL to process and skip many rows.

### Keyset Pagination

```sql
SELECT *
FROM products
WHERE product_id > 100000
ORDER BY product_id
LIMIT 20;
```

Keyset pagination uses the last retrieved value as the starting point for the next page.

It is generally more efficient for deep pagination when the ordering key is suitable and indexed.

---

## 11. CTE Optimization

### CTE

```sql
WITH completed_orders AS (
    SELECT *
    FROM orders
    WHERE status = 'COMPLETED'
)
SELECT *
FROM completed_orders;
```

CTEs help organize SQL queries.

Modern PostgreSQL can inline many non-recursive, side-effect-free CTEs.

### MATERIALIZED

```sql
WITH completed_orders AS MATERIALIZED (
    SELECT *
    FROM orders
    WHERE status = 'COMPLETED'
)
SELECT *
FROM completed_orders;
```

MATERIALIZED forces the CTE result to be materialized.

### NOT MATERIALIZED

```sql
WITH completed_orders AS NOT MATERIALIZED (
    SELECT *
    FROM orders
    WHERE status = 'COMPLETED'
)
SELECT *
FROM completed_orders;
```

NOT MATERIALIZED allows the CTE to be folded into the surrounding query where possible.

Use these options when you understand their impact on execution.

---

## 12. UNION vs UNION ALL

### UNION

```sql
SELECT employee_id FROM employees_2025
UNION
SELECT employee_id FROM employees_2026;
```

UNION removes duplicates.

### UNION ALL

```sql
SELECT employee_id FROM employees_2025
UNION ALL
SELECT employee_id FROM employees_2026;
```

UNION ALL does not remove duplicates.

If duplicate removal isn't required, UNION ALL often performs better because it avoids the duplicate-removal step.

---

## 13. Aggregation Optimization

```sql
SELECT customer_id, SUM(amount)
FROM orders
WHERE order_date >= '2026-01-01'
GROUP BY customer_id;
```

Best practices:

- Filter before aggregating where logically valid.
- Avoid unnecessary GROUP BY columns.
- Avoid aggregating unnecessary data.
- Consider materialized views or summary tables for repeated large aggregations.
- Analyze execution plans.

---

## 14. Analyze and Maintain Statistics

PostgreSQL uses table statistics to estimate the number of rows and choose an execution plan.

```sql
ANALYZE employees;
```

To update statistics across the database:

```sql
ANALYZE;
```

Routine maintenance:

```sql
VACUUM ANALYZE employees;
```

Autovacuum normally handles routine maintenance automatically.

---

## 15. EXPLAIN ANALYZE

EXPLAIN ANALYZE is one of the most important SQL optimization tools.

### Example

```sql
EXPLAIN ANALYZE
SELECT *
FROM orders
WHERE customer_id = 101;
```

It provides information such as:

- Execution plan.
- Actual execution time.
- Estimated rows.
- Actual rows.
- Scan types.
- Join operations.
- Sort operations.
- Loop counts.

### Common execution plan nodes

| Node | Meaning |
|---|---|
| Seq Scan | Sequentially scans a table |
| Index Scan | Uses an index to retrieve rows |
| Index Only Scan | Uses index data where possible |
| Bitmap Index Scan | Uses bitmap-based index access |
| Nested Loop | Iterates through one input and searches another |
| Hash Join | Uses a hash table for matching |
| Merge Join | Joins sorted inputs |
| Sort | Sorts rows |
| HashAggregate | Aggregates using hashing |
| GroupAggregate | Aggregates grouped sorted data |

A sequential scan isn't always bad. PostgreSQL may choose it when it is cheaper.

---

## 16. N+1 Query Problem

### Problem

Fetching customers:

```sql
SELECT * FROM customers;
```

Then fetching orders individually for every customer can generate hundreds or thousands of database calls.

### Better approach

```sql
SELECT *
FROM orders
WHERE customer_id IN (1, 2, 3, 4, 5);
```

Or use a JOIN:

```sql
SELECT
    c.customer_id,
    c.customer_name,
    o.order_id
FROM customers c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id;
```

Reduce unnecessary application-to-database round trips.

---

## 17. Partitioning

Partitioning divides a large logical table into smaller physical partitions.

Example:

```sql
CREATE TABLE orders (
    order_id BIGINT,
    order_date DATE,
    amount NUMERIC
)
PARTITION BY RANGE (order_date);
```

Partitions might be organized by year or month.

Benefits in suitable workloads:

- Partition pruning.
- Easier maintenance.
- Improved performance for queries filtering by partition keys.
- Easier management of large datasets.

Partitioning isn't necessary for every table.

---

## 18. Avoid Excessive Indexes

Too many indexes can slow down:

- INSERT
- UPDATE
- DELETE

Indexes also consume storage and require maintenance.

Create indexes according to actual workload patterns.

---

## 19. Query Optimization Workflow

1. Identify the slow query.
2. Run EXPLAIN ANALYZE.
3. Check estimated rows versus actual rows.
4. Identify scans and join strategies.
5. Check whether indexes are appropriate.
6. Check filters and join conditions.
7. Remove unnecessary columns.
8. Reduce unnecessary data processing.
9. Rewrite the query if necessary.
10. Test the changes.
11. Compare execution plans and performance.

---

## 20. Interview Summary

Query optimization involves improving database query performance by reducing unnecessary processing and data retrieval.

Important techniques include:

- Proper indexing.
- Composite indexes.
- Avoiding SELECT *.
- Writing SARGable conditions.
- Optimizing JOINs.
- Using EXISTS where appropriate.
- Avoiding unnecessary DISTINCT.
- Using LIMIT.
- Keyset pagination.
- Understanding CTE materialization.
- Using UNION ALL when duplicate removal isn't required.
- Optimizing aggregations.
- Maintaining statistics.
- Using EXPLAIN ANALYZE.
- Avoiding N+1 queries.
- Partitioning large tables when appropriate.
- Avoiding excessive indexes.

The most important principle:

**Never optimize based only on assumptions. Analyze the execution plan, make a change, and measure the result.**



# SQL LAG() and LEAD() Window Functions

## 1. What are LAG() and LEAD()?

`LAG()` and `LEAD()` are SQL window functions that allow us to access values from previous or next rows without performing a self-join.

- `LAG()` → Accesses a value from a previous row.
- `LEAD()` → Accesses a value from a next row.

These functions are useful when we want to compare the current row with another row.

### Simple Example

Suppose we have a monthly sales table:

| month | sales |
|---|---:|
| January | 10000 |
| February | 15000 |
| March | 12000 |
| April | 20000 |

If we are looking at March:

- `LAG()` gives us February's sales: 15000.
- `LEAD()` gives us April's sales: 20000.

---

## 2. What is LAG()?

`LAG()` allows us to access a value from a previous row in the result set.

### Syntax

```sql
LAG(column_name, offset, default_value)
OVER (
    ORDER BY column_name
)
```

### Parameters

| Parameter | Meaning |
|---|---|
| column_name | Column whose previous value we want |
| offset | How many rows backward to look |
| default_value | Value returned if the previous row doesn't exist |
| ORDER BY | Defines the row sequence |

The offset and default value are optional.

By default, the offset is 1.

### Example

```sql
SELECT
    month,
    sales,
    LAG(sales) OVER (ORDER BY month_number) AS previous_sales
FROM monthly_sales;
```

### Output

| month | sales | previous_sales |
|---|---:|---:|
| January | 10000 | NULL |
| February | 15000 | 10000 |
| March | 12000 | 15000 |
| April | 20000 | 12000 |

### Explanation

- January has no previous row, so it returns NULL.
- February looks at January.
- March looks at February.
- April looks at March.

**LAG = Look backward.**

---

## 3. What is LEAD()?

`LEAD()` allows us to access a value from a next row in the result set.

### Syntax

```sql
LEAD(column_name, offset, default_value)
OVER (
    ORDER BY column_name
)
```

### Example

```sql
SELECT
    month,
    sales,
    LEAD(sales) OVER (ORDER BY month_number) AS next_sales
FROM monthly_sales;
```

### Output

| month | sales | next_sales |
|---|---:|---:|
| January | 10000 | 15000 |
| February | 15000 | 12000 |
| March | 12000 | 20000 |
| April | 20000 | NULL |

### Explanation

- January looks at February.
- February looks at March.
- March looks at April.
- April has no next row, so it returns NULL.

**LEAD = Look forward.**

---

## 4. LAG() vs LEAD()

| Feature | LAG() | LEAD() |
|---|---|---|
| Direction | Backward | Forward |
| Accesses | Previous row | Next row |
| Default offset | 1 | 1 |
| Common use | Compare previous data | Access future/next data |
| Example | Previous month sales | Next month sales |

---

## 5. Using LAG() and LEAD() Together

```sql
SELECT
    month,
    sales,
    LAG(sales) OVER (ORDER BY month_number) AS previous_sales,
    LEAD(sales) OVER (ORDER BY month_number) AS next_sales
FROM monthly_sales;
```

### Output

| month | sales | previous_sales | next_sales |
|---|---:|---:|---:|
| January | 10000 | NULL | 15000 |
| February | 15000 | 10000 | 12000 |
| March | 12000 | 15000 | 20000 |
| April | 20000 | 12000 | NULL |

This allows us to see the previous and next values alongside the current row.

---

## 6. Using Offset

The offset specifies how many rows backward or forward we want to look.

### LAG() with Offset 2

```sql
SELECT
    month,
    sales,
    LAG(sales, 2) OVER (
        ORDER BY month_number
    ) AS sales_two_months_ago
FROM monthly_sales;
```

### Output

| month | sales | sales_two_months_ago |
|---|---:|---:|
| January | 10000 | NULL |
| February | 15000 | NULL |
| March | 12000 | 10000 |
| April | 20000 | 15000 |

Here, March looks at January because the offset is 2.

### LEAD() with Offset 2

```sql
SELECT
    month,
    sales,
    LEAD(sales, 2) OVER (
        ORDER BY month_number
    ) AS sales_after_two_rows
FROM monthly_sales;
```

### Output

| month | sales | sales_after_two_rows |
|---|---:|---:|
| January | 10000 | 12000 |
| February | 15000 | 20000 |
| March | 12000 | NULL |
| April | 20000 | NULL |

Here, January looks two rows forward and gets March's sales.

---

## 7. Using a Default Value

By default, LAG() and LEAD() return NULL when the required row doesn't exist.

We can provide a default value.

### Example

```sql
SELECT
    month,
    sales,
    LAG(sales, 1, 0) OVER (
        ORDER BY month_number
    ) AS previous_sales
FROM monthly_sales;
```

### Output

| month | sales | previous_sales |
|---|---:|---:|
| January | 10000 | 0 |
| February | 15000 | 10000 |
| March | 12000 | 15000 |
| April | 20000 | 12000 |

For January, instead of NULL, we get 0.

---

## 8. Using LAG() with PARTITION BY

`PARTITION BY` divides the data into separate groups.

LAG() then looks for the previous row within that group.

### Employee Table

| name | dept | salary |
|---|---|---:|
| Rahul | IT | 80000 |
| Amit | IT | 60000 |
| Priya | IT | 50000 |
| Neha | HR | 70000 |
| Raj | HR | 45000 |

### Query

```sql
SELECT
    name,
    dept,
    salary,
    LAG(salary) OVER (
        PARTITION BY dept
        ORDER BY salary DESC
    ) AS previous_salary
FROM employees;
```

### Output

| name | dept | salary | previous_salary |
|---|---|---:|---:|
| Rahul | IT | 80000 | NULL |
| Amit | IT | 60000 | 80000 |
| Priya | IT | 50000 | 60000 |
| Neha | HR | 70000 | NULL |
| Raj | HR | 45000 | 70000 |

### Why use PARTITION BY?

Without `PARTITION BY`, the function looks at previous or next rows across the entire ordered result set.

With `PARTITION BY dept`, SQL separates employees into department groups.

The function doesn't cross department boundaries when finding the previous row.

---

## 9. Real-World Use Cases

| Scenario | Function |
|---|---|
| Compare this month's sales with last month's | LAG() |
| Calculate month-over-month growth | LAG() |
| Compare today's stock price with yesterday's | LAG() |
| Find the next transaction of a customer | LEAD() |
| Find the next login date | LEAD() |
| Calculate time between user activities | LEAD() |
| Compare employee salary changes | LAG() |
| Find the next scheduled event | LEAD() |
| Analyze customer purchase patterns | LAG() and LEAD() |
| Identify gaps between records | LEAD() |

---

## 10. Interview Scenario - Month-over-Month Sales Difference

### Requirement

Calculate the difference between the current month's sales and the previous month's sales.

### Table

| month | sales |
|---|---:|
| January | 10000 |
| February | 15000 |
| March | 12000 |
| April | 20000 |

### Query

```sql
SELECT
    month,
    sales,
    LAG(sales) OVER (
        ORDER BY month_number
    ) AS previous_sales,
    sales - LAG(sales) OVER (
        ORDER BY month_number
    ) AS sales_difference
FROM monthly_sales;
```

### Output

| month | sales | previous_sales | sales_difference |
|---|---:|---:|---:|
| January | 10000 | NULL | NULL |
| February | 15000 | 10000 | 5000 |
| March | 12000 | 15000 | -3000 |
| April | 20000 | 12000 | 8000 |

### Explanation

February:

15000 - 10000 = 5000

March:

12000 - 15000 = -3000

April:

20000 - 12000 = 8000

This tells us whether sales increased or decreased compared to the previous month.

---

## 11. Interview Scenario - Find the Next Transaction

Suppose we have a customer transaction table.

| customer_id | transaction_date | amount |
|---|---|---:|
| 101 | 2026-01-01 | 500 |
| 101 | 2026-01-05 | 700 |
| 101 | 2026-01-10 | 300 |
| 102 | 2026-01-02 | 1000 |
| 102 | 2026-01-08 | 400 |

### Requirement

Find the next transaction date for each customer.

### Query

```sql
SELECT
    customer_id,
    transaction_date,
    amount,
    LEAD(transaction_date) OVER (
        PARTITION BY customer_id
        ORDER BY transaction_date
    ) AS next_transaction_date
FROM transactions;
```

### Output

| customer_id | transaction_date | amount | next_transaction_date |
|---|---|---:|---|
| 101 | 2026-01-01 | 500 | 2026-01-05 |
| 101 | 2026-01-05 | 700 | 2026-01-10 |
| 101 | 2026-01-10 | 300 | NULL |
| 102 | 2026-01-02 | 1000 | 2026-01-08 |
| 102 | 2026-01-08 | 400 | NULL |

### Explanation

`PARTITION BY customer_id` ensures that we find the next transaction for the same customer only.

---

## 12. Difference Between LAG(), LEAD() and Self JOIN

| LAG()/LEAD() | Self JOIN |
|---|---|
| Window functions | Joins a table with itself |
| Easier for accessing previous/next rows | Requires join conditions |
| Useful for sequential comparisons | Useful for matching rows using custom conditions |
| Often simpler and more readable for row comparisons | Can be more complex |

LAG() and LEAD() are generally convenient for sequential row comparisons.

---

## 13. Common Interview Questions

### Q1. What is LAG()?

LAG() is a SQL window function that retrieves a value from a previous row without requiring a self-join.

### Q2. What is LEAD()?

LEAD() retrieves a value from a following row without requiring a self-join.

### Q3. What happens if the previous or next row doesn't exist?

The function returns NULL by default. We can specify a default value.

### Q4. What is the default offset?

The default offset is 1.

### Q5. Can we use PARTITION BY with LAG() and LEAD()?

Yes. PARTITION BY divides rows into groups, and the functions operate within each group.

### Q6. What is the difference between LAG() and LEAD()?

LAG() accesses previous rows, whereas LEAD() accesses following rows.

### Q7. Where are LAG() and LEAD() used?

They are used for comparisons, trends, transaction analysis, time-series data, sales growth and sequential data analysis.

---

## 14. Quick Revision

| Function | Purpose |
|---|---|
| LAG() | Get previous row value |
| LEAD() | Get next row value |
| PARTITION BY | Divide rows into groups |
| ORDER BY | Define row sequence |
| Offset | Specify how many rows to move |
| Default Value | Value returned when the requested row doesn't exist |

### Remember

**LAG = Past**

**LEAD = Future**

**PARTITION BY = Separate Groups**

**ORDER BY = Arrange Rows**

---

## 15. Interview Answer

LAG() and LEAD() are SQL window functions that allow us to access values from previous or next rows without performing a self-join.

LAG() retrieves a value from a previous row, while LEAD() retrieves a value from a following row.

We can use PARTITION BY to divide the records into groups and ORDER BY to define the sequence of rows.

For example, I can use LAG() to calculate month-over-month sales growth or LEAD() to find the next transaction date of a customer.





