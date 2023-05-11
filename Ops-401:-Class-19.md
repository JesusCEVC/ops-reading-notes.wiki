## Cloud Detective Controls

### What are some of the IoCs that GuardDuty can detect?
#### Amazon GuardDuty can detect a variety of indicators of compromise (IoCs) related to malicious activity, including:
- Port scanning, which involves scanning a network for open ports and services to identify potential vulnerabilities that can be exploited.
- Remote access, which includes attempts to access AWS resources from unauthorized IP addresses, or suspicious user accounts.
- GuardDuty can monitor DNS requests and domain generation algorithms as well as other suspicious patterns indicating malevolent activity.
- GuardDuty can also detect instances where malware or viruses are downloaded/executed on your resources.
- Finally, GuardDuty can detect unauthorized changes to an AWS environment, like deploying new instances or the configuration of security group rules.

### What are some of the data sources which GuardDuty can use?
#### Amazon GuardDuty can use a variety of data sources to detect potential security threats, including:
- VPC Flow Logs: These logs provide network traffic data, including the source and destination IP addresses, ports, and protocols, which can be used to identify potentially malicious traffic.
- AWS CloudTrail event logs: These logs record all API activity within your AWS environment, including who performed the action and what resources were affected, which can be used to identify suspicious behavior.
- DNS logs: These logs record DNS queries and responses, which can be used to identify potentially malicious domain names and IP addresses.
- AWS Threat Intelligence feeds: GuardDuty integrates with AWS Threat Intelligence feeds, which provide up-to-date information about known malicious IP addresses, domains, and other indicators of compromise.
- Other third-party threat intelligence feeds: GuardDuty can also integrate with other third-party threat intelligence feeds to enhance its threat detection capabilities.

### How does GuardDuty use access behavior to spot potential malicious activity?
- GuardDuty uses access behavior to detect threats by establishing what is normal behavior, then searching for deviations from saidstandard. By analyzing user and entity behavior across AWS services it may detect unusual login locations, failed login attempts, and unexpected changes to resources.