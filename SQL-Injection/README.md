
# SQL Injection (SQLi)

## 1. Overview

SQL Injection (SQLi) is a web security vulnerability that occurs when an application allows user input to interfere with SQL queries sent to its database.

This can allow attackers to access data that should not normally be available to them, modify existing data, or delete database records.

In some cases, SQL Injection can also be used to compromise the underlying server or perform denial-of-service attacks.

## 2. How SQL Injection Works

Web applications often use SQL queries to retrieve information from databases.

For example, an online shopping application may use the following query to display products from a specific category:

```sql
SELECT * FROM products
WHERE category = 'Gifts'
AND released = 1;
```

In this query:

- `SELECT *` retrieves all columns.
- `FROM products` specifies the products table.
- `category = 'Gifts'` selects products from the Gifts category.
- `released = 1` displays only published products.

If the application handles user input insecurely, an attacker may inject SQL code to modify the original query and change its behavior.

## 3. Common SQL Injection Techniques

### Retrieving Hidden Data
Modifying a SQL query to retrieve additional information, including data that is normally hidden from users.

### Subverting Application Logic
Changing the conditions of a SQL query to bypass application functionality, such as authentication checks.

### UNION-Based SQL Injection
Using the `UNION` operator to retrieve data from other database tables through the application's response.

### Blind SQL Injection
Exploiting SQL injection vulnerabilities when the application does not directly return query results or database errors. Information can be inferred from differences in application responses or response times.

## 4. Detecting SQL Injection

SQL Injection vulnerabilities can be tested manually by submitting different inputs and observing how the application responds.

Common testing techniques include:

- **Single Quote (`'`):** Checking for database errors or unexpected behavior.
- **SQL Syntax:** Testing expressions that evaluate to the original value or a different value.
- **Boolean Conditions:** Using conditions such as `OR 1=1` and `OR 1=2` to compare application responses.
- **Time Delays:** Using payloads that cause a delay in the database response.
- **OAST Testing:** Monitoring out-of-band network interactions triggered by SQL queries.

Burp Scanner can also help identify SQL Injection vulnerabilities.

## 5. Where SQL Injection Can Occur

SQL Injection vulnerabilities are not limited to the `WHERE` clause. They can occur in different parts of SQL statements, including:

- `UPDATE` statements, within updated values or the `WHERE` clause.
- `INSERT` statements, within inserted values.
- `SELECT` statements, within table or column names.
- `SELECT` statements, within the `ORDER BY` clause.

## 6. Impact

A successful SQL Injection attack may lead to:

- Unauthorized access to sensitive information.
- Exposure of passwords and personal user data.
- Access to credit card details.
- Modification or deletion of database records.
- Compromise of the underlying server or back-end infrastructure in some cases.
- Denial-of-service attacks.

## 7. Prevention

The most effective way to prevent SQL Injection is to use **Parameterized Queries (Prepared Statements)** instead of directly combining user input with SQL statements.

Other important security practices include:

- Validate user input.
- Avoid directly concatenating untrusted input into SQL queries.
- Use allowlists for table names, column names, and other query parts that cannot use parameters.
- Apply the principle of least privilege to database accounts.

## 8. Practical Learning

This section contains practical SQL Injection labs completed through PortSwigger Web Security Academy.

Each lab includes its objective, testing methodology, reproduction steps, exploitation process, evidence, impact, remediation, and key takeaways.

## 9. References

- [PortSwigger Web Security Academy – SQL Injection](https://portswigger.net/web-security/sql-injection)
- [PortSwigger – SQL Injection Cheat Sheet](https://portswigger.net/web-security/sql-injection/cheat-sheet)
