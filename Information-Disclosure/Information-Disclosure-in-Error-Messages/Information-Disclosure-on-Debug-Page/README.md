# Information Disclosure on Debug Page

## 1. Lab Overview

- **Platform:** PortSwigger Web Security Academy
- **Lab:** Information Disclosure on Debug Page
- **Vulnerability:** Information Disclosure
- **Difficulty:** Apprentice
- **Tools:** Web Browser
- **Status:** Solved

## 2. Lab Objective

The goal of this lab is to find the debug page and obtain the `SECRET_KEY` environment variable exposed by the application.

## 3. Vulnerability Description

Information Disclosure happens when a website exposes information that should not be available to users.

In this lab, the application contains a debug page that displays internal information, including sensitive environment variables.

## 4. Testing Methodology

The website was checked for publicly accessible files and directories.

The testing started by checking the `robots.txt` file. After that, a directory was found that contained a PHP information page. The page was inspected to find the required environment variable.

## 5. Steps to Reproduce

1. Open the lab from PortSwigger Web Security Academy and access the lab website.
2. First, try to access the `robots.txt` file by adding `/robots.txt` to the website URL.
3. The page returns **Not Found**, so this path does not reveal any useful information.
4. Next, try accessing the `/cgi-bin/` directory.
5. The website displays a directory listing containing a file named `phpinfo.php`.
6. Open the `phpinfo.php` file to view the PHP information page.
7. Use `Ctrl + F` in the browser and search for `SECRET_KEY`.
8. Find the value of the environment variable displayed in the page.
9. Copy the value and submit it in the lab to complete the challenge.

## 6. Exploitation Process

The `/robots.txt` path did not reveal any useful information.

However, accessing `/cgi-bin/` showed a directory listing with a file named `phpinfo.php`.

After opening the file, the page displayed PHP configuration and environment information.

By searching for `SECRET_KEY`, the following environment variable was found:

**Variable:** `$_SERVER['SECRET_KEY']`

**Exposed value:** The SECRET_KEY value displayed in the lab's PHP information page.

The value was submitted to the lab, and the lab was successfully solved.

## 7. Evidence & Screenshots

The following screenshots will show the main testing steps and the information found.

### 1. Robots.txt Response

Shows that accessing `/robots.txt` returned a Not Found response.

![Robots.txt Response](./screenshots/01-robots-not-found.png)

### 2. CGI-BIN Directory Listing

Shows the `/cgi-bin/` directory listing and the discovered `phpinfo.php` file.

![CGI-BIN Directory](./screenshots/02-cgi-bin-directory.png)

### 3. PHP Information Page

Shows the PHP information page opened in the browser.

![PHP Info Page](./screenshots/03-phpinfo-page.png)

### 4. SECRET_KEY Disclosure

Shows the exposed `SECRET_KEY` environment variable.

![SECRET_KEY](./screenshots/04-secret-key.png)

## 8. Impact

Exposing a debug page can reveal sensitive information about the application and its environment.

In this lab, the page exposed the `SECRET_KEY` environment variable. If such information is accessible to unauthorized users in a real application, it may create serious security risks depending on how the secret is used.

## 9. Remediation

To prevent this type of information disclosure:

- Remove or disable debug pages in production.
- Do not expose PHP information pages to public users.
- Restrict access to internal files and directories.
- Avoid displaying sensitive environment variables.
- Review the server configuration before deploying the application.

## 10. Key Takeaways

- Learned how to check common website paths during security testing.
- Understood how directory listings can reveal hidden files.
- Found a PHP information page inside the `/cgi-bin/` directory.
- Learned how to search for environment variables using the browser.
- Identified the exposed `SECRET_KEY` and used it to solve the lab.

## References

- [PortSwigger Web Security Academy - Information Disclosure](https://portswigger.net/web-security/information-disclosure)
- [PortSwigger Lab - Information Disclosure on Debug Page](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-on-debug-page)
