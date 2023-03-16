# Ops 301: Reading 4


*This topic is relevant because it discusses what VirtualBox is and its uses.

# **What is a Port Scanner and How Does it Work?**

## *Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?*
> **Not attached**
A virtual network adapter is installed in a VM, but the network connection is missing, much like when you unplug the Ethernet network cable when using a physical network adapter. This mode can be useful for testing. For example, you can enable this network mode for a short time to emulate unplugging the cable. When you disable the Not Attached mode by switching to another network mode, the network connection becomes available again. You can also check whether a DHCP client obtains the IP address correctly, whether the appropriate application can resume downloading after link interruption or packet loss, and so on.

## *Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?*
> **NAT**
This network mode is enabled for a virtual network adapter by default. A guest operating system on a VM can access hosts in a physical local area network (LAN) by using a virtual NAT (Network Address Translation) device. External networks, including the internet, are accessible from a guest OS. A guest machine is not accessible from a host machine, or from other machines in the network when the NAT mode is used for VirtualBox networking. This default network mode is sufficient for users who wish to use a VM just for internet access, for example.
## *What are the three options of promiscuous mode and what does each do?*
> There are three options of using the promiscuous mode.

- *Deny.* Any traffic that is not intended to the virtual network adapter of the VM is hidden from the VM. This option is set by default.
- *Allow VMs.* All traffic is hidden from the VM network adapter except the traffic transmitted to and from other VMs.
- *Allow All.* There are no restrictions in this mode. A VM network adapter can see all incoming and outgoing traffic.

The Promiscuous mode can be used not only for the Bridged network mode, but also for NAT Network, Internal Network and Host-Only Adapter modes.
## *What is Port Forwarding?*
>  **Port Forwarding**
 is a process of intercepting traffic addressed to the appropriate IP address and port in addition to redirecting that traffic to a different IP address and/or port.




-[Note Refrences](https://www.nakivo.com/blog/virtualbox-network-setting-guide/) 

 
--- 
## Things I want to know more about
- Is Port Forwarding illegal?