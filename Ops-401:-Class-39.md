## SQLi with Burp Suite, WebGoat

### What is SQL injection?
- It's a type of cyber attack where a hacker manipulates a website's login form by inserting certain characters or phrases in the input fields. This manipulation tricks the website's database into executing unintended SQL commands, potentially granting the hacker unauthorized access to sensitive information or allowing them to modify or delete data. By implementing security measures like input validation and user input sanitization, web applications can safeguard against SQL injection attacks.

### Can you give an example of how a hacker could use SQL injection to gain unauthorized access?
- Hypothetically, a website with a login page that verifies user credentials by querying a database. Exploiting a SQL injection vulnerability, a hacker could enter a username like "admin' OR '1'='1'," manipulating the query's structure. This injection alters the query's behavior, retrieving all user records without needing a valid password. By implementing input validation and sanitization techniques, websites can protect against such unauthorized access attempts, ensuring user inputs are treated as data and not executable code.

### What are some ways to prevent SQL injection attacks on a web server?
- Validate and sanitize user inputs and use parameterized queries to prevent SQL injection attacks.
- Follow the principle of least privilege for the database user account used by the web application to minimize potential damage from SQL injection attacks.
- Implement strict access controls, proper authentication, and authorization mechanisms to restrict user privileges and protect the database.
- Keep the web application, database, and software up to date with security patches to safeguard against known vulnerabilities.
- Deploy a web application firewall (WAF) to detect and block SQL injection attempts by analyzing and filtering web traffic.
- Educate developers on secure coding practices, emphasizing input validation, parameterized queries, and regularly review and audit the code for potential vulnerabilities.

## Things I'd like to know more about