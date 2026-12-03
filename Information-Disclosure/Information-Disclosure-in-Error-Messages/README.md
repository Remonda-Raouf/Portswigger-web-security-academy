# Information Disclosure

## 1. What is Information Disclosure?

Information Disclosure, also known as Information Leakage, is a web application vulnerability that occurs when a website unintentionally exposes sensitive information to users or potential attackers.

The disclosed information may include:

- **User Data:** Information belonging to other users, such as usernames or financial details.
- **Business Information:** Sensitive commercial or business-related data.
- **Technical Information:** Details about the website, its internal structure, technologies, or infrastructure.

Although technical information may not always cause immediate harm, it can help attackers understand the application and identify additional attack surfaces that may contain other vulnerabilities.

## 2. Examples of Information Disclosure

Information disclosure can occur in different ways, including:

- **Exposed Directories:** Revealing hidden directories, their structure, or contents through `robots.txt` files or directory listings.
- **Backup Files:** Accidentally exposing source code through temporary or backup files.
- **Verbose Error Messages:** Revealing database table names, column names, or internal application details through error responses.
- **Sensitive Data Exposure:** Making confidential information, such as credit card details, accessible to unauthorized users.
- **Hard-coded Credentials:** Exposing API keys, IP addresses, database credentials, or other sensitive information in source code.
- **Behavioral Differences:** Returning different responses depending on whether a resource or username exists, allowing attackers to identify valid information.

## 3. How Do Information Disclosure Vulnerabilities Arise?

According to PortSwigger, these vulnerabilities can generally arise from three main causes:

### 3.1 Failure to Remove Internal Content

Internal information may accidentally remain accessible in publicly available content.

For example, developer comments in HTML markup may expose information that was not intended to be visible in a production environment.

### 3.2 Insecure Configuration

Incorrect security configurations may expose sensitive information.

For example:
- Debugging and diagnostic features left enabled in production.
- Default configurations that display overly detailed error messages.
- Unnecessary features enabled in third-party technologies.

### 3.3 Flawed Design and Behavior

The application's design or response behavior may unintentionally reveal sensitive information.

For example, returning different error responses for different conditions may allow attackers to enumerate valid usernames or credentials.

## 4. Impact of Information Disclosure

The impact depends on the type and sensitivity of the exposed information.

- **Direct Impact:** Exposure of sensitive user or business information can directly affect individuals or organizations. For example, leaked customer credit card details may lead to serious consequences.
- **Indirect Impact:** Technical details, such as directory structures or framework versions, may help attackers identify weaknesses and develop further attacks.

Therefore, the severity depends on what information is exposed and how an attacker could use it.

## 5. Assessing the Severity

Not every information disclosure issue represents a high-severity vulnerability.

When assessing its severity, it is important to consider:

- What information has been exposed?
- Is the information sensitive or publicly accessible?
- Can the disclosed information be used to identify or exploit another vulnerability?
- What is the potential impact on users or the organization?

For example, discovering a framework version may have limited impact if the version is fully patched. However, if the application uses an outdated version with a known vulnerability, the disclosure may help an attacker identify a practical exploitation opportunity.

The focus should be on the actual impact and exploitability of the disclosed information, rather than simply the presence of exposed technical details.

## 6. How to Prevent Information Disclosure

PortSwigger recommends several practices to reduce the risk of information disclosure:

- Use generic error messages instead of exposing internal technical details.
- Audit application code during development and quality assurance processes.
- Remove unnecessary developer comments and internal information from public content.
- Disable debugging and diagnostic features in production environments.
- Review third-party technologies and their configuration settings.
- Ensure that everyone involved in development understands what information must be treated as sensitive.

## 7. Practical Learning

This category focuses on identifying and understanding different information disclosure scenarios through hands-on security testing.

The practical exercises in this repository are performed in authorized PortSwigger Web Security Academy labs.

### Labs Completed

- [Information Disclosure in Error Messages](./Information-Disclosure-in-Error-Messages/)

## References

- [PortSwigger Web Security Academy – Information Disclosure Vulnerabilities](https://portswigger.net/web-security/information-disclosure)
