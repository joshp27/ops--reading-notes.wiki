# Ops 301: Reading 10


*This topic is relevant because it discusses what VPC is. 

#

## *How can one host within a VPC any services that need to be public?*
> A virtual private cloud (VPC) is a secure, isolated private cloud hosted within a public cloud. VPC customers can run code, store data, host websites, and do anything else they could do in an ordinary private cloud, but the private cloud is hosted remotely by a public cloud provider. (Not all private clouds are hosted in this fashion.) VPCs combine the scalability and convenience of public cloud computing with the data isolation of private cloud computing.

## *What are examples of services that would live in the publicly-accessible part of the VPC? The privately-accessible part?*
- Subnets: A subnet is a range of IP addresses within a network that are reserved so that they're not available to everyone within the network, essentially dividing part of the network for private use. In a VPC these are private IP addresses that are not accessible via the public Internet, unlike typical IP addresses, which are publicly visible.

- VLAN: A LAN is a local area network, or a group of computing devices that are all connected to each other without the use of the Internet. A VLAN is a virtual LAN. Like a subnet, a VLAN is a way of partitioning a network, but the partitioning takes place at a different layer within the OSI model (layer 2 instead of layer 3).

- VPN: A virtual private network (VPN) uses encryption to create a private network over the top of a public network. VPN traffic passes through publicly shared Internet infrastructure – routers, switches, etc. – but the traffic is scrambled and not visible to anyone.



## *What are the trade-offs of using a VPC vs traditional infrastructure?*
- Scalability: Because a VPC is hosted by a public cloud provider, customers can add more computing resources on demand.

- Easy hybrid cloud deployment: It's relatively simple to connect a VPC to a public cloud or to on-premises infrastructure via the VPN. (Learn about hybrid clouds and their advantages.)

- Better performance: Cloud-hosted websites and applications typically perform better than those hosted on local on-premises servers.

- Better security: The public cloud providers that offer VPCs often have more resources for updating and maintaining the infrastructure, especially for small and mid-market businesses. For large enterprises or any companies that face extremely tight data security regulations, this is less of an advantage.



-[Note Refrences]https://www.cloudflare.com/learning/cloud/what-is-a-virtual-private-cloud/) 



--- 
## Things I want to know more about
- Is there a list of sites you shouldnt use SPAN or TAP on?