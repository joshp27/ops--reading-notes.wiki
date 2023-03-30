# Ops 301: Reading 14


*This topic is relevant because it discusses what aActive Diectory is.*

#

## *What role does Group Policy play in Windows Active Directory?*
> Group Policy is a feature of Windows that facilitates a wide variety of advanced settings that network administrators can use to control the working environment of users and computer accounts in Active Directory. It essentially provides a centralized place for administrators to manage and configure operating systems, applications, and users’ settings.

Group Policies, when used correctly, can enable you to increase the security of user’s computers and help defend against both insider threats and external attacks.

## *Name and describe different ways GPOs can benefit security.*
> Group Policy Objects can be used in a number of ways that benefit security, many of which will be mentioned throughout this article. Below are a few more specific examples:

- A Group Policy Object could be used to determine the home page that a user sees when they launch their internet browser after logging onto the domain.
- Administrators can use GPOs to define which network-connected printers appear on the list of available printers after a user in a specific Active Directory OU logs onto the domain.
- Admins can also use GPOs to tweak a number of security protocols and practices, such as restricting internet connection options, programs, and even screen time.



## *How can the acronym “LSDOU” help you figure out which policies are in effect?*
> The order in which GPOs are processed affects what settings are applied to the computer and user. The order that GPOs are processed is known as LSDOU, which stands for local, site, domain, and organizational unit. The local computer policy is the first to be processed, followed by the site level to domain AD policies, then finally into organization units. If there happen to be conflicting policies in LSDOU, the last applied policies win out.





-[Note Refrences](https://www.lepide.com/blog/what-is-group-policy-gpo-and-what-role-does-it-play-in-data-security/) 



--- 
## Things I want to know more about
- Can a user change their privilege's through the command line?