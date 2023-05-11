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
- VPC flow logs that provide network traffic data like the source and destination IP addresses, ports, and protocols. These can be used to identify malicious traffic.
- AWS CloudTrail event logs record all API activity within an AWS environment, including who may have performed any actions and what resources were affected, which could then be used to identify suspicious behavior.
- DNS logs record DNS queries and responses, ientifying potentially malicious domain names and IP addresses.
- By integrating GuardDuty with AWS Threat Intelligence feeds. This can provide up-to-date information about malicious IP addresses, domains, and other indicators of compromise. GuardDuty can also integrate with other third-party threat intelligence feeds to enhance its threat detection capabilities.

### How does GuardDuty use access behavior to spot potential malicious activity?
- GuardDuty uses access behavior to detect threats by establishing what is normal behavior, then searching for deviations from saidstandard. By analyzing user and entity behavior across AWS services it may detect unusual login locations, failed login attempts, and unexpected changes to resources.