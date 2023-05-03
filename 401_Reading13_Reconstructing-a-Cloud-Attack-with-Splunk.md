# Ops 401:Readings 13: Reconstructing a Cloud Attack with Splunk


*This topic is relevant because it disscusses what a reverse proxy is* 


A security operations center (SOC) acts as the hub for an organization’s security operations. Also called an information security operations center (ISOC), a SOC is a centralized location where information security professionals use technologies to build and maintain the security architecture that monitors, detects, analyzes and responds to cybersecurity incidents, typically around the clock.


## **What are the benefits of a forward proxy?**

**There are a few reasons one might want to use a forward proxy:**

- **To avoid state or institutional browsing restrictions** - Some governments, schools, and other organizations use firewalls to give their users access to a limited version of the Internet. A forward proxy can be used to get around these restrictions, as they let the user connect to the proxy rather than directly to the sites they are visiting.
- **To block access to certain content** - Conversely, proxies can also be set up to block a group of users from accessing certain sites. For example, a school network might be configured to connect to the web through a proxy which enables content filtering rules, refusing to forward responses from Facebook and other social media sites.
- **To protect their identity online** - In some cases, regular Internet users simply desire increased anonymity online, but in other cases, Internet users live in places where the government can impose serious consequences to political dissidents. Criticizing the government in a web forum or on social media can lead to fines or imprisonment for these users. If one of these dissidents uses a forward proxy to connect to a website where they post politically sensitive comments, the IP address used to post the comments will be harder to trace back to the dissident. Only the IP address of the proxy server will be visible.
## **Explain the differences between a forward and a reverse proxy?**

The difference between a forward and reverse proxy is subtle but important. A simplified way to sum it up would be to say that a forward proxy sits in front of a client and ensures that no origin server ever communicates directly with that specific client. On the other hand, a reverse proxy sits in front of an origin server and ensures that no client ever communicates directly with that origin server.

## **Explain to your manager why your organization might benefit from implementing a reverse proxy?**

 Implementing a reverse proxy can provide your organization with improved security, better performance, simplified infrastructure, and enhanced scalability. These benefits can help to ensure that your web applications are highly available, reliable, and responsive, and can also help to reduce the risk of downtime and data breaches.


[Refrences](https://www.cloudflare.com/learning/cdn/glossary/reverse-proxy/)


### *Things I want to know more about.* 
- How does SOC fall under CIA and are companies required to comply? 