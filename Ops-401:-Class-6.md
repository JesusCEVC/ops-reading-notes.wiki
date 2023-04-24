## Data file encryption

### You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?
- To ensure confidentiality, only authorized users may have access to data by implementing access control. For example: usernames, passwords, and firewalls.
- Maintaining integrity means guaranteeing that data remains untampered with or unassessed during transmission and storage through implementing signatures, or hashing.
- Availability can be ensured by keeping the data available to authorized users when needed in implementing backup and recovery strategies, redundancy, and fault-tolerant systems.

### Explain how hashing verifies data integrity using non-technical terms.
- Hashing keeps the integrity of the data intact. If you take a file or message and run it through an algorithm which makes a string of characters, a hash. If the file or message is changed in any way, even by a single bit, the hash will change. Then we can compare the original with the new string and determine if the data has been messed with.

### How is hashing and encryption different?
- Hashing is Integrity and Encryption is Confidentiality. In hashing, you have a verifiable base state of the data. In encrypting, you turn the data into a cypher to protect it.

## Things I'd like to know more about