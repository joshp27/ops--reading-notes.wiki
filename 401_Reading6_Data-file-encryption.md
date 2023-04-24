# Ops 401:Readings 6: Data file encryption


*This topic is relevant because it discusses ways to encrypt files.* 

## **You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?**

- Normally, in order to apply all three elements of the CIA Triad, you would need to employ disparate solutions and integrate them. The problem with this approach is that it can be quite complex and would therefore require considerable time and expertise before you can come up with a complete solution. A better option would be to find a single solution that already incorporates all three elements (and possibly more).


## **Explain how hashing verifies data integrity using non-technical terms.**

- Hashing is like creating a unique fingerprint for a piece of data, such as a file or a message. Just like how every person has a unique fingerprint, every piece of data has a unique hash.

- When the receiver gets the data and the hash, they can create a new hash of the data they received. If the new hash matches the hash that was sent with the data, then the receiver can be confident that the data they received is exactly the same as the data that was sent. If the hashes don't match, it means that the data was changed or corrupted during transmission, and the receiver will know that they need to request the data again.

## **How is hashing and encryption different?**

- Encryption is a two-way function where information is scrambled in such a way that it can be unscrambled later. Hashing is a one-way function where data is mapped to a fixed-length value. Hashing is primarily used for authentication.

[Refrences](https://www.jscape.com/blog/implementing-the-cia-triad-when-transferring-files-through-the-internet)
[Refrences](https://www.howtogeek.com/67241/htg-explains-what-are-md5-sha-1-hashes-and-how-do-i-check-them/)

### *Things I want to know more about.* 
- What procedures are taken if while hashing a file you recieved it is different from the original? 