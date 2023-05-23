# Ops 401:Readings 27: Persistence


*This topic is relevant because it explain PowerShell Empire.





## **What is one of the major advantages of PowerShell Empire?**

- One of its major advantages is that it uses encrypted communication with the command and control server and made it difficult to detect its traffic, especially in large networks.

## **What are some of the APT groups that have been known to use PS Empire and into which step of the Cyber Kill Chain does the use of PS Empire fall?**

- PS Empire is a post-exploitation framework that is typically used by red teamers and penetration testers for legitimate security purposes. However, it is also possible for malicious actors, including advanced persistent threat (APT) groups, to utilize tools like PS Empire. Attribution of specific APT groups using PS Empire can be challenging, as adversaries often employ various tools and techniques to obfuscate their activities. It's important to note that information on APT group activities and tool usage is constantly evolving, and new developments may arise beyond my knowledge cutoff in September 2021.

## **What are the four main components needed to pull off an attack using PS Empire?**

- Payload Generation: The first step is to generate a malicious payload using PS Empire. This payload can be in the form of PowerShell scripts, DLLs, or other executable formats. The payload is designed to exploit vulnerabilities or deliver malicious functionality once executed on the target system.

- Delivery: The generated payload needs to be delivered to the target system. Various delivery methods can be used, such as email attachments, malicious websites, social engineering, or exploiting vulnerabilities in network services. The objective is to trick or coerce the victim into executing the payload.

- Exploitation: Once the payload is executed on the target system, it establishes a connection back to the attacker-controlled infrastructure. PS Empire facilitates the establishment of this connection and provides a command-and-control (C2) channel. The attacker gains remote access and control over the compromised system, allowing them to execute commands, escalate privileges, and move laterally within the network.

- Post-Exploitation: After gaining access to the target system, the attacker can perform various post-exploitation activities. PS Empire provides an extensive set of modules and capabilities that enable actions like reconnaissance, lateral movement, privilege escalation, persistence, data exfiltration, and other malicious operations. The specific actions depend on the attacker's objectives and the target environment.


[Refrences](https://www.bleepingcomputer.com/news/security/powershell-empire-framework-is-no-longer-maintained/)


### *Things I want to know more about.* 
