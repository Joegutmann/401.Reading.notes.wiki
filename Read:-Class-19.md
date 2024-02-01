We will be diving further into cloud detection and forensics.

### What are some of the IoCs that GuardDuty can detect?

- it can identify unexpected/unauthorized/malicious activity within AWS. This are escalation of privileges, use of exposed credentials, comms with malicious ips, api transactions, and other patterns.

### What are some of the data sources which GuardDuty can use?

- RDS login activity, EBS volumes, S3 logs, Runtime monitoring, and lambda network activity logs.

### How does GuardDuty use access behavior to spot potential malicious activity?

- You activate it, and it uses machine learning to processes foundational data sources within AWS in conjunction with threat intelligence feeds to keep up to date with threats and if they show any activity within the programs.

### I definitely want to keep plugging away at AWS, and will start working on going from aware of to familiar with in regards to more AWS systems. 

- Resources: https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html