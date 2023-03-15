# Ops 301: Reading 3


*This topic is relevant because it discusses what Network egmentation is.

# **What is a Port Scanner and How Does it Work?**

## *What is CIDR notation? a CIDR block??*
> CIDR notation is a way of representing a CIDR block, which is simply a range of IP addresses. When you create a network, the aim is to make sure there are enough available IP addresses for your use case, without making the CIDR block too large and wasteful.

## *How many octets are found in an IPv4 address?*
> An IPv4 (version 4 of IP) address is usually represented as four 8-bit decimal numbers or octets separated by dots, for example 127.0.0.1 (localhost on most systems). An 8-bit number when represented in the decimal system as opposed to binary has a range of 0–255.
## *Setting binary aside and using the decimal system, what is the range of numbers found in an octet?*
-An 8-bit number when represented in the decimal system as opposed to binary has a range of 0–255.
## *What does the final digit after the “/” represent in an IPv4 address?*
>  The final digit after the “/” represents how many bits make up the mask.

## *How many IP addresses are in the CIDR block 10.0.0.0/24?*
> 256

## *In your own words, describe network segmentation.*
> Network segmentation is when different parts of a computer network, or network zones, are separated by devices like bridges, switches and routers. Network segmentation is a discipline and a framework that can be applied in the data center and on premises at your facilities.

## *Network segmentation isn’t important as long as the network is using a well configured firewall. Do you agree? Why or why not?* 
> Firewalls have to do far too much these days: From real-time learning behavioral analytics all the way down to allowing necessary cookies for user experience. Firewalls are very strict and follow established firewall rules, but they don’t do everything to protect your digital assets. What’s more, they can quickly become an outdated generation firewall. Your static IP addresses deserve to be protected, and they need backup beyond the front lines.
## *What is a screened subnet?* 
> **Screened Subnet:** This includes the subnetworks that expose externally facing systems – where the handshakes take place on your network. For example, it may include public-facing websites or other resources accessible via the internet. You want to separate things that the public can access from your local area network (LAN) and internal data that needs to be protected.

## *Cameras, ID card scanners, locked doors and biometrics are just a few examples of what type of security?* 
> **Traditional Physical Security:** Cameras, ID card scanners, etc., should be in their own network zone. This is not to be taken lightly, as the risk of a physical breach can be more harmful than a digital one. There are a number of real-world examples of this, including in 2017, the closed-circuit camera network in Washington, D.C., was hacked, leaving police cameras unable to function for three days.


-[Note Refrences](https://medium.com/@ethicalentrepreneur/cidr-block-notation-explained-in-2-minutes-1010ec0dbc15) 

-[Note Refrences](https://www.comptia.org/blog/security-awareness-training-network-segmentation) 
--- 
## Things I want to know more about
- What Network Segmentaion does Ring cameras and Google Home cameras fall under?