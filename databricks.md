# Lakebase vs Lakehouse, OLTP vs OLAP

## 1. Introduction

In modern data architectures, we commonly work with two types of workloads:

- **OLTP (Online Transaction Processing):** Used for day-to-day application operations.
- **OLAP (Online Analytical Processing):** Used for analyzing large amounts of data.

Databricks provides different technologies to support these workloads:

- **Lakebase:** Designed for operational and transactional workloads.
- **Lakehouse Tables:** Commonly Delta tables, designed for analytical and data processing workloads.

Lakebase and Lakehouse are not competitors. They can work together in a modern application architecture.

---

# 2. What is Lakebase?

Lakebase is a managed PostgreSQL database integrated into the Databricks ecosystem.

It is designed primarily for application workloads where we need to:

- Insert records.
- Update records.
- Delete records.
- Fetch individual records.
- Perform transactions.
- Support application APIs.
- Serve data with low latency.

Lakebase is based on PostgreSQL, so we can work with standard SQL, PostgreSQL tools and drivers.

## Example

Suppose we are building a Project Management Application.

We need to store:

- Users
- Projects
- Project configurations
- Notifications
- Application settings

These types of data are generally suitable for Lakebase.

### Example table

```sql
CREATE TABLE projects (
    project_id SERIAL PRIMARY KEY,
    project_name VARCHAR(100),
    status VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Insert a record

```sql
INSERT INTO projects (project_name, status)
VALUES ('Project A', 'Active');
```

### Fetch a project

```sql
SELECT *
FROM projects
WHERE project_id = 1;
```

### Update a project

```sql
UPDATE projects
SET status = 'Completed'
WHERE project_id = 1;
```

### Delete a project

```sql
DELETE FROM projects
WHERE project_id = 1;
```

These are typical OLTP operations.

---

# 3. What is a Lakehouse?

A Lakehouse is a data architecture that combines the flexibility of a Data Lake with data management and analytical capabilities commonly associated with Data Warehouses.

It enables organizations to store, process, analyze and manage large amounts of data.

In Databricks, Lakehouse tables are commonly implemented using Delta Lake.

Lakehouse workloads are commonly used for:

- Data engineering.
- Data transformation.
- Analytics.
- Business intelligence.
- Reporting.
- Machine learning.
- Historical data analysis.

## Example

Suppose we have sensor data:

| Sensor ID | Temperature | Timestamp |
|---|---|---|
| S101 | 32 | 2026-11-29 |
| S102 | 35 | 2026-11-29 |
| S103 | 29 | 2026-11-29 |

We want to calculate:

- Average temperature.
- Maximum temperature.
- Sensor-wise performance.
- Daily and monthly trends.

These are analytical operations, typically performed using Lakehouse tables.

### Example analytical query

```sql
SELECT
    sensor_id,
    AVG(temperature) AS avg_temperature
FROM main.silver.sensor_data
GROUP BY sensor_id;
```

This is an OLAP workload.

---

# 4. What is the difference between Lakebase and Lakehouse?

| Feature | Lakebase | Lakehouse Tables |
|---|---|---|
| Technology | Managed PostgreSQL | Commonly Delta Lake tables |
| Primary purpose | Application operations | Data analytics and processing |
| Workload | OLTP | OLAP |
| Data access | Individual records and transactional data | Large datasets and analytical queries |
| Operations | Insert, update, delete, lookup | Scan, transform, aggregate |
| Query type | Short, transactional queries | Complex analytical queries |
| Storage model | PostgreSQL storage architecture | Commonly columnar Parquet files with Delta transaction log |
| Typical use | Application backend | Data pipelines and analytics |
| Example | Update project status | Calculate yearly revenue |
| Data processing | Operational transactions | Distributed data processing |
| Suitable for | CRUD APIs | BI, reporting, analytics, ML |

---

# 5. What is OLTP?

OLTP stands for **Online Transaction Processing**.

OLTP is used to perform day-to-day operations in an application.

It is designed to handle:

- Fast transactions.
- Frequent inserts.
- Frequent updates.
- Frequent deletes.
- Individual record lookups.
- Concurrent application requests.

## Examples

- User registration.
- Login.
- Order creation.
- Payment processing.
- Updating project status.
- Updating inventory.
- Saving application configurations.

### Example

```sql
UPDATE projects
SET status = 'Completed'
WHERE project_id = 101;
```

This query updates a specific project.

This is an OLTP operation.

---

# 6. What is OLAP?

OLAP stands for **Online Analytical Processing**.

OLAP is used to analyze large amounts of data and extract business insights.

It is designed for:

- Aggregation.
- Reporting.
- Historical analysis.
- Complex queries.
- Data analysis.
- Business intelligence.

## Examples

- Calculate total revenue.
- Find the top-performing products.
- Calculate average sensor temperature.
- Analyze monthly sales.
- Compare performance across regions.

### Example

```sql
SELECT
    product_id,
    SUM(amount) AS total_revenue
FROM orders
GROUP BY product_id;
```

This query analyzes multiple records to calculate revenue for each product.

This is an OLAP operation.

---

# 7. OLTP vs OLAP

| Feature | OLTP | OLAP |
|---|---|---|
| Full form | Online Transaction Processing | Online Analytical Processing |
| Purpose | Daily application operations | Data analysis |
| Workload | Transactions | Analytical queries |
| Data | Operational/current data | Historical and analytical data |
| Queries | Short and simple | Complex |
| Data access | Small number of records | Large number of records |
| Operations | INSERT, UPDATE, DELETE | SELECT, GROUP BY, SUM, AVG |
| Performance focus | Low-latency transactions | Efficient large-scale processing |
| Storage | Commonly row-oriented | Commonly column-oriented |
| Indexes | Frequently used for point lookups | May use pruning, statistics and other scan optimizations |
| Users | Application users | Analysts, management, data engineers |
| Example | Create an order | Calculate monthly sales |
| Database | PostgreSQL, Lakebase | Databricks, Data Warehouses |

---

# 8. Why is OLTP generally faster for individual operations?

OLTP databases are designed to handle individual transactions efficiently.

## Reason 1: Accessing fewer records

Consider a table containing 10 million orders.

### OLTP query

```sql
SELECT *
FROM orders
WHERE order_id = 10052;
```

The database needs to locate one particular order.

If an appropriate index exists, it can locate the record efficiently without scanning all the records.

### OLAP query

```sql
SELECT AVG(amount)
FROM orders;
```

The database may need to process a large portion of the dataset to calculate the average.

Therefore, the amount of data being processed is different.

---

## Reason 2: Row-oriented storage

Traditional OLTP databases such as PostgreSQL commonly use row-oriented storage.

Example:

| Order ID | Customer | Product | Amount |
|---|---|---|---|
| 101 | Amit | Laptop | 75000 |
| 102 | Rahul | Phone | 25000 |
| 103 | Sneha | Monitor | 12000 |

Conceptually, row-based storage keeps the fields of each record together.

This is beneficial when an application needs to retrieve or modify a particular record.

---

## Reason 3: Indexes

OLTP databases commonly use indexes to locate records efficiently.

Example:

```sql
CREATE INDEX idx_orders_order_id
ON orders(order_id);
```

Query:

```sql
SELECT *
FROM orders
WHERE order_id = 10052;
```

The index can help the database locate the required record efficiently.

However, indexes also have maintenance and storage costs, so we should not create indexes on every column blindly.

---

## Reason 4: OLAP uses columnar storage

Analytical systems commonly use columnar formats such as Parquet.

Instead of reading every field of every row, analytical engines can read only the required columns.

Example:

```sql
SELECT SUM(amount)
FROM orders;
```

An analytical engine may only need to read the amount column.

Columnar storage also benefits from compression, statistics and analytical processing techniques.

OLAP systems are not inherently slow. They are optimized for large-scale analytical operations rather than individual transactional operations.

---

# 9. Row-Based vs Column-Based Storage

## Row-Based Storage

Conceptually:

```text
Row 1: 101, Amit, Laptop, 75000
Row 2: 102, Rahul, Phone, 25000
Row 3: 103, Sneha, Monitor, 12000
```

Useful when:

- Fetching individual records.
- Updating specific records.
- Inserting transactions.
- Performing application CRUD operations.

Commonly used in OLTP databases.

## Column-Based Storage

Conceptually:

```text
Order IDs: 101, 102, 103

Customers: Amit, Rahul, Sneha

Products: Laptop, Phone, Monitor

Amounts: 75000, 25000, 12000
```

Useful when:

- Aggregating large datasets.
- Calculating totals.
- Processing analytical queries.
- Scanning specific columns.
- Performing large-scale data analysis.

Commonly used in analytical data systems.

---

# 10. Architecture: How Lakebase and Lakehouse work together

Suppose we build a Sensor Monitoring Application.

Technologies:

- React
- NestJS
- Lakebase
- Databricks Lakehouse

## Application architecture

```text
                 React Application
                        |
                        |
                    NestJS API
                        |
             ------------------------
             |                      |
             |                      |
        Lakebase               Lakehouse
        (OLTP)                  (OLAP)
             |                      |
             |                      |
      Application Data        Sensor History
      Users                   Historical Data
      Projects                Analytics
      Configurations           Aggregations
      Notifications            Reporting
```

## Lakebase stores

- User information.
- Project information.
- Configuration.
- Application settings.
- Notifications.
- Operational records.

## Lakehouse stores

- Sensor data.
- Historical records.
- Raw data.
- Cleaned data.
- Aggregated data.
- Analytics data.

---

# 11. How data flows through a Lakehouse

We commonly use the Medallion Architecture.

```text
             Data Sources
                  |
                  |
           Data Ingestion
                  |
                  |
              Bronze
          Raw Data Storage
                  |
                  |
              Silver
       Cleaned and Validated Data
                  |
                  |
               Gold
        Business-Ready Data
                  |
                  |
        Analytics / Reporting
```

## Bronze Layer

Stores raw ingested data.

Examples:

- JSON.
- CSV.
- API data.
- Database records.
- Sensor data.

## Silver Layer

Stores cleaned and standardized data.

Typical operations:

- Deduplication.
- Data validation.
- Standardization.
- Data quality checks.
- Data integration.

## Gold Layer

Stores business-ready data.

Examples:

- Total revenue.
- Monthly sales.
- Sensor averages.
- Project KPIs.
- Business reporting datasets.

These layers are commonly implemented as Delta tables in Databricks.

---

# 12. How OLTP data can reach OLAP

Example: An order is created in an application.

```text
Customer places order
        |
        |
React Application
        |
        |
NestJS API
        |
        |
Lakebase / PostgreSQL
        |
        |
      Order saved
        |
        |
 Data Ingestion / CDC / ETL
        |
        |
 Databricks Lakehouse
        |
        |
      Bronze
        |
        |
      Silver
        |
        |
       Gold
        |
        |
 Business Dashboard
```

The data can move from the operational database into the analytical environment through ingestion or change data capture (CDC), batch processing or streaming pipelines.

The exact approach depends on the architecture.

---

# 13. Example: Project Management Application

Suppose we build a Project Management Application.

## Lakebase

We store:

```text
Users
Projects
Project Status
Project Configuration
Notifications
```

Example:

```sql
SELECT *
FROM projects
WHERE project_id = 101;
```

We use Lakebase for:

- Fetching a project.
- Updating project status.
- Creating projects.
- Managing user data.

## Lakehouse

We store and process:

```text
Project History
Project Activity
Sensor Data
Project Performance
Historical Data
```

Example:

```sql
SELECT
    project_id,
    COUNT(*) AS total_events
FROM main.gold.project_events
GROUP BY project_id;
```

We use Lakehouse tables for:

- Performance analysis.
- Historical reports.
- Data aggregation.
- Dashboards.
- Analytics.

---

# 14. When should we use Lakebase and when should we use Lakehouse?

## Use Lakebase when

- Building application APIs.
- Performing CRUD operations.
- Fetching individual records.
- Updating application data.
- Managing transactional data.
- Handling low-latency operational queries.

## Use Lakehouse when

- Processing large datasets.
- Performing analytical queries.
- Building data pipelines.
- Performing aggregations.
- Generating reports.
- Analyzing historical data.
- Supporting ML and AI workloads.

---

# 15. Can Lakehouse data be served to an application?

Yes.

Databricks supports integration patterns such as synced tables that can serve selected Lakehouse data through Lakebase.

Example:

```text
Lakehouse Gold Table
        |
        |
    Synced Table
        |
        |
     Lakebase
        |
        |
     NestJS API
        |
        |
 React Dashboard
```

Suppose a Gold table contains:

```text
Project ID | Average Temperature | Alert Count
```

Instead of making the application repeatedly query a large analytical dataset, selected data can be synchronized to Lakebase for application-serving use cases.

The specific synchronization mechanism, latency and supported features depend on the Databricks Lakebase configuration and synced-table implementation.

---

# 16. Interview Questions

### Q1. What is OLTP?

OLTP stands for Online Transaction Processing. It is designed for daily application operations such as inserting, updating, deleting and retrieving records.

### Q2. What is OLAP?

OLAP stands for Online Analytical Processing. It is designed for analyzing large datasets, aggregating information and generating business insights.

### Q3. Why is OLTP generally faster for individual record operations?

OLTP systems are optimized for short transactions, individual record access, indexes and efficient transactional processing. They generally avoid the large-scale processing required by analytical queries.

### Q4. Why do we use columnar storage in OLAP?

Columnar storage allows analytical engines to read only the columns required for a query. It also supports efficient compression and analytical processing.

### Q5. Is OLAP always slower than OLTP?

No. OLTP is optimized for individual transactional operations, while OLAP is optimized for large analytical queries. OLAP can be extremely fast for large-scale aggregations and scans.

### Q6. What is the difference between Lakebase and Lakehouse?

Lakebase is a managed PostgreSQL database integrated into Databricks and primarily designed for transactional and operational workloads.

Lakehouse tables, commonly Delta tables, are primarily designed for large-scale data processing, analytics, reporting and ML workloads.

### Q7. Can Lakebase and Lakehouse work together?

Yes. Lakebase can handle application transactions while Lakehouse processes and analyzes large datasets. Databricks also supports integration patterns such as synced tables to serve selected Lakehouse data through Lakebase.

### Q8. What is the Medallion Architecture?

The Medallion Architecture organizes data into Bronze, Silver and Gold layers.

- Bronze stores raw data.
- Silver stores cleaned and validated data.
- Gold stores aggregated and business-ready data.

### Q9. What is Delta Lake?

Delta Lake is a table-storage technology that adds transactional capabilities, schema enforcement, schema evolution and other reliability features to data stored in a data lake.

### Q10. Why shouldn't we use an OLTP database for all analytics?

Heavy analytical queries can consume substantial resources by scanning, joining and aggregating large datasets. Separating analytical and transactional workloads can help protect the


# RBAC vs RLS (Role-Based Access Control vs Row-Level Security)

## 1. Introduction

In application development, security is important because not every user should have access to every operation or every piece of data.

For example, in a Project Management Application:

- An Admin can manage all projects.
- A Manager can update projects.
- A Developer can update assigned tasks.
- A Viewer can only read data.
- A Manager from the IT department should not see HR department projects.

To implement this kind of security, we commonly use:

- RBAC (Role-Based Access Control)
- RLS (Row-Level Security)

Both are security mechanisms, but they solve different problems.

---

# 2. What is RBAC?

RBAC stands for **Role-Based Access Control**.

RBAC controls what actions a user is allowed to perform based on their assigned role.

Instead of assigning permissions individually to every user, we create roles and assign permissions to those roles.

## Example

Suppose we have the following users:

| User | Role |
|---|---|
| Rahul | Admin |
| Amit | Manager |
| Sneha | Developer |
| Rohan | Viewer |

We define permissions for each role.

| Role | Permissions |
|---|---|
| Admin | Create, Read, Update, Delete |
| Manager | Create, Read, Update |
| Developer | Read projects, Update assigned tasks |
| Viewer | Read only |

## RBAC Flow

```text
User
 |
 |
Assigned Role
 |
 |
Permissions
 |
 |
Allowed Actions
```

## Example

Suppose Amit is a Manager.

Amit wants to delete a project.

RBAC checks whether the Manager role has the permission to delete projects.

If the Manager role does not have delete permission:

```text
Request
  |
  v
RBAC Check
  |
  v
Delete Permission?
  |
  v
No
  |
  v
403 Forbidden
```

RBAC controls whether the action is allowed.

---

# 3. What is RLS?

RLS stands for **Row-Level Security**.

RLS restricts which specific rows of a database table a user can access.

Instead of restricting access to an entire table, RLS allows users to access only the rows they are authorized to see or modify.

## Example

Suppose we have a projects table.

| project_id | project_name | user_id |
|---|---|---|
| 101 | Project Alpha | 1 |
| 102 | Project Beta | 2 |
| 103 | Project Gamma | 1 |
| 104 | Project Delta | 3 |

We have three users:

- User 1
- User 2
- User 3

Suppose our RLS rule is:

> A user can only access projects belonging to their own user ID.

### User 1 Query

```sql
SELECT * FROM projects;
```

User 1 should only receive:

| project_id | project_name | user_id |
|---|---|---|
| 101 | Project Alpha | 1 |
| 103 | Project Gamma | 1 |

User 1 cannot see Project Beta or Project Delta.

### User 2 Query

```sql
SELECT * FROM projects;
```

User 2 should only receive:

| project_id | project_name | user_id |
|---|---|---|
| 102 | Project Beta | 2 |

The database applies the security policy to the query.

---

# 4. RBAC vs RLS

| Feature | RBAC | RLS |
|---|---|---|
| Full form | Role-Based Access Control | Row-Level Security |
| Purpose | Controls actions | Controls data rows |
| Controls | Permissions | Data access |
| Based on | User roles | Identity, attributes and policies |
| Example | Manager can update projects | Manager can access only IT projects |
| Security level | Permission/action level | Row/data level |
| Implementation | Guards, middleware, permissions, database roles | Database policies |
| Example restriction | Cannot delete projects | Cannot see another department's projects |

## Remember

```text
RBAC = What can you do?

RLS = Which rows can you access?
```

---

# 5. Real-World Example

Suppose we build a Project Management Application.

## Users

| User | Role | Department |
|---|---|---|
| Rahul | Admin | IT |
| Amit | Manager | IT |
| Sneha | Manager | HR |
| Rohan | Developer | IT |

## Projects

| Project | Department | Owner |
|---|---|---|
| Databricks POC | IT | Amit |
| Sensor Dashboard | IT | Rohan |
| HR Portal | HR | Sneha |
| Payroll System | HR | Sneha |

## RBAC Rules

| Role | Permissions |
|---|---|
| Admin | Manage all projects |
| Manager | Read and update projects |
| Developer | Read assigned projects and update assigned tasks |
| Viewer | Read only |

## RLS Rules

| User | Data Access |
|---|---|
| Rahul | All projects |
| Amit | IT projects |
| Sneha | HR projects |
| Rohan | Assigned projects |

## What happens when Amit accesses the application?

Amit is a Manager.

### RBAC Check

The system checks whether Amit is allowed to update projects.

Result:

```text
Manager
   |
   v
Update Permission
   |
   v
Allowed
```

### RLS Check

The database checks which projects Amit can access.

Result:

```text
Amit belongs to IT
        |
        v
Only IT projects are accessible
```

Amit can update IT projects but cannot access HR projects.

RBAC and RLS work together.

---

# 6. How RBAC Works in an Application

Suppose we use:

- React
- NestJS
- PostgreSQL
- JWT

## Authentication

The user logs in.

The backend validates the user's credentials and generates a JWT.

Example JWT payload:

```json
{
  "sub": 101,
  "email": "amit@example.com",
  "role": "Manager"
}
```

The JWT identifies the user and may carry claims such as role or permissions.

## Authorization

When the user calls an API:

```http
PUT /projects/101
```

NestJS checks:

- Is the JWT valid?
- Is the user authenticated?
- Does the user's role have permission to update projects?

If allowed, the request continues.

---

# 7. RBAC Implementation Concept in NestJS

## Roles

```typescript
export enum Role {
  ADMIN = 'Admin',
  MANAGER = 'Manager',
  DEVELOPER = 'Developer',
  VIEWER = 'Viewer',
}
```

## Roles Decorator

```typescript
import { SetMetadata } from '@nestjs/common';

export const ROLES_KEY = 'roles';

export const Roles = (...roles: Role[]) =>
  SetMetadata(ROLES_KEY, roles);
```

## Guard Concept

A Guard checks whether the user has the required role.

Conceptually:

```typescript
if (!requiredRoles.includes(user.role)) {
  throw new ForbiddenException();
}
```

## Controller Example

```typescript
@Roles(Role.ADMIN, Role.MANAGER)
@Put(':id')
updateProject() {
  return this.projectService.updateProject();
}
```

Only users with the Admin or Manager role should be permitted by this role check.

A production implementation should also handle authentication, role metadata, permissions, ownership checks and other security requirements appropriately.

---

# 8. What is RLS in PostgreSQL?

PostgreSQL supports Row-Level Security.

It allows us to define policies that determine which rows a database role can access.

## Step 1: Create a Table

```sql
CREATE TABLE projects (
    project_id SERIAL PRIMARY KEY,
    project_name VARCHAR(100),
    user_id INTEGER
);
```

## Step 2: Insert Data

```sql
INSERT INTO projects (project_name, user_id)
VALUES
('Project Alpha', 1),
('Project Beta', 2),
('Project Gamma', 1);
```

## Step 3: Enable RLS

```sql
ALTER TABLE projects
ENABLE ROW LEVEL SECURITY;
```

## Step 4: Create a Policy

Illustrative policy using a transaction-scoped application identity setting:

```sql
CREATE POLICY project_user_policy
ON projects
FOR SELECT
USING (
    user_id = current_setting('app.user_id')::integer
);
```

## Step 5: Set the Identity Context

For demonstration purposes:

```sql
BEGIN;

SET LOCAL app.user_id = '1';

SELECT * FROM projects;

COMMIT;
```

The query should return rows where:

```sql
user_id = 1
```

## Expected Result

| project_id | project_name | user_id |
|---|---|---|
| 1 | Project Alpha | 1 |
| 3 | Project Gamma | 1 |

The policy filters the rows based on the identity context.

### Important Security Considerations

This example illustrates how a policy can use an application-provided context, but it is not automatically secure merely because RLS is enabled.

- The application must establish the identity context securely.
- Use transactions and transaction-scoped context such as `SET LOCAL` to reduce context leakage between pooled connections.
- The application database role should not own the protected table if ownership would bypass the policy.
- Avoid granting `BYPASSRLS`.
- Consider `FORCE ROW LEVEL SECURITY` when appropriate.
- Define policies for write operations as well as reads when required.
- Do not trust a user-controlled identity value without a trusted backend authorization mechanism.

---

# 9. RBAC and RLS Together

A secure application can use both.

```text
                 User Login
                     |
                     v
               Authentication
                     |
                     v
               Identify User
                     |
                     v
               RBAC Permission
                     |
                     v
              Action Authorized?
                     |
          -------------------------
          |                       |
         No                      Yes
          |                       |
          v                       v
    403 Forbidden           Database Query
                                  |
                                  v
                              RLS Policy
                                  |
                                  v
                         Filter Allowed Rows
                                  |
                                  v
                           Return Data
```

## Example

A Manager wants to update a project.

### RBAC

Checks whether the Manager is allowed to update projects.

### RLS

Checks whether the Manager is allowed to access that particular project row.

Both checks must pass.

---

# 10. RBAC vs RLS: Real Application Scenarios

| Scenario | RBAC | RLS |
|---|---|---|
| Admin can delete projects | Yes | No, not its primary purpose |
| Viewer cannot update projects | Yes | No, not its primary purpose |
| Manager can see only IT projects | Not by itself | Yes |
| User can see only assigned records | Not by itself | Yes |
| User can access a specific action | Yes | Not by itself |
| Department-specific data isolation | Role alone may not be sufficient | Yes, with appropriate policy |
| Tenant-specific data isolation | Can grant permissions by role | Yes, with tenant-based policies |

---

# 11. Multi-Tenant Application Example

Suppose we build a SaaS application used by three companies.

| Company | Tenant ID |
|---|---|
| Company A | 1 |
| Company B | 2 |
| Company C | 3 |

We have a table:

| project_id | project_name | tenant_id |
|---|---|---|
| 101 | Project Alpha | 1 |
| 102 | Project Beta | 2 |
| 103 | Project Gamma | 3 |

We apply an RLS policy based on `tenant_id`.

Conceptually:

```sql
tenant_id = current_tenant_id
```

When a user from Company A queries the projects table, only Company A's projects should be returned.

This is a common use case for RLS in multi-tenant SaaS applications.

RBAC can separately determine whether that user is an Admin, Manager or Viewer within Company A.

---

# 12. Interview Questions

## Q1. What is RBAC?

RBAC stands for Role-Based Access Control. It assigns permissions to roles and roles to users, allowing us to control what actions users can perform.

## Q2. What is RLS?

RLS stands for Row-Level Security. It restricts which rows of a database table a user can access based on security policies.

## Q3. What is the difference between RBAC and RLS?

RBAC controls what actions a user can perform based on their role. RLS controls which specific records the user can access.

## Q4. Can we use RBAC and RLS together?

Yes. RBAC can determine whether a user can read, update or delete data, while RLS restricts which rows they can access.

## Q5. Is RBAC enough for a multi-tenant application?

Not necessarily. RBAC controls permissions, but it does not automatically isolate data between tenants. RLS or another robust tenant-isolation mechanism can enforce row-level data isolation.

## Q6. Where should RBAC be implemented?

RBAC can be implemented in the application layer using middleware, Guards, permission systems or in database-level permission structures, depending on the architecture.

## Q7. Where should RLS be implemented?

RLS is typically implemented at the database level through security policies that filter or restrict rows.

## Q8. Can RLS restrict INSERT, UPDATE and DELETE?

Yes. Policies can be defined for different operations, including SELECT, INSERT, UPDATE and DELETE, depending on the database's RLS implementation.

## Q9. Can RLS be bypassed?

Depending on the database, table ownership, privileged roles, policy configuration and permissions may bypass or alter enforcement. RLS must be configured carefully.

## Q10. What is the difference between authentication and authorization?

Authentication verifies who the user is.

Authorization determines what the authenticated user is allowed to do or access.

---

# 13. Final Summary

| Concept | Meaning |
|---|---|
| Authentication | Who are you? |
| Authorization | What are you allowed to do? |
| RBAC | What actions can your role perform? |
| RLS | Which rows of data can you access? |
| JWT | A token commonly used to carry identity and claims |
| Guard | A NestJS mechanism for controlling request access |
| Policy | A rule that defines allowed access |
| Tenant Isolation | Separating data belonging to different tenants |

## Remember

**Authentication = Who are you?**

**Authorization = What are you allowed to do?**

**RBAC = What actions can you perform?**

**RLS = Which records can you access?**

RBAC and RLS can be used together to build a more secure application.

# SSO, OAuth 2.0, JWT & OpenID Connect (OIDC)

## 1. What is SSO?

**SSO (Single Sign-On)** allows a user to authenticate once and access multiple applications without repeatedly entering credentials.

### Example

Suppose a company uses:

- Microsoft Teams
- Databricks
- Jira
- Internal Web Application

Instead of logging into each application separately, the user authenticates through a centralized Identity Provider (IdP), such as Microsoft Entra ID.

After authentication, other applications configured with the same Identity Provider can leverage the existing login session.

### Benefits of SSO

- Single authentication experience.
- Centralized identity management.
- Better user experience.
- Centralized security and access policies.
- Easier account management.

---

## 2. What is OAuth 2.0?

**OAuth stands for Open Authorization.**

OAuth 2.0 is an authorization framework that allows applications to obtain limited access to protected resources without directly sharing the user's password.

### Example

Suppose an application wants to access files from Google Drive.

Instead of sharing your Google password with the application:

1. The application redirects you to Google.
2. Google asks you to authenticate and grant permission.
3. Google issues an access token through the appropriate OAuth flow.
4. The application uses the access token to access permitted resources.

### Why OAuth?

OAuth allows:

- Delegated access.
- Permission-based access.
- Limited scopes.
- Token-based access.
- Access without sharing user credentials directly.

---

## 3. What is JWT?

**JWT stands for JSON Web Token.**

JWT is a compact format used to represent information as claims in a token.

A JWT commonly consists of three parts:

1. Header
2. Payload
3. Signature

### JWT Structure

```text
Header.Payload.Signature
```

### Example JWT Payload

```json
{
  "sub": "12345",
  "name": "Vipul",
  "role": "admin",
  "exp": 1790000000
}
```

### JWT Parts

#### Header

Contains information about the token type and signing algorithm.

#### Payload

Contains claims such as:

- User ID
- Username
- Role
- Issuer
- Expiration time

#### Signature

Used to verify the token's integrity and authenticity.

### Important

JWT payloads are generally encoded, not encrypted.

Do not store passwords or sensitive secrets in JWT payloads.

---

## 4. What is OpenID Connect (OIDC)?

**OIDC stands for OpenID Connect.**

OIDC is an identity layer built on top of OAuth 2.0.

OAuth primarily provides authorization capabilities. OIDC adds a standardized mechanism for authentication and communicating information about the authenticated user.

### Example

When you click:

**Login with Microsoft**

Your application uses an OIDC-based authentication flow.

Microsoft authenticates the user and can issue an ID token containing identity-related claims.

### OIDC is used for:

- User authentication.
- Identity verification.
- Single Sign-On.
- Obtaining standardized identity information.

---

## 5. OAuth vs JWT vs OIDC vs SSO

| Technology | Full Form | Purpose |
|---|---|---|
| SSO | Single Sign-On | One login experience across multiple applications |
| OAuth | Open Authorization | Authorization framework for accessing protected resources |
| JWT | JSON Web Token | Token format for representing claims |
| OIDC | OpenID Connect | Authentication and identity layer built on OAuth 2.0 |

### Remember

- SSO = Login once, access multiple applications.
- OAuth = Permission to access resources.
- OIDC = Verify user identity.
- JWT = Format of a token.

---

## 6. How SSO works

Suppose a user accesses an application.

### Step 1: User opens the application

The user opens the React application.

The application checks whether the user has an authenticated session.

### Step 2: Redirect to Identity Provider

If the user is not authenticated, the application redirects the user to the Identity Provider.

Example:

Microsoft Entra ID.

### Step 3: User authentication

Microsoft verifies the user's identity.

This may involve:

- Username and password.
- MFA.
- Conditional Access policies.
- Existing login session.

### Step 4: Token issuance

Depending on the flow, Microsoft issues tokens.

These may include:

- ID Token.
- Access Token.

### Step 5: Application processes the authentication result

The application establishes its authenticated session and handles tokens according to its architecture.

### Step 6: Access protected resources

The application can use the appropriate access token to request protected APIs.

---

## 7. What is an ID Token?

An ID Token is issued through OpenID Connect.

It provides information about the authentication of the user to the client application.

It can contain claims such as:

- User identifier.
- Issuer.
- Audience.
- Authentication time.
- Expiration.
- Other identity claims.

### Purpose

It helps the client application understand who authenticated.

---

## 8. What is an Access Token?

An Access Token is used to access a protected resource.

For example:

```http
GET /api/profile
Authorization: Bearer ACCESS_TOKEN
```

The API validates the access token and checks the relevant authorization rules.

### Purpose

It grants access to a protected API or resource, subject to permissions and validation.

---

## 9. ID Token vs Access Token

| ID Token | Access Token |
|---|---|
| Used to communicate authentication information to the client | Used to access protected resources |
| Associated with OIDC | Associated with OAuth |
| Intended for the client application | Intended for the resource/API |
| Helps identify the authenticated user | Grants access according to permissions/scopes |

**Do not use an ID token as an API access token.**

---

## 10. How React + NestJS + Microsoft Entra ID works

```text
                USER
                 |
                 v
         React Application
                 |
                 v
       Microsoft Entra ID
          (Identity Provider)
                 |
                 v
      Authentication / Consent
                 |
                 v
          Tokens Issued
                 |
                 v
          React / Backend
                 |
                 v
           NestJS Backend
                 |
                 v
       Token Validation & Authorization
                 |
                 v
          Database / APIs
```

### Flow

1. User clicks Login with Microsoft.
2. React redirects the user to Microsoft Entra ID.
3. Microsoft authenticates the user.
4. Microsoft returns an authorization response.
5. The application processes the response and obtains tokens through the configured flow.
6. The backend validates the access token when accessing protected APIs.
7. The backend checks authorization.
8. The backend fetches data.
9. The backend returns the response to React.

---

## 11. What is an Identity Provider (IdP)?

An Identity Provider is a system responsible for authenticating users and providing identity information.

Examples:

- Microsoft Entra ID.
- Google Identity.
- Okta.
- Keycloak.

### Responsibilities

- Authenticate users.
- Manage identities.
- Issue tokens.
- Apply security policies.
- Support federated authentication.

---

## 12. Can SSO use something other than OAuth/OIDC?

Yes.

SSO can be implemented using different protocols, including:

- SAML 2.0.
- OpenID Connect.
- Kerberos.

SSO is a capability or user experience, not a single protocol.

---

## 13. Interview Questions

### Q1. What is SSO?

SSO is a mechanism that allows users to authenticate once through a centralized Identity Provider and access multiple applications without repeatedly logging in.

### Q2. What is OAuth?

OAuth 2.0 is an authorization framework that allows applications to obtain access to protected resources through tokens instead of directly sharing user credentials.

### Q3. What is JWT?

JWT is a compact token format used to represent claims. It typically consists of a header, payload and signature.

### Q4. What is OIDC?

OIDC is an identity layer built on OAuth 2.0 that provides standardized user authentication and identity information.

### Q5. What is the difference between OAuth and OIDC?

OAuth primarily handles authorization, while OIDC adds standardized authentication and identity capabilities on top of OAuth.

### Q6. What is the difference between ID Token and Access Token?

An ID Token communicates information about the authenticated user to the client. An Access Token is used to access protected resources.

### Q7. Is JWT mandatory in OAuth?

No. OAuth does not require access tokens to be JWTs. Access tokens may use other formats.

### Q8. Is SSO a protocol?

No. SSO is a capability or authentication experience that can be implemented using protocols such as SAML or OIDC.

### Q9. Can SSO use SAML?

Yes. SAML is widely used for enterprise Single Sign-On.

### Q10. Why do we use an Identity Provider?

An Identity Provider centralizes user authentication, identity management and security policies, allowing applications to rely on a trusted identity system.

---

## 14. One-Line Revision

- **SSO:** Authenticate once and access multiple applications.
- **OAuth:** Authorization framework.
- **OIDC:** Authentication and identity layer on OAuth 2.0.
- **JWT:** Token format.
- **ID Token:** Information about the authentication of a user.
- **Access Token:** Token used to access protected resources.
- **IdP:** System responsible for authentication and identity.


