# Ops 401:Readings 13: Reconstructing a Cloud Attack with Splunk


*This topic is relevant because it discusses the lessoned learned from a Capital One Breach* 





## **What were the three commands used for the attack?**

 **Codefor3commandsusedfortheattack**  

*Get Credentials*-First command when executed obtained security credentials known as -WAF-Role account(anIAMaccount)foran elevated role access AWSWeb Application Firewall(WAF) 

*List Buckets*-Second command, when executed, used the security credentials  -WAF-Role account to list files and folders (akaS3buckets) 

*Download Files* -Third command, when executed used the*****-WAF-Role account to down load files that were accessible by the credentials.

## **What misconfiguration of AWS components allowed the attacker to access sensitive data?**

- TheattackeridentifiedamisconfiguredWAFthatenabledaccessingthecorrespondingAWSEC2instance/ ECS task*metadata*using Server-side Request Forgery(SSRF)and call them etadata service end point using

## **What are two of the AWS Governance practices that could have prevented such attack?**


1.Reviewallaccesspathsandpermissionsfromhumanidentitiesornon-humanidentities(e.g.,ec2 machine)to data storages (e.g.,S3buckets).Use Cloud Infrastructure Entitlement Management (CIEM)solutionstoautomatethedetectionofover-privilegedidentitiesandover-exposeddata. 

2. AWSlistsafewbasicsherehttps://aws.amazon.com/premiumsupport/knowledge-center/secure- s3-resources/.ZscalerWorkloadPosturewithCloudSecurityPostureManagement(CSPM)automates100’softhesepolicies.It provides security and complianceviewsacrossallAWS, includingverificationoftheuseofversion2oftheEC2Metadataserviceinsteadofversion1that would have prevented the compromise of the credentials.

[Refrences](chrome-extension://efaidnbmnnnibpcajpcglclefindmkaj/https://www.zscaler.com/resources/white-papers/capital-one-data-breach.pdf)


### *Things I want to know more about.* 
- who takes the fall for something like this occurred?