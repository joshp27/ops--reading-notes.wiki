# Ops 401:Readings 19: Cloud Detective Controls


*This topic is relevant because it explain what Cloud Detective Controls is.





## **What are some of the IoCs that GuardDuty can detect?**

1. Unauthorized API calls: GuardDuty can detect suspicious API calls made to AWS services using compromised credentials or unauthorized access attempts.

2. Malware and Trojan activity: It can identify communication with known malware command and control servers or instances exhibiting behavior consistent with Trojans.

3. Cryptocurrency mining: GuardDuty can detect instances that are compromised and being used for unauthorized cryptocurrency mining activities.

## **What are some of the data sources which GuardDuty can use?**

1. AWS CloudTrail event logs
2. How GuardDuty handles AWS CloudTrail global events
3. AWS CloudTrail management events
4. VPC Flow Logs
5. DNS logs

## **How does GuardDuty use access behavior to spot potential malicious activity?**

1. User and Entity Behavior Analytics (UEBA): GuardDuty employs UEBA techniques to establish a baseline of normal behavior for users and entities within your AWS environment. It analyzes factors such as user login patterns, IP address geolocation, and resource access patterns. Deviations from the established baseline can indicate potential malicious activity.

2. Anomalous API Calls: GuardDuty examines API call patterns and compares them to normal usage. It looks for unusual or suspicious API call volumes, rates, or types. For example, a sudden surge in API calls or repeated failed login attempts can be indicators of a brute-force attack or unauthorized access.

3. Privilege Escalation Detection: GuardDuty monitors privilege escalation attempts within your environment. It looks for changes in user permissions or attempts to elevate privileges beyond normal access levels. Unusual privilege escalation activities can indicate an attempt to gain unauthorized access or compromise an account.


[Refrences](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)


### *Things I want to know more about.* 
