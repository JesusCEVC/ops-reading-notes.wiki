## Pass the Hash with Mimikatz


### Name the six credential-gathering techniques which Mimikatz is able to perform and explain how two of them work.
- Pass-the-Hash allows an attacker to authenticate using the NTLM hash of a user's password, extracted from memory, without needing the plaintext password.

- Pass-the-Ticket involves extracting Kerberos ticket-granting tickets (TGTs) from memory to gain unauthorized access to other systems without requiring the user's credentials.

- Over-Pass the Hash attacks with administrative privileges, enabling lateral movement across the network and accessing additional resources.

- Pass-the-Cache exploits the Windows authentication cache to retrieve plaintext credentials, stored after initial authentication, granting unauthorized access to systems.

- Pass-the-Key focuses on extracting Kerberos keys from memory, allowing the attacker to impersonate users and authenticate to other systems within the Windows domain.

- Golden Ticket attack forges a Kerberos Ticket Granting Ticket (TGT) with arbitrary group membership and validity period, providing the attacker full control over the domain.


### What are four ways we can defend against Mimikatz attacks. Explain how two of the mitigations can stop Mimikatz.
- Regular patching keeps systems up to date with security patches mitigates vulnerabilities exploited by Mimikatz, reducing the risk of unauthorized access to the system.

- Credential guard windows security feature isolates and secures credentials in a protected environment, making it challenging for Mimikatz or similar tools to extract them from memory.

- Least Privilege Principle where least privilege limits administrative access, minimizing the impact of credential theft by restricting the attacker's control even if credentials are extracted.

- Multi-Factor Authentication adds an extra layer of security by requiring users to provide multiple authentication factors, such as a password and a unique token, making it significantly harder for attackers to impersonate users and gain unauthorized access, even if they have extracted credentials using Mimikatz.


## Things I'd like to know more about