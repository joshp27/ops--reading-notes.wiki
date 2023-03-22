# Ops 301: Reading 8


*This topic is relevant because it discusses what AAA and RAIDUS concprts are.

#

## *Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.*
-  **Authentication** – 
The process by which it can be identified that the user, which wants to access the network resources, valid or not by asking some credentials such as username and password. Common methods are to put authentication on console port, AUX port, or vty lines. 
As network administrators, we can control how a user is authenticated if someone wants to access the network. Some of these methods include using the local database of that device (router) or sending authentication requests to an external server like the ACS server. To specify the method to be used for authentication, a default or customized authentication method list is used. 

 

- **Authorization** – 
It provides capabilities to enforce policies on network resources after the user has gained access to the network resources through authentication. After the authentication is successful, authorization can be used to determine what resources is the user allowed to access and the operations that can be performed. 
For example, if a junior network engineer (who should not access all the resources) wants to access the device then the administrator can create a view that will allow particular commands only to be executed by the user (the commands that are allowed in the method list). The administrator can use the authorization method list to specify how the user is authorized to network resources i.e through a local database or ACS server. 

 

- **Accounting** – 
It provides means of monitoring and capturing the events done by the user while accessing the network resources. It even monitors how long the user has access to the network. The administrator can create an accounting method list to specify what should be accounted for and to whom the accounting records should be sent. 

## *What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?*
> If the ACS server fails to authenticate, the administrator should mention using the local database of the device as a backup, in the method list, to implement AAA.

## *What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.*
> The client or Network Access Server (NAS) sends authentication requests to the ACS server and the server takes the decision to allow the user to access the network resource or not according to the credentials provided by the user. 

## *What are the benefits of using RADIUS for authentication and authorization?*
> The benefit of this approach is that the "known good" password can come from the 'users' file, SQL, LDAP, /etc/passwd, external program, etc. i.e. pretty much anything.

## *What is RADIUS and what does it stand for?*
> RADIUS (Remote Authentication Dial-In User Service) is a client-server protocol and software that enables remote access servers to communicate with a central server to authenticate dial-in users and authorize their access to the requested system or service.

## *Research: What encryption algorithms does RADIUS use?* 
> In the RADIUS protocol, passwords passed between the Network Access Server (NAS) and the RADIUS server are encrypted. The encryption mechanism is MD5 XORing with a shared secret.


-[Note Refrences](https://www.geeksforgeeks.org/computer-network-aaa-authentication-authorization-and-accounting/) 

-[Note Refrences](https://wiki.freeradius.org/guide/Concepts) 

-[Note Refrences](https://docs.oracle.com/cd/E19957-01/805-6061/archi-19/index.html#:~:text=In%20the%20RADIUS%20protocol%2C%20passwords,XORing%20with%20a%20shared%20secret.) 


--- 
## Things I want to know more about
- What is a reverse proxy? 