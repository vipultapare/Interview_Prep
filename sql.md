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


