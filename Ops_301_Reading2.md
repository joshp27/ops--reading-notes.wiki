# Ops 301: Reading 2


*This topic is relevant because it discusses what what is a Port Scanner and how it works.

# **What is a Port Scanner and How Does it Work?**

## *What is a port?*
> A port is a virtual location where networking communication starts and ends (in a nutshell).

## *What does a port scanner send to a port to check the current status?*
>A port scanner sends a TCP or UDP network packet and asks the port about their current status. The three types of responses are below:
## *When a port scanner sends a request to connect, what are the three possible responses? Describe them.*
- **Open, Accepted:** The computer responds and asks if there is anything it can do for you.
- **Closed, Not Listening:** The computer responds that “This port is currently in use and unavailable at this time.”
- **Filtered, Dropped, Blocked:** The computer doesn’t even bother to respond.
## *What is the difference between TCP and UDP?*
> Open, Accepted: The computer responds and asks if there is anything it can do for you.
Closed, Not Listening: The computer responds that “This port is currently in use and unavailable at this time.”
Filtered, Dropped, Blocked: The computer doesn’t even bother to respond.
# **Common Ports**

## List and describe the ports used for the following:
- **Telnet:** Port 23 is typically used by the Telnet protocol. Telnet commonly provides remote access to a variety of communications systems.

- **SSH:** Port 22. The port is used for Secure Shell (SSH) communication and allows remote administration access to the VM. In general, traffic is encrypted using password authentication.
- **DNS:** Port 53. The purpose of DNS is to translate a domain name into the appropriate IP address. This is done by looking up the dns records of the requested domain.
- **SMTP:** Port 25 is the standard channel used to transmit email communication. This protocol uses SMTP servers that communicate with one another to send an email from a sender to a recipient.
- **HTTP:** Port 80. Hypertext Transfer Protocol (HTTP) is an application-layer protocol for transmitting hypermedia documents, such as HTML. It was designed for communication between web browsers and web servers, but it can also be used for other purposes.
- **HTTPS:** Port 443. Hypertext Transfer Protocol Secure (HTTPS) is a protocol that secures communication and data transfer between a user's web browser and a website. 
- **RDP:** Port 3389. Remote desktop protocol (RDP) is a secure network communications protocol developed by Microsoft. It enables network administrators to remotely diagnose problems that individual users encounter and gives users remote access to their physical work desktop computers.
- **Ping:** A ping scan is an automated blast of many ICMP echo requests to different targets to see who responds. Ping scans aren’t technically port scanning techniques, as the best you can get back is that there is a computer on the other end, but it’s related and usually the first task before you do a port scan.

-[Note Refrences](https://www.varonis.com/blog/port-scanning-techniques) 
--- 
## Things I want to know more about
- How many ports are there?