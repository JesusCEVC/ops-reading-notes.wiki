## XSS with w3af, DVWA


### Explain how a cross-site scripting attack works in non-technical terms.
- Cross-site scripting is a web vulnerability where an attacker inserts harmful code into a trusted website's user input, exploiting the site's lack of proper validation and endangering other users who view the compromised content.

### What are the three types of XSS attacks?
-Stored XSS is a type of attack wwhere malicious code is permanently stored on the targeted website. When other users visit the affected page, the code is served to their browsers, leading to potential exploitation.
- Reflected XSS is when malicious code is embedded in a URL or some other input that is immediately reflected back to the user. When the user clicks on a crafted link or submits a manipulated form, the malicious code gets executed.
- DOM-based XSS occurs when the client-side script in the victim's browser manipulates the Document Object Model (DOM) incorrectly, allowing an attacker to inject malicious code that will be executed.

### If an attacker successfully exploits a XSS vulnerability, what malicious actions would they be able to perform?
-Stealing sensitive user information, including login credentials, personal data, or financial details.
- Hijacking user sessions, allowing the attacker to impersonate the victim and perform actions on their behalf.
- Defacing websites by modifying the content displayed to users.
- Distributing malware to unsuspecting visitors of the compromised website.
- Redirecting users to other malicious websites.

### What are some security controls that can be implemented to prevent XSS attacks?
- Input validation and output encoding ensure that the user input is checked and cleaned to prevent any malicious code, while encoding output to prevent browsers from interpreting it as executable.
- Content Security Policy defines trusted content sources and restricts the execution of scripts from unauthorized origins, enhancing website security.
- Secure coding practices follow secure coding, including utilizing frameworks and libraries with built-in XSS protection, to reduce the risk of vulnerabilities in applications.
- Regular security updates and patches keep software and systems up to date by applying security updates and patches, ensuring XSS vulnerabilities are addressed.
- User education and awareness is about the potential dangers of suspicious links and untrusted websites, granting the ability to recognize and avoid actions that could lead to XSS attacks.


## Thing I'd like to know more about
