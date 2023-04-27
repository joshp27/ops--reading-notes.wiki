# Ops 401:Readings 9: Public Key Infrastructure (PKI) 


*This topic is relevant because it discusses what PKI is.* 

## **Name the three main components which make up PKI.**

- **Certificate Authority (CA)**: The CA is responsible for issuing, revoking, and managing digital certificates. It ensures that the public key in the certificate belongs to the entity claiming it.

**Registration Authority (RA)**: The RA is responsible for verifying the identity of certificate applicants before sending certificate requests to the CA.

**Certificate Repository (CR)**: The CR stores and makes available issued certificates for entities to access them when needed.

## **How would you explain, to a non-technical friend, the role PKI plays in protecting traffic between your browser and a web server.**

- When you visit a website, your browser and the web server communicate with each other to exchange information. This communication can be intercepted by hackers who can then steal sensitive information like passwords or credit card details. This is where PKI (Public Key Infrastructure) comes into play.

## **What is the main weakness of the PKI architecture?** ## 

- The main weakness of the PKI (Public Key Infrastructure) architecture is the reliance on a central authority, the Certificate Authority (CA), to issue and manage digital certificates. This creates a single point of failure, as a compromised or rogue CA can issue fraudulent certificates, compromising the security of the entire system.


[Refrences](https://www.ssh.com/academy/pki)

### *Things I want to know more about.* 
- How does PKI fall under CIA and are companies required to comply? 