# Ops 401:Readings 36: XSS with w3af, DVWA


*This topic is relevant because it talks about Cross-site scripting.*




## **Explain how a cross-site scripting attack works in non-technical terms.**

- Imagine you're visiting a popular website, let's call it "Example.com," where users can post comments or interact with the site. Now, the website allows users to enter text and displays it on the page for others to see. This text can be anything from a simple message to more complex content.

Now, let's say a malicious user takes advantage of this feature. They craft a comment or message that includes some special code or script. This code is designed to exploit a vulnerability on the website.

When you, as a regular user, visit the website and see the comment, the website displays it as part of the normal content. However, what you don't realize is that the comment contains this malicious code hidden within it.

Here's where the problem arises. When your web browser tries to display the comment, it interprets the malicious code as legitimate website content. It doesn't know that it's actually harmful code that the attacker has injected. So, instead of just displaying the comment like it should, your browser executes that malicious code.

Now, this malicious code can do different things depending on what the attacker intended. It could redirect you to another website without your consent, steal your personal information like login credentials or credit card details, or even modify the content of the website you're visiting.

## **What are the three types of XSS attacks?**

- Reflected XSS, where the malicious script comes from the current HTTP request.
- Stored XSS, where the malicious script comes from the website's database.
- DOM-based XSS, where the vulnerability exists in client-side code rather than server-side code.

## **If an attacker successfully exploits a XSS vulnerability, what malicious actions would they be able to perform?**

-The actual impact of an XSS attack generally depends on the nature of the application, its functionality and data, and the status of the compromised user. For example:

- In a brochureware application, where all users are anonymous and all information is public, the impact will often be minimal.
- In an application holding sensitive data, such as banking transactions, emails, or healthcare records, the impact will usually be serious.
- If the compromised user has elevated privileges within the application, then the impact will generally be critical, allowing the attacker to take full control of the vulnerable application and compromise all users and their data.

## **What are some security controls that can be implemented to prevent XSS attacks?**

**Filter input on arrival.** At the point where user input is received, filter as strictly as possible based on what is expected or valid input.

**Encode data on output.** At the point where user-controllable data is output in HTTP responses, encode the output to prevent it from being interpreted as active content. Depending on the output context, this might require applying combinations of HTML, URL, JavaScript, and CSS encoding.

**Use appropriate response headers.** To prevent XSS in HTTP responses that aren't intended to contain any HTML or JavaScript, you can use the Content-Type and X-Content-Type-Options headers to ensure that browsers interpret the responses in the way you intend.

**Content Security Policy.** As a last line of defense, you can use Content Security Policy (CSP) to reduce the severity of any XSS vulnerabilities that still occur.

[Refrences](https://portswigger.net/web-security/cross-site-scripting)


### *Things I want to know more about.* 

Do all websites have guidelines or rules in place to prevent XSS attacks?
