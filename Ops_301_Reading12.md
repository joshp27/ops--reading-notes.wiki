# Ops 301: Reading 12


*This topic is relevant because it discusses what a Domain Controller is. 

#

## *Explain the role of a Domain Controller?*
> Windows domains provide network administrators with a way to manage a large number of PCs and control them from one place. One or more servers — known as domain controllers — have control over the domain and the computers on it.

Domains are generally made up of computers on the same local network. However, computers joined to a domain can continue communicating with their domain controller over VPN or Internet connection. This allows businesses and schools to remotely manage laptops they provide to their employees and students.

When a computer is joined to a domain, it doesn’t use its own local user accounts. User accounts and passwords are managed on the domain controller. When you log into a computer on that domain, the computer authenticates your user account name and password with the domain controller. This means you can log in with the same username and password on any computer joined to the domain.

## *What is the benefit of being able to login with the same username and password on any computer joined to the domain? What are the security risks?*
> If your computer is part of a domain, joining or leaving the domain won’t generally be your job. If your computer needs to be on a domain, it will already be on a domain when it’s handed to you. You’ll usually need the domain administrator’s permission to leave a domain, so people who sit down to use a domain-joined PC can’t just leave the domain. However, you can leave a domain if you have local administrator access on your PC. You won’t have administrator access if you’re using a locked-down PC, of course.

Domains limit what you can do on your PC. When your computer is part of a domain, the domain controller is in charge of what you can do. This is why they’re used on large corporate and educational networks — they provide a way for the institution that provides the computers to lock them down and centrally administer them.



## *Describe how group policies are used in domains?*
> Network administrators can change group policy settings on the domain controller. Each computer on the domain will get these settings from the domain controller and they’ll override any local settings users specify on their PCs. All the settings are controlled from a single place. This also “locks down” the computers. You probably won’t be allowed to change many system settings on a computer joined to a domain.

Group policy can be used to remotely install software on computers joined to a domain.

## *In what other ways can you think of that domains could be used beyond what was presented in the reading?*
> Give a user specific privilege's that someone else may or may not have. 


-[Note Refrences](https://www.howtogeek.com/194069/what-is-a-windows-domain-and-how-does-it-affect-my-pc/) 



--- 
## Things I want to know more about
- Can a user change their privilege's through the command line?