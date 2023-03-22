# Ops 301: Reading 9


*This topic is relevant because it discusses what TAP and SPAN is. 

#

## *What are the differences between SPAN and TAP?*
- A network TAP (Terminal Access Point) is a hardware device which can passively capture traffic on a network. It is commonly used to monitor the traffic between two points in the network. If the network between these two points consists of a physical cable, a network TAP may be the best way to capture traffic.
- Port mirroring, also known as SPAN or roving analysis, is a method of monitoring network traffic which forwards a copy of each incoming and/or outgoing packet from one (or several) port(s) (or VLAN) of a switch to another port where the analysis device is connected. Port mirroring can be managed locally or remotely.
To configure port mirroring, an administrator selects one or several ports from which all packets will be copied (source ports) and another port or ports where the copies of the packets will be sent (destination port).

## *What types of network devices can support network traffic mirroring?*
> Port Mirroring commonly called SPAN) & TAP (Terminal Access Point

## *How can network traffic mirroring be used for network security?*
> Because they are non-obtrusive, are not detectable on the network, can deal with full-duplex and non-shared networks, and will usually pass-through traffic even if the tap stops working or loses power. 

## *Are there any legal or ethical considerations when using network traffic mirroring?*
> You shouldnt do it to sites that could get you in trouble?




-[Note Refrences](https://accedian.com/blog/capture-network-traffic-span-vs-tap/) 



--- 
## Things I want to know more about
- Is there a list of sites you shouldnt use SPAN or TAP on?