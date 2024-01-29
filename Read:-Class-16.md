Looks like cloud identity and access management will be the topic of the day.

What were the three commands used for the attack?

- Get Credentials, list buckets, download files. It seems like the Splunk assignments followed these steps. 

What misconfiguration of AWS components allowed the attacker to access sensitive data?

- At the application layer they made a misconfiguration that involved the firewall, and they exploited the permissions.

What are two of the AWS Governance practices that could have prevented such attack?

- Review all access paths and permissions. cloudtrail, include condition statements within the IAM role. Don't allow EC2 instances to have IAM roles that allow replacement of other rules etc.

### I will always have questions about every single area of cyber security. If I think I know the answer today, they have it scheduled to be changed tomorrow.

- Resources: https://www.zscaler.com/resources/white-papers/capital-one-data-breach.pdf
