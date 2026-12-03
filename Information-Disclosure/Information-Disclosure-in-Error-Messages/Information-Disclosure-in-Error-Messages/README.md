# Information Disclosure in Error Messages

## 1. Lab Overview

- **Platform:** PortSwigger Web Security Academy
- **Lab:** Information Disclosure in Error Messages
- **Vulnerability:** Information Disclosure
- **Difficulty:** Apprentice
- **Tools:** Burp Suite
- **Status:** Solved

## 2. Lab Objective

The goal of this lab is to find out which web framework is used by the application by checking the error messages returned after sending invalid input.

## 3. Vulnerability Description

Information Disclosure happens when a website shows information that should not be visible to users.

In this lab, the application returns a detailed error message when an invalid product ID is submitted. This message reveals technical information about the framework used by the application, including its version.

## 4. Testing Methodology

Burp Suite was used to capture and inspect the application's HTTP requests and responses.

The request was sent to Burp Repeater to test how the application handles an invalid product ID.

## 5. Steps to Reproduce

1. Open the lab from PortSwigger Web Security Academy.
2. Once the lab website opens, navigate to a product page.
3. Open Burp Suite and go to Proxy -> HTTP history.
4. Find the request:
   `GET /product?productId=19`
5. Right-click the request and select **Send to Repeater**.
6. In Repeater, change the product ID from `19` to `abc`.
7. Click **Send** to submit the modified request.
8. Check the response for detailed error information.

## 6. Exploitation Process

After sending the modified request, the application returned:

`500 Internal Server Error`

The response included a Java error called `NumberFormatException` and a stack trace.

By checking the error details, the framework and its version were identified as:

**Apache Struts 2.3.31**

This information was used to complete the lab.

## 7. Evidence & Screenshots

The following screenshots show the main steps and the result of the test.

### Screenshot 1: Original Request

The original product request captured in Burp Suite.

![Original Request](./screenshots/01-original-request.png)

### Screenshot 2: Modified Request

The product ID was changed from `19` to `abc` in Burp Repeater.

![Modified Request](./screenshots/02-modified-request.png)

### Screenshot 3: Error Response

The server returned a detailed error message that revealed the framework version.

![Error Response](./screenshots/03-error-response.png)

## 8. Impact

Detailed error messages can reveal internal information about a web application.

In this case, the application exposed its framework name and version. An attacker could use this information to look for known weaknesses in the framework and identify possible attack paths.

## 9. Remediation

To prevent this type of information disclosure:

- Show general error messages to users instead of detailed technical errors.
- Disable debugging features in production.
- Keep frameworks and libraries updated.
- Store detailed error information in server logs instead of displaying it to users.

## 10. Key Takeaways

- Learned how to inspect HTTP requests and responses using Burp Suite.
- Practiced modifying request parameters in Burp Repeater.
- Learned how invalid input can trigger detailed error messages.
- Identified Apache Struts 2.3.31 from the error response.
- Understood why detailed error messages can be a security risk.

## References

- [PortSwigger Web Security Academy - Information Disclosure](https://portswigger.net/web-security/information-disclosure)
- [PortSwigger Lab - Information Disclosure in Error Messages](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-in-error-messages)
