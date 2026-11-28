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

