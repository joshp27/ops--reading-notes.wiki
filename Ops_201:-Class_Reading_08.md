# Ops 201: Class 8

*This topic is relevant because what Windows Registry is and how it works.
- - -

#  What is Windows Registry?
> The Windows Registry is a database where Windows and many programs store their configuration settings. You can edit the registry yourself to enable hidden features and tweak specific options. These tweaks are often called “registry hacks.”
- The Windows registry is a collection of several databases. There are system-wide registry settings that apply to all users, and each Windows user account also has its own user-specific settings.

On Windows 10 and Windows 7, the system-wide registry settings are stored in files under C:\Windows\System32\Config\ , while each Windows user account has its own NTUSER.dat file containing its user-specific keys in its C:\Windows\Users\Name directory. You can’t edit these files directly.
# Why You Might Want to Edit the Registry
> This is especially useful when you’re looking for options that aren’t normally exposed in Windows. Some things you can only achieve by hacking the registry. Other settings are available in Group Policy on Professional editions of Windows, but you can usually change them in a Home edition of Windows by tweaking the registry.
# Is It Safe?
> We generally recommend backing up the registry (and your computer, which you should always have backups of!) before editing the registry, just in case. But if you follow legitimate instructions properly, you will not have a problem.
# How to Edit the Registry
> To get started, you’ll open the Registry Editor application. To do so, press Windows+R to open the Run dialog. Type “regedit” and then press Enter. You can also open the Start menu, type “regedit.exe” into the search box, and press then Enter.

- You’ll be asked to agree to a User Account Control prompt before continuing. This gives the Registry Editor the ability to modify system settings.

- Navigate to whatever key you need to modify in the left pane. You’ll know where you need to be because the instructions for the registry hack you’re trying to apply will tell you.

- On Windows 10, you can also just copy-paste an address into the Registry Editor’s address bar and press Enter.

- To change a value, double-click it in the right pane and enter the new value. Sometimes, you’ll need to create a new value—right-click in the right pane, select the type of value you need to create, and then enter the appropriate name for it. In other cases, you may need to create new keys (folders). The registry hack will tell you what you need to do.

- You’re done. You can click “OK” to save your change and close the Registry Editor. You’ll sometime need to reboot your PC or sign out and sign back in for your change to take effect, but that’s it.

- That’s all performing a registry hack involves—you’ve now opened the Registry Editor, located the value you want to change, and changed it

= You can also edit the registry by downloading and running .reg files, which contain a change that’s applied when you run them. You should only download and run .reg files from sources you trust, but they’re text files, so you can right-click them and open them in Notepad.

- Better yet, you can make your own registry hack files. A .reg file can contain multiple different settings, so you could create a .reg file that automatically applies all your favorite registry hacks and configuration tweaks to a Windows PC when you run it.

-[Note Refrences](https://www.howtogeek.com/370022/windows-registry-demystified-what-you-can-do-with-it/) 


- - -
## Things I want to know more about
-  Is this a perishable skill?