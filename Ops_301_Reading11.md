# Ops 301: Reading 11


*This topic is relevant because it discusses between Windows server and windows 10. 

#

## *What is a server, and how is it different from a regular computer? How would you describe this difference to a friend who doesn’t know much about computers?*
> Windows 10 excels at everyday use, while Windows Server manages many computers, files, and services. Microsoft designed Windows 10 for use as a desktop you sit in front of, and Windows Server as a server (it’s right there in the name) that runs services people access across a network.

## *How does the way Windows Server receives updates differ from Windows Home and Pro?*
> While Windows 10 lacks server-specific features, it makes up for it in other areas. Windows 10 updates arrive faster and more often, it has capabilities like Timeline and Cortana that are missing on Windows Server, and it isn’t as locked down. Installing new software, especially downloaded from the internet, requires few hoops to jump through, and your preferences come with you from one machine to another if you sign in with a Microsoft Account.

Additionally, Windows 10 has other features like Your Phone, Progressive Web Apps, and the Windows Subsystem for Linux. Some of these features rely on the Microsoft Store, which Windows Server does not have access to.

And if you prefer, you can change Windows 10 to suit your needs and act more like Windows 7.



## *Does Windows Server have different hardware requirements than Windows Home or Pro?*
>  Windows Server also supports more powerful hardware. While Windows 10 Pro has a max limit of 2 TB of RAM, Windows Server allows for 24 TB. A desktop user is unlikely even to consider such a large amount of RAM, but servers can make good use of their greater RAM capacity, between managing many users, computers, and potential VMs through Hyper-V.

Windows 10 has a limit on processors as well. The Windows 10 Home edition only supports one physical CPU, while Windows 10 Pro supports two. Server 2016 supports up to 64 sockets. Similarly, a 32-bit copy of Windows 10 only supports 32 cores, and the 64-bit version support 256 cores, but Windows Server has no limit for cores.

To get something closer to these capabilities, you would have to use Windows 10 Pro for Workstations, which supports 4 CPUs and 6 TB of RAM.



-[Note Refrences](https://canvas.instructure.com/courses/6252317/discussion_topics/17347977) 



--- 
## Things I want to know more about
- Is there a list of sites you shouldnt use SPAN or TAP on?