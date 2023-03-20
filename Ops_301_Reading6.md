# Ops 301: Reading 6


*This topic is relevant because it discusses what Network Address Translations (NAT) are.

#

## *What is the main purpose for implementing NAT on a network?*
> To access the Internet, one public IP address is needed, but we can use a private IP address in our private network. The idea of NAT is to allow multiple devices to access the Internet through a single public address. To achieve this, the translation of a private IP address to a public IP address is required. Network Address Translation (NAT) is a process in which one or more local IP address is translated into one or more Global IP address and vice versa in order to provide Internet access to the local hosts. Also, it does the translation of port numbers i.e. masks the port number of the host with another port number, in the packet that will be routed to the destination. It then makes the corresponding entries of IP address and port number in the NAT table. NAT generally operates on a router or firewall. 

## *At what layer of the OSI model does NAT happen?*
> **Transmission Control Protocol/Internet Protocol (TCP/IP).**

TCP/IP outlines how data is organized according to packets, given addresses, transmitted, and received across different computers on the internet. Before the internet was launched as we know it today, computers were connected between sites through a private network and TCP/IP. In this way, site-to-site networks predated the internet, forming the foundation for what we have today.

## *What happens to packets when NAT runs out of addresses in the pool of available IPs?*
> If NAT runs out of addresses, i.e., no address is left in the pool configured then the packets will be dropped and an Internet Control Message Protocol (ICMP) host unreachable packet to the destination is sent. 

## *What disadvantage does using NAT pose for routers?*

- Translation results in switching path delays. 
 
- Certain applications will not function while NAT is enabled. 
 
- Complicates tunneling protocols such as IPsec. 
 
- Also, the router being a network layer device, should not tamper with port numbers(transport layer) but it has to do so because of NAT. 


-[Note Refrences](https://www.geeksforgeeks.org/network-address-translation-nat/) 

 
--- 
## Things I want to know more about
- In what type of situation would you ever run out of NAT address?