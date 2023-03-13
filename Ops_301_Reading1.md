# Ops 301: Reading_1

**This topic is relevant because it explains the layers of PSI and what they are.”**
- - -
## 1.	What does “OSI” stand for?
>  
>  OSI stands for Open Systems Interconnection. It has been developed by ISO – ‘International Organization for Standardization‘, in the year 1984. It is a 7 layer architecture with each layer having specific functionality to perform. All these 7 layers work collaboratively to transmit the data from one person to another across the globe. 


> ## 2.	List the 7 layers of the OSI model and what each one is responsible for.
- **Physical Layer (Layer 1)** :
The lowest layer of the OSI reference model is the physical layer. It is responsible for the actual physical connection between the devices. The physical layer contains information in the form of bits. It is responsible for transmitting individual bits from one node to the next. When receiving data, this layer will get the signal received and convert it into 0s and 1s and send them to the Data Link layer, which will put the frame back together.  
- **Data Link Layer (DLL) (Layer 2)** :
The data link layer is responsible for the node-to-node delivery of the message. The main function of this layer is to make sure data transfer is error-free from one node to another, over the physical layer. When a packet arrives in a network, it is the responsibility of DLL to transmit it to the Host using its MAC address. 

- **Network Layer (Layer 3)** :
The network layer works for the transmission of data from one host to the other located in different networks. It also takes care of packet routing i.e. selection of the shortest path to transmit the packet, from the number of routes available. The sender & receiver’s IP addresses are placed in the header by the network layer. 

- **Transport Layer (Layer 4)** :
The transport layer provides services to the application layer and takes services from the network layer. The data in the transport layer is referred to as Segments. It is responsible for the End to End Delivery of the complete message. The transport layer also provides the acknowledgement of the successful data transmission and re-transmits the data if an error is found.
- **Session Layer (Layer 5)** :This layer is responsible for the establishment of connection, maintenance of sessions, authentication, and also ensures security. 
The functions of the session layer are :  

    1. *Session establishment**, maintenance, and termination: The layer allows the two processes to establish, use and terminate a connection.
    2. *Synchronization*: This layer allows a process to add checkpoints which are considered synchronization points into the data. These synchronization points help to identify the error so that the data is re-synchronized properly, and ends of the messages are not cut prematurely and data loss is avoided.
    3. *Dialog Controller*: The session layer allows two systems to start communication with each other in half-duplex or full-duplex.

- **Presentation Layer (Layer 6)**:
The presentation layer is also called the Translation layer. The data from the application layer is extracted here and manipulated as per the required format to transmit over the network. 
The functions of the presentation layer are : 

**Translation:** For example, ASCII to EBCDIC.

**Encryption/ Decryption:** Data encryption translates the data into another form or code. The encrypted data is known as the ciphertext and the decrypted data is known as plain text. A key value is used for encrypting as well as decrypting data.

**Compression:** Reduces the number of bits that need to be transmitted on the network.

- **Application Layer (Layer 7)** :At the very top of the OSI Reference Model stack of layers, we find the Application layer which is implemented by the network applications. These applications produce the data, which has to be transferred over the network. This layer also serves as a window for the application services to access the network and for displaying the received information to the user. 



## 3.	Which layers are the “hardware layers”? What does that mean?
> Network Layer, Data Link Layer, and Physical Layer are also known as Lower Layers or Hardware Layers. **ransmission mode**: Physical layer also defines the way in which the data flows between the two connected devices. The various transmission modes possible are Simplex, half-duplex and full-duplex.



## 4. Which layers are the “software layers”? What does that mean?
> This layer is responsible for the establishment of connection, maintenance of sessions, authentication, and also ensures security. 
The functions of the session layer are :  

**Session establishment**, maintenance, and termination: The layer allows the two processes to establish, use and terminate a connection.
**Synchronization**: This layer allows a process to add checkpoints which are considered synchronization points into the data. These synchronization points help to identify the error so that the data is re-synchronized properly, and ends of the messages are not cut prematurely and data loss is avoided.
**Dialog Controller**: The session layer allows two systems to start communication with each other in half-duplex or full-duplex.
> 
## 5. What is Wireshark?
> Wireshark is a network protocol analyzer, or an application that captures packets from a network connection, such as from your computer to your home office or the internet. 
## 6. What is a packet?
> Packet is the name given to a discrete unit of data in a typical Ethernet network.
## 7. What 3 high-level things does Wireshark accomplish?
> **Packet Capture**: Wireshark listens to a network connection in real time and then grabs entire streams of traffic – quite possibly tens of thousands of packets at a time.
*Filtering**: Wireshark is capable of slicing and dicing all of this random live data using filters. By applying a filter, you can obtain just the information you need to see.
**Visualization**: Wireshark, like any good packet sniffer, allows you to dive right into the very middle of a network packet. It also allows you to visualize entire conversations and network streams.


[All answers were quoted from these links](https://www.geeksforgeeks.org/layers-of-osi-model/) 


- - -
## Things I want to know more about
-  How will we be using this in 301?