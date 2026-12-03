# SQL Injection in WHERE Clause

## 1. Lab Overview

- **Platform:** PortSwigger Web Security Academy
- **Lab:** SQL injection vulnerability in WHERE clause allowing retrieval of hidden data
- **Vulnerability:** SQL Injection
- **Difficulty:** Apprentice
- **Tools:** Web Browser, Burp Suite
- **Status:** Solved

## 2. Lab Objective

The goal of this lab is to exploit a SQL Injection vulnerability in the product category filter to retrieve hidden, unreleased products.

## 3. Vulnerability Description

SQL Injection happens when an application includes user input directly in an SQL query without properly handling it.

In this lab, the application uses the category parameter to filter products. However, the input is not properly handled, allowing the SQL query to be modified and the original filtering conditions to be bypassed.

## 4. Testing Methodology

The product category filter was tested to check whether user input could interfere with the SQL query.

The request was inspected using Burp Suite. The category parameter was modified with an SQL Injection payload, and the server response was checked to identify whether hidden products could be retrieved.

## 5. Steps to Reproduce

1. Open the lab from PortSwigger Web Security Academy and access the lab website.
2. Select a product category, such as **Gifts**.
3. Open Burp Suite and navigate to **Proxy > HTTP history**.
4. Find the request containing the category parameter.
5. Send the request to **Repeater**.
6. Locate the category parameter in the request.
7. Modify its value using the following payload:

   ```sql
   '+OR+1=1--
   ```

8. Click **Send** to submit the modified request.
9. Check the server response and observe the products displayed.
10. The application displays all products, including unreleased products, and the lab is successfully solved.

## 6. Exploitation Process

The original SQL query used by the application is:

```sql
SELECT * FROM products
WHERE category = 'Gifts'
AND released = 1;
```

The injected payload modifies the query to:

```sql
SELECT * FROM products
WHERE category = 'Gifts'
OR 1=1--' AND released = 1;
```

The payload works as follows:

- `'` closes the original category string.
- `OR 1=1` adds a condition that is always true.
- `--` comments out the remaining part of the query, including the `released = 1` condition.

As a result, the original category filter and the published-products condition are bypassed, allowing the application to display all products, including hidden ones.

The lab was successfully solved after retrieving the unreleased products.

## 7. Evidence & Screenshots

The following screenshots will show the original request, the injected payload, and the retrieved hidden products.

### 1. Original Request

Shows the original HTTP request containing the product category parameter.

![Original Request](./screenshots/01-original-request.png)

### 2. Modified Request

Shows the category parameter after adding the SQL Injection payload.

![Modified Request](./screenshots/02-modified-request.png)

### 3. Hidden Products Response

Shows the server response displaying products that were previously hidden.

![Hidden Products Response](./screenshots/03-hidden-products.png)

## 8. Impact

A SQL Injection vulnerability in a product filter can allow attackers to bypass application restrictions and retrieve data that should not be publicly accessible.

In this lab, the vulnerability allowed access to unreleased products by modifying the SQL query conditions.

## 9. Remediation

To prevent this type of SQL Injection:

- Use Parameterized Queries (Prepared Statements).
- Avoid directly concatenating user input into SQL queries.
- Validate user input where appropriate.
- Apply the principle of least privilege to database accounts.
- Handle database queries securely.

## 10. Key Takeaways

- Learned how SQL Injection can affect database queries.
- Understood how user input can modify the `WHERE` clause.
- Used `OR 1=1` to create a condition that is always true.
- Learned how SQL comments can remove the remaining part of a query.
- Retrieved hidden products by bypassing the original filtering conditions.

## References

- [PortSwigger Web Security Academy - SQL Injection](https://portswigger.net/web-security/sql-injection)
- [PortSwigger Lab - SQL Injection vulnerability in WHERE clause allowing retrieval of hidden data](https://portswigger.net/web-security/sql-injection/lab-retrieve-hidden-data)
