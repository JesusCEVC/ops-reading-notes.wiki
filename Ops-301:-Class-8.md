## RADIUS Authentication

### Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.
- Authentication is essentially proof of identity. Or, the ability to prove ones identity in response to their request to access something that is currently inaccessible.
- Authorization is the level of privilege someone or something may have in a given circumstance which allows them to do certain tasks that may need a specific level of authorization.
- Accounting is keeping logs on something and the monitoring of said events. Like having a security camera feed or a login history.
### What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?
- If the ACS server fails to authenticate, the admin should mention using a local database backup of a device to implement AAA.
### What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.
- The NAS sends authentication requests to the ACS server. Then, the server decides whether or not to permit access to the user regarding the network resource based on the credentials provided by said user. 


### What are the benefits of using RADIUS for authentication and authorization?
- Radius keeps computer networks safe by checking who is trying to access the network, and making sure they are allowed to do so. It also keeps track any traffic that may occur on said network. Specifically large networks can benefit due to ease of use and case to case customization.
### What is RADIUS and what does it stand for?
- Remote Authentication Dial In User Service.
### Research: What encryption algorithms does RADIUS use?
- An MD5 Hashing Algorhithm.

#Things I'd like to know more about