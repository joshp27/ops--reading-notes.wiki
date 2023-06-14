# Ops 401:Readings 43: Sniffing and Evasion


*This topic is relevant because it talks about sniffing*




## **Explain a Sniffing attack using non-technical terms.**


Imagine you're sending a letter to your friend. You put the letter in an envelope and write their name on it. You trust that the envelope will keep your letter private and only your friend will be able to read it.

Now, imagine someone intercepting that envelope while it's on its way to your friend. They carefully open it, read the contents of your letter, and then seal the envelope back up as if nothing happened. They can do this without you or your friend even knowing.

In the world of computers, a sniffing attack is similar. It's when someone secretly captures and reads the information you send over the internet, like emails, passwords, or credit card numbers. They use special tools to intercept and access the data that's supposed to be private.

## **What are the two types of sniffing attacks and what are some pros and cons of each approach?**

***Passive Sniffing:***

This kind of sniffing occurs at the hub. A hub is a device that received the traffic on one port and then retransmits that traffic on all other ports. It does not take into account that the traffic is not meant for other destinations. In this case, if a sniffer device is placed at the hub then all the network traffic can be directly captured by the sniffer. The sniffer can sit there undetected for a long time and spy on the network. Since hubs are not used these days much, this kind of attack will be an old-school trick to perform. Hubs are being replaced by switches and that is where active sniffing comes into the picture.

***Active Sniffing:***

In a nutshell, a switch learns a CAM table that has the mac addresses of the destinations. Basis this table the switch is able to decide what network packet is to be sent where. In active sniffing, the sniffer will flood the switch with bogus requests so that the CAM table gets full. Once the CAM is full the switch will act as a switch and send the network traffic to all ports. Now, this is legitimate traffic that gets distributed to all the ports. This way the attacker can sniff the traffic from the switch.  

## **How does encryption protect traffic against sniffing attacks?**

Encryption protects traffic against sniffing attacks by encoding the information in a way that makes it unreadable to unauthorized individuals who might intercept it. When data is encrypted, it is transformed into an unreadable format using complex mathematical algorithms.

When you send encrypted traffic over the internet, it appears as a jumble of random characters to anyone who tries to intercept it. Only the intended recipient, who possesses the decryption key, can decipher the encrypted data and convert it back into its original, meaningful form.

In this way, even if someone successfully captures the encrypted traffic, they won't be able to understand its contents without the encryption key. It acts as a secret code that only the authorized recipient can use to unlock and access the information.

[Refrences](https://web.archive.org/web/20221003010559/https://www.greycampus.com/blog/information-security/what-is-a-sniffing-attack-and-how-can-you-defend-it)


### *Things I want to know more about.* 

- How easy is it to sniff a major companny?
