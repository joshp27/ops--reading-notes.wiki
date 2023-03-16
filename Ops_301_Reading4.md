# Ops 301: Reading 4


*This topic is relevant because it discusses what VirtualBox is and its uses.

# **What is a Port Scanner and How Does it Work?**

## *Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?*
> **Not attached**
A virtual network adapter is installed in a VM, but the network connection is missing, much like when you unplug the Ethernet network cable when using a physical network adapter. This mode can be useful for testing. For example, you can enable this network mode for a short time to emulate unplugging the cable. When you disable the Not Attached mode by switching to another network mode, the network connection becomes available again. You can also check whether a DHCP client obtains the IP address correctly, whether the appropriate application can resume downloading after link interruption or packet loss, and so on.

## *Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?*
> **Bridged Adapter**
This mode is used for connecting the virtual network adapter of a VM to a physical network to which a physical network adapter of the VirtualBox host machine is connected. A VM virtual network adapter uses the host network interface for a network connection. Put simply, network packets are sent and received directly from/to the virtual network adapter without additional routing. A special net filter driver is used by VirtualBox for a bridged network mode in order to filter data from the physical network adapter of the host.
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