# Ops 102: Class 7

**This topic is relevant because it explains what a RDP and SSH is.”**
- - -
## 1.	What is the Secure Shell (SSH) Protocol?
>  The SSH protocol uses encryption to secure the connection between a client and a server. All user authentication, commands, output, and file transfers are encrypted to protect against attacks in the network.
> 
> 
## 2.	What are the typical uses of the SSH protocol?
> The protocol is used in corporate networks for, providing secure access for users and automated processes. Interactive and automated file transfers. Issuing remote commands. Managing network infrastructure and other mission-critical system components"



## 3.	How does the SSH protocol work?
- 	The protocol works in the client-server model, which means that the connection is established by the SSH client connecting to the SSH server. The SSH client drives the connection setup process and uses public key cryptography to verify the identity of the SSH server. After the setup phase the SSH protocol uses strong symmetric encryption and hashing algorithms to ensure the privacy and integrity of the data that is exchanged between the client and server.

![SSH protocol](ssh.png)

## 4. How is the data kept safe when transmitted between the SSH client and server?
> Once a connection has been established between the SSH client and server, the data that is transmitted is encrypted according to the parameters negotiated in the setup. During the negotiation the client and server agree on the symmetric encryption algorithm to be used and generate the encryption key that will be used. The traffic between the communicating parties is protected with industry standard strong encryption algorithms (such as AES (Advanced Encryption Standard)), and the SSH protocol also includes a mechanism that ensures the integrity of the transmitted data by using standard hash algorithms (such as SHA-2 (Standard Hashing Algorithm)).

## 5. What is SFTP?
> SFTP (SSH File Transfer Protocol) is a secure file transfer protocol. SFTP also protects against password sniffing and man-in-the-middle attacks. It protects the integrity of the data using encryption and cryptographic hash functions, and autenticates both the server and the user.

## 6. What is Windows Remote Desktop Connection?
> The Windows Remote Desktop Connection tool gives users the ability to connect to a remote Windows PC or server over the internet or on a local network, giving them full access to the tools and software installed on it. This is made possible by Microsoft’s own Remote Desktop Protocol (or RDP for short).

## 7. What is RDP?
> The Remote Desktop Protocol allows remote users to see and use Windows on a device in another location. Key peripherals like your keyboard and mouse are shared with the remote machine, allowing you to use and control it as if you were sat right in front of it.

## 8. What is the RDP port number?

> The Remote Desktop Protocol (RDP) operates over TCP port 3389.
 [

[All answers were quoted from these links](https://www.comparitech.com/net-admin/what-is-rdp/#Using_RDP_VNC_or_another_remote_desktop_protocol) 
- [SSH](https://www.ssh.com/academy/ssh)


- - -
## Things I want to know more about
-  While Using the Remote Desktop Service (RDS) how many users or servers can you connect to at once?