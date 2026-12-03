# SQL Injection Login Bypass

## 1. Lab Overview

- **Platform:** PortSwigger Web Security Academy
- **Lab:** SQL injection vulnerability allowing login bypass
- **Vulnerability:** SQL Injection
- **Difficulty:** Apprentice
- **Tools:** Web Browser, Burp Suite
- **Status:** Solved

## 2. Lab Objective

The goal of this lab is to exploit a SQL Injection vulnerability in the login function to access the application as the `administrator` user without knowing the password.

## 3. Vulnerability Description

SQL Injection happens when an application includes user input directly in an SQL query without properly handling it.

In this lab, the login function is vulnerable because the username parameter can be modified to change the logic of the authentication query.

This allows an attacker to bypass the password verification and log in as the administrator.

## 4. Testing Methodology

The login functionality was tested to identify whether user input could interfere with the authentication SQL query.

Burp Suite was used to intercept the login request, modify the username parameter, and observe the server response to determine whether authentication could be bypassed.

## 5. Steps to Reproduce

1. Open the lab from PortSwigger Web Security Academy and access the lab website.
2. Navigate to the login page.
3. Open Burp Suite and enable request interception.
4. Enter `administrator` in the username field.
5. Enter any value in the password field.
6. Submit the login form.
7. Intercept the login request in Burp Suite.
8. Send the request to **Repeater**.
9. Modify the `username` parameter using the following payload:

   ```sql
   administrator'--
   ```

10. Click **Send** to submit the modified request.
11. Observe the response and verify that the application logs in as the administrator.

## 6. Exploitation Process

The original SQL query used by the application is:

```sql id="y9x7kw"
SELECT * FROM users
WHERE username = 'administrator'
AND password = 'password';
```

The injected payload modifies the query to:

```sql id="n8h2pm"
SELECT * FROM users
WHERE username = 'administrator'--'
AND password = '';
```

The payload works as follows:

- `'` closes the original username string.
- `--` comments out the remaining part of the SQL query, including the password condition.

As a result, the database checks only the username and ignores the password condition.

The application authenticates the user as `administrator`, and the lab is successfully solved.

## 7. Evidence & Screenshots

The following screenshots will show the modified login request and the successful administrator login.

### 1. Original Login Request

Shows the login request containing the username and password parameters.

![Original Login Request](./screenshots/01-original-login-request.png)

### 2. Modified Login Request

Shows the username parameter after adding the SQL Injection payload.

![Modified Login Request](./screenshots/02-modified-login-request.png)

### 3. Administrator Login

Shows the application after successfully logging in as the administrator.

![Administrator Login](./screenshots/03-administrator-login.png)

## 8. Impact

A SQL Injection vulnerability in the login function can allow attackers to bypass authentication without knowing valid credentials.

In this lab, the vulnerability allowed access to the administrator account by modifying the SQL query and removing the password verification condition.

## 9. Remediation

To prevent this type of SQL Injection:

- Use Parameterized Queries (Prepared Statements).
- Avoid directly concatenating user input into SQL queries.
- Apply proper input handling in authentication functions.
- Store passwords securely using strong password hashing.
- Handle authentication queries securely.

## 10. Key Takeaways

- Learned how SQL Injection can affect login functionality.
- Understood how user input can modify authentication queries.
- Used a single quote to close the original username string.
- Learned how `--` comments can remove the password condition.
- Understood how SQL Injection can lead to authentication bypass.

## References

- [PortSwigger Web Security Academy - SQL Injection](https://portswigger.net/web-security/sql-injection)
- [PortSwigger Lab - SQL injection vulnerability allowing login bypass](https://portswigger.net/web-security/sql-injection/lab-login-bypass)
