# TRANSMISSION CONTROL PROTOCOL (TCP) AND USER DATAGRAM PROTOCOL (UDP)
## Comprehensive Study Notes – Computer Networks

---

# TABLE OF CONTENTS

1. Introduction to Transport Layer
2. Position of TCP and UDP in the TCP/IP Model
3. Understanding Process-to-Process Communication
4. Introduction to TCP (Transmission Control Protocol)
5. Working Mechanism of TCP
6. TCP Three-Way Handshake
7. TCP Connection Termination (Four-Way Handshake)
8. TCP Segment Structure and Header Fields
9. TCP Sequence Numbers and Acknowledgement Mechanism
10. TCP Flow Control and Sliding Window
11. TCP Error Control and Retransmission
12. TCP Congestion Control
13. TCP Connection-Oriented Communication
14. Introduction to UDP (User Datagram Protocol)
15. Working Mechanism of UDP
16. UDP Datagram Structure and Header Fields
17. UDP Checksum and Error Handling
18. Connectionless Communication in UDP
19. TCP vs UDP: Detailed Comparison
20. Port Numbers and Their Classification
21. Common Port Numbers and Their Applications
22. Client-Server Communication Model
23. Socket Programming and IP Address-Port Combination
24. Packets, Segments and Datagrams
25. Application Layer and Its Relationship with TCP and UDP
26. Application Layer Protocols with Examples
27. TCP and UDP in Real-World Applications
28. TCP and UDP Standards and RFC Documentation
29. Advantages, Disadvantages and Technical Limitations
30. Common Networking Terms and Concepts
31. Practical Communication Examples
32. Important Examination Questions
33. Conclusion
34. Quick Revision Sheet

---

# 1. INTRODUCTION TO TRANSPORT LAYER

The Transport Layer is one of the most important layers in computer networking. It is responsible for providing communication between application processes running on different devices connected through a network.

While the Network Layer is concerned with delivering packets from one host to another, the Transport Layer focuses on delivering data from one application process to another.

For example, when a user opens a web browser and accesses a website, the browser communicates with a web server. Similarly, when a user sends an email, the email application exchanges data with an email server.

The Transport Layer provides the logical communication required by these applications.

The two principal transport protocols used in the TCP/IP architecture are:

1. Transmission Control Protocol (TCP)
2. User Datagram Protocol (UDP)

Both protocols operate at the Transport Layer, but their communication mechanisms are different.

TCP provides reliable, connection-oriented communication, whereas UDP provides connectionless communication with minimal protocol overhead.

The choice between them depends on the requirements of an application.

For instance, downloading a file generally requires accurate and complete data delivery, making TCP suitable. On the other hand, a live voice or video application may prefer UDP because reducing transmission delay is often more important than retransmitting every lost packet.

# 2. POSITION OF TCP AND UDP IN THE TCP/IP MODEL

The TCP/IP model describes how data travels between networked devices through different layers.

The commonly used four-layer TCP/IP model consists of:

| Layer | Main Function | Examples |
|---|---|---|
| Application Layer | Provides network services to applications | HTTP, HTTPS, DNS, FTP, SMTP |
| Transport Layer | Provides process-to-process communication | TCP, UDP |
| Internet Layer | Handles logical addressing and routing | IPv4, IPv6, ICMP |
| Network Access Layer | Handles local network transmission | Ethernet, Wi-Fi |

TCP and UDP belong to the Transport Layer.

They receive data from application-layer protocols, divide or organize it into transport-layer units, and pass it to the Internet Layer for delivery.

For example, when a browser requests a webpage:

Application Layer: HTTP or HTTPS generates application data.

Transport Layer: TCP provides reliable transport, or QUIC uses UDP in modern HTTP/3 communication.

Internet Layer: IP provides logical addressing and routing.

Network Access Layer: Ethernet or Wi-Fi carries the data over the local network.

An important distinction is that the TCP/IP Application Layer combines the functions of the Application, Presentation and Session Layers of the traditional OSI model.

# 3. UNDERSTANDING PROCESS-TO-PROCESS COMMUNICATION

A computer may execute several network applications simultaneously.

For example, a single laptop may have:

- A web browser communicating with a web server.
- An email client communicating with an email server.
- A video conferencing application.
- A file transfer application.

All these applications may use the same network interface and IP address.

Therefore, IP addressing alone is not sufficient to identify the exact application receiving network data.

This problem is solved through port numbers.

An IP address identifies a host, while a port number identifies a transport-layer communication endpoint associated with an application or service.

For example:

IP Address: 192.168.1.10
Port: 443
Protocol: TCP

This identifies a TCP communication endpoint on a particular host.

The combination of an IP address, transport protocol and port number allows the operating system to deliver incoming data to the appropriate application socket.

This process is known as multiplexing and demultiplexing.

**Multiplexing:** Data from multiple applications is accepted by the transport layer and transmitted through the network.

**Demultiplexing:** Incoming transport-layer data is delivered to the appropriate application based on its protocol and port information.

This mechanism allows several network applications to operate simultaneously without interfering with one another.

# 4. INTRODUCTION TO TCP (TRANSMISSION CONTROL PROTOCOL)

Transmission Control Protocol (TCP) is a connection-oriented transport-layer protocol that provides reliable, ordered and error-checked delivery of data between applications.

TCP was designed to support communication in environments where packets may be lost, delayed, duplicated or received in an incorrect order.

It establishes a logical connection between communicating endpoints before transferring application data.

TCP provides several important services:

- Reliable data transmission.
- Ordered delivery of data.
- Error detection.
- Retransmission of lost data.
- Flow control.
- Congestion control.
- Full-duplex communication.

For example, when a user downloads a PDF file from a website, the file must arrive correctly. If a portion of the file is lost during transmission, TCP can detect the missing data and arrange retransmission.

This makes TCP suitable for applications where data accuracy and completeness are essential.

However, TCP introduces additional communication overhead because it maintains connection state, exchanges acknowledgements and performs reliability-related operations.

Consequently, it may not be the best choice for applications that prioritize minimum delay over guaranteed delivery.

# 5. WORKING MECHANISM OF TCP

TCP communication takes place through a sequence of operations.

The general process involves connection establishment, data transmission and connection termination.

## 5.1 Connection Establishment

Before transmitting application data, TCP establishes a connection between the sender and receiver.

This is achieved through a procedure called the three-way handshake.

The purpose is to synchronize sequence numbers and confirm that both endpoints are ready to communicate.

## 5.2 Data Segmentation

The application provides a stream of bytes to TCP.

TCP divides this stream into smaller units called segments according to the connection's Maximum Segment Size (MSS) and other transmission constraints.

For example, suppose an application needs to send 5,000 bytes of data.

TCP may divide this information into multiple segments.

The receiving TCP implementation reconstructs the original byte stream before delivering it to the application.

TCP does not preserve the boundaries of individual application write operations. It provides a continuous ordered byte stream.

## 5.3 Transmission and Acknowledgement

Each transmitted segment contains sequence information.

The receiver acknowledges received data by sending acknowledgement numbers.

If the sender does not receive the expected acknowledgement within an appropriate retransmission interval, it may retransmit the missing data.

## 5.4 Ordered Delivery

Segments may travel through different network paths and arrive in a different order.

TCP uses sequence numbers to place received data into the correct order.

The receiving system normally delivers data to the application in sequence.

## 5.5 Connection Termination

After communication is completed, TCP uses connection termination procedures to close the connection and release associated resources.

This complete process provides reliable communication but requires additional control information and processing.

# 6. TCP THREE-WAY HANDSHAKE

The three-way handshake is the process used by TCP to establish a connection between two endpoints.

It consists of three main steps:

1. SYN
2. SYN-ACK
3. ACK

Consider a client attempting to connect to a web server.

**Step 1: SYN**

The client sends a TCP segment with the SYN flag enabled.

This indicates that the client wants to establish a connection.

The segment contains an initial sequence number.

Example:

Client → Server: SYN, Sequence Number = 1000

**Step 2: SYN-ACK**

The server receives the request and responds with a segment containing both SYN and ACK flags.

It acknowledges the client's initial sequence number and provides its own initial sequence number.

Example:

Server → Client: SYN-ACK, Sequence Number = 5000, Acknowledgement = 1001

**Step 3: ACK**

The client sends an acknowledgement to confirm receipt of the server's initial sequence number.

Example:

Client → Server: ACK, Acknowledgement = 5001

After this exchange, the TCP connection is established.

<diagram>
Client                              Server
  |                                    |
  | -------- SYN (1000) -------------> |
  |                                    |
  | <---- SYN-ACK (5000,1001) -------- |
  |                                    |
  | -------- ACK (5001) -------------> |
  |                                    |
  |       Connection Established       |
</diagram>

**Why are three steps required?**

The handshake confirms that both devices can send and receive TCP segments and establishes their initial sequence numbers.

It also helps prevent confusion between new connection requests and delayed segments from earlier connections.

**Advantages:** It provides coordinated connection establishment and allows both endpoints to synchronize communication.

**Limitations:** It introduces an additional exchange of messages before application data can be transferred. Under high-latency network conditions, this can increase connection setup time. It can also be targeted by SYN flood attacks, which exploit the server's resource allocation during incomplete handshakes.

# 7. TCP CONNECTION TERMINATION (FOUR-WAY HANDSHAKE)

TCP normally uses a four-step termination process to close a connection.

This occurs because TCP communication is full-duplex, meaning both endpoints can transmit data independently.

The termination process commonly involves:

1. FIN
2. ACK
3. FIN
4. ACK

Example:

A client has completed downloading a file and wants to close the connection.

Step 1: The client sends FIN to indicate that it has finished transmitting data.

Step 2: The server acknowledges the FIN.

Step 3: After completing its own transmission, the server sends FIN.

Step 4: The client acknowledges the server's FIN.

<diagram>
Client                              Server
  |                                    |
  | -------- FIN --------------------> |
  |                                    |
  | <------- ACK --------------------- |
  |                                    |
  | <------- FIN --------------------- |
  |                                    |
  | -------- ACK --------------------> |
  |                                    |
  |          Connection Closed         |
</diagram>

TCP also uses a state called TIME-WAIT on the active closing side to allow delayed segments to expire and to ensure that the final acknowledgement can be retransmitted if necessary.

**Important distinction:** Connection termination is not always completed in exactly four separate packets. TCP can combine certain control flags, and abrupt termination can occur through an RST segment.

# 8. TCP SEGMENT STRUCTURE AND HEADER FIELDS

TCP data is transmitted in the form of segments.

A TCP segment consists of:

1. TCP header.
2. Application data.

The TCP header has a minimum size of 20 bytes and can extend to 60 bytes when options are included.

Important TCP header fields include:

| Field | Size | Purpose |
|---|---:|---|
| Source Port | 16 bits | Identifies sending application endpoint |
| Destination Port | 16 bits | Identifies receiving application endpoint |
| Sequence Number | 32 bits | Identifies byte sequence position |
| Acknowledgement Number | 32 bits | Indicates next expected byte |
| Data Offset | 4 bits | Specifies TCP header length |
| Reserved | Variable | Reserved for protocol use |
| Control Flags | 9 bits | Controls connection and transmission behaviour |
| Window Size | 16 bits | Advertises receiver's available window |
| Checksum | 16 bits | Detects errors in TCP segment |
| Urgent Pointer | 16 bits | Indicates urgent data boundary when URG is set |
| Options | Variable | Provides additional TCP functionality |
| Data | Variable | Contains application information |

## Important TCP Flags

**SYN (Synchronize):** Used during connection establishment.

**ACK (Acknowledgement):** Indicates that the acknowledgement field is valid.

**FIN (Finish):** Indicates that the sender has finished transmitting data.

**RST (Reset):** Resets or rejects a TCP connection.

**PSH (Push):** Requests prompt delivery of received data to the application.

**URG (Urgent):** Indicates that the urgent pointer field is meaningful.

**ECE and CWR:** Support Explicit Congestion Notification mechanisms.

These flags help TCP manage connection establishment, data transmission, congestion notification and connection termination.

# 9. TCP SEQUENCE NUMBERS AND ACKNOWLEDGEMENT MECHANISM

TCP uses sequence numbers to maintain the correct order of transmitted data.

An important characteristic of TCP is that sequence numbers identify bytes, not individual segments.

Consider an application transmitting the following data:

Total data = 3,000 bytes.

Suppose the initial sequence number is 1000.

The first segment contains 1,000 bytes.

Sequence number = 1000.

The next segment contains another 1,000 bytes.

Sequence number = 2000.

The third segment contains the remaining 1,000 bytes.

Sequence number = 3000.

If the receiver successfully receives the first 2,000 bytes, it sends:

Acknowledgement Number = 3000.

This means that the receiver expects the next byte to have sequence number 3000.

TCP acknowledgements are cumulative in the basic mechanism.

If a segment containing bytes 2000–2999 is lost, but a later segment arrives, the receiver continues acknowledging the next expected byte until the missing data is recovered.

Modern TCP implementations may use Selective Acknowledgement (SACK), which allows the receiver to report additional blocks of data already received beyond a gap.

**Importance:** Sequence and acknowledgement numbers support reliable, ordered delivery.

**Limitation:** They do not eliminate all network delay or guarantee that a connection will always succeed. Retransmission, network failures and congestion can still affect performance.

# 10. TCP FLOW CONTROL AND SLIDING WINDOW

Flow control is a mechanism used by TCP to prevent a fast sender from overwhelming a slow receiver.

Different devices may have different processing speeds and available memory.

For example, a high-performance server may transmit data faster than a small embedded device can process it.

Without flow control, the receiver's buffer could become full, resulting in dropped data and unnecessary retransmissions.

TCP addresses this problem through the sliding-window mechanism.

## 10.1 Receive Window

The receiver advertises the amount of data it is currently willing to accept.

This value is communicated through the TCP Window Size field.

Example:

Receiver advertises a window of 10,000 bytes.

The sender should not have more than the permitted amount of unacknowledged data in flight, subject to the effective send window and other TCP restrictions.

## 10.2 Sliding Window Operation

As the receiver acknowledges data, the permitted transmission window moves forward.

For example:

Initial window: 10,000 bytes.

After receiving and acknowledging 4,000 bytes, the window can advance to allow additional data.

This is why it is called a sliding window.

## 10.3 Zero Window

If the receiver has no available buffer space, it may advertise a window size of zero.

The sender temporarily stops normal data transmission and uses TCP's persist mechanism to check when the receiver can accept more data.

**Advantages:** Flow control helps prevent receiver buffer overflow and allows devices with different processing capabilities to communicate.

**Limitations:** Flow control does not directly solve network congestion. It protects the receiving endpoint, whereas congestion control addresses the capacity of the network path.

# 11. TCP ERROR CONTROL AND RETRANSMISSION

Networks are not always perfectly reliable. Packets may be lost, corrupted or delayed.

TCP uses error detection and retransmission mechanisms to provide reliable data transfer.

## 11.1 Checksum

Every TCP segment includes a checksum.

The checksum is calculated over the TCP header, data and an IP pseudo-header.

The receiver recalculates the checksum to detect transmission errors.

If corruption is detected, the segment is discarded.

## 11.2 Retransmission

When data is not acknowledged within the retransmission timeout (RTO), TCP may retransmit it.

For example:

A client sends a segment containing 1,000 bytes.

The segment is lost somewhere along the network path.

The sender does not receive the expected acknowledgement.

After the retransmission timeout expires, the sender retransmits the data.

## 11.3 Fast Retransmit

TCP can also detect potential packet loss through duplicate acknowledgements.

When the receiver repeatedly acknowledges the same missing byte position, the sender may infer that a segment has been lost.

Traditional TCP fast retransmit uses three duplicate acknowledgements as a common trigger.

Modern TCP implementations may use additional loss-detection mechanisms.

**Advantages:** These mechanisms allow TCP to recover from many ordinary transmission failures without requiring the application to manage every missing segment.

**Limitations:** Retransmission increases delay and consumes additional bandwidth. If the network is heavily congested, repeated retransmissions may worsen performance.

# 12. TCP CONGESTION CONTROL

Congestion occurs when the amount of data transmitted through a network exceeds the capacity available to forward it.

This can cause increased delay, packet loss and reduced throughput.

TCP uses congestion-control algorithms to adjust the rate at which data is transmitted.

The effective amount of outstanding data is constrained by both the receiver's advertised window and the sender's congestion window.

Common TCP congestion-control concepts include:

## 12.1 Slow Start

TCP initially begins with a relatively small congestion window.

As acknowledgements arrive, the congestion window increases rapidly, approximately exponentially per round-trip time during the initial phase.

This allows TCP to discover available network capacity.

## 12.2 Congestion Avoidance

After reaching a threshold, TCP generally increases its congestion window more cautiously.

This helps reduce the possibility of overwhelming the network.

## 12.3 Fast Recovery

Certain TCP congestion-control algorithms use fast recovery after detecting packet loss.

The sender reduces its sending rate and attempts to avoid returning completely to the initial transmission state.

## 12.4 Modern Congestion-Control Algorithms

Examples include:

- Reno.
- Cubic.
- BBR.

Different operating systems and networks may use different congestion-control algorithms.

**Advantages:** Congestion control improves network stability and helps share available network capacity.

**Limitations:** TCP performance can be affected by high latency, packet loss and competing network traffic. Different congestion-control algorithms may behave differently under the same network conditions.

# 13. TCP CONNECTION-ORIENTED COMMUNICATION

TCP is described as a connection-oriented protocol because it establishes a logical connection before transmitting application data.

The connection maintains state information at both endpoints.

This includes:

- Sequence numbers.
- Acknowledgement numbers.
- Send and receive windows.
- Connection state.
- Retransmission information.

TCP supports full-duplex communication, meaning both endpoints can send and receive data simultaneously.

For example, during a remote terminal session, the client sends keyboard input while the server returns screen output.

Both directions of communication can operate simultaneously.

The connection-oriented design provides reliability and ordered delivery, but it also consumes memory and processing resources.

A server handling thousands of simultaneous TCP connections must maintain connection state for each active connection.

This is one reason UDP is preferred in certain high-volume, low-latency applications.

# 14. INTRODUCTION TO UDP (USER DATAGRAM PROTOCOL)

User Datagram Protocol (UDP) is a connectionless transport-layer protocol that provides a simple mechanism for sending data between applications.

Unlike TCP, UDP does not establish a connection through a handshake before transmitting application data.

It sends independent units of data known as datagrams.

UDP does not guarantee:

- Successful delivery.
- Ordered delivery.
- Retransmission of lost datagrams.
- Duplicate protection.
- Congestion control equivalent to TCP's built-in mechanisms.

It does, however, provide port-based process-to-process communication and a checksum for error detection.

UDP has a fixed header size of only 8 bytes, making it simpler than TCP.

For example, online multiplayer games often use UDP for time-sensitive position updates.

If one update is lost, receiving a newer update may be more useful than waiting for the older one to be retransmitted.

Similarly, real-time voice communication often uses UDP because retransmitting old audio packets may introduce unacceptable delays.

**Important:** UDP is not inherently faster in every situation. Its advantage is lower protocol overhead and the absence of TCP's connection-establishment and retransmission requirements. Actual application performance depends on network conditions and application design.

# 15. WORKING MECHANISM OF UDP

UDP follows a comparatively simple communication process.

Step 1: The sending application generates data.

Step 2: UDP receives the application data.

Step 3: UDP adds its header, including source port, destination port, length and checksum.

Step 4: The resulting UDP datagram is passed to IP.

Step 5: IP forwards the datagram towards the destination.

Step 6: The receiving device processes the IP packet and passes the UDP datagram to the appropriate application socket.

Unlike TCP, there is no three-way handshake.

There is also no built-in acknowledgement mechanism or retransmission process.

For example, consider a DNS query.

A computer needs to resolve a domain name into an IP address.

The DNS client sends a query to a DNS server, commonly using UDP port 53.

The server processes the request and sends a response.

If the response is lost, the DNS client or resolver may retry the query according to its own timeout and retry policies.

The important distinction is that this retry behaviour is managed by the application or resolver, not by UDP itself.

UDP is useful when low overhead, simple message delivery or application-controlled reliability is preferred.

# 16. UDP DATAGRAM STRUCTURE AND HEADER FIELDS

A UDP datagram consists of an 8-byte header followed by application data.

The UDP header contains four fields.

| Field | Size | Purpose |
|---|---:|---|
| Source Port | 16 bits | Identifies sending application endpoint |
| Destination Port | 16 bits | Identifies receiving application endpoint |
| Length | 16 bits | Total length of UDP header and data |
| Checksum | 16 bits | Detects errors in the datagram |

The minimum UDP datagram length is 8 bytes because the header itself is 8 bytes.

The UDP length field includes both the header and application data.

Example:

Source Port: 53000

Destination Port: 53

Length: 40 bytes

Checksum: Calculated value

In this example, 40 bytes represents the complete UDP datagram, including the 8-byte header and 32 bytes of data.

**Advantages:** UDP has a small header and requires less protocol processing compared with TCP.

**Limitations:** It does not provide built-in delivery confirmation, retransmission, ordering or flow control.

# 17. UDP CHECKSUM AND ERROR HANDLING

UDP includes a checksum mechanism to detect accidental corruption during transmission.

The checksum is calculated using:

- UDP header.
- UDP application data.
- An IP pseudo-header containing relevant addressing and protocol information.

In IPv4, the UDP checksum is optional, although applications are generally encouraged to use it.

In IPv6, the UDP checksum is normally mandatory, subject to narrowly defined exceptions.

If the receiver detects a checksum error, it discards the corrupted datagram.

However, UDP does not automatically request retransmission.

For example:

A sender transmits a UDP datagram containing a video frame.

If the datagram is corrupted, the receiver can detect the error and discard it.

The application may continue with later video data rather than waiting for the damaged frame to be retransmitted.

This behaviour is appropriate for some real-time applications, where late data may have little value.

It is important to understand that UDP checksum provides error detection, not error correction.

# 18. CONNECTIONLESS COMMUNICATION IN UDP

UDP is known as a connectionless protocol because it does not establish or maintain a transport-layer connection before sending data.

Each datagram is transmitted independently.

The sender does not need to wait for a handshake or acknowledgement from the receiver.

For example, a computer may send a DNS query to a server without establishing a TCP-style connection first.

The server can receive and process the datagram independently.

However, connectionless does not mean that UDP cannot support communication between two endpoints over an extended period.

An application can maintain its own logical session using UDP messages.

For example, online gaming applications may exchange continuous UDP datagrams while maintaining game-session information at the application layer.

**Advantages:** Lower overhead, no transport-level connection setup and flexibility for real-time applications.

**Disadvantages:** No built-in reliable delivery, ordering, retransmission or duplicate suppression.

**Limitation:** Applications requiring reliable delivery must implement suitable mechanisms themselves or use a higher-level protocol that provides them.

# 19. TCP VS UDP: DETAILED COMPARISON

TCP and UDP are both transport-layer protocols, but their internal mechanisms and application requirements differ significantly.

| Feature | TCP | UDP |
|---|---|---|
| Full name | Transmission Control Protocol | User Datagram Protocol |
| Communication | Connection-oriented | Connectionless |
| Connection setup | Three-way handshake | No handshake |
| Reliability | Built-in reliable delivery mechanisms | No guaranteed delivery |
| Ordering | Ordered byte stream | No ordering guarantee |
| Acknowledgements | Yes | No built-in ACK |
| Retransmission | Yes | No built-in retransmission |
| Flow control | Yes | No built-in flow control |
| Congestion control | Yes | No built-in TCP-style congestion control |
| Header size | Minimum 20 bytes | 8 bytes |
| Data structure | Byte stream divided into segments | Individual datagrams |
| Communication | Full duplex | Message-oriented datagrams |
| Error detection | Checksum | Checksum |
| Broadcast/multicast | Not supported by TCP | Supported by UDP/IP usage |
| Typical use | Web, file transfer, email | DNS, voice, gaming, streaming |
| Overhead | Higher | Lower |

**Practical comparison:**

Consider downloading a large software installation file.

If a portion of the file is lost, the missing information must be recovered to ensure that the downloaded file is complete. TCP is therefore appropriate.

Now consider a live voice call.

If an audio packet is delayed significantly, retransmitting it may be useless because the conversation has already moved forward. UDP is therefore often preferred.

However, the distinction is not absolute. Modern protocols can implement reliability over UDP, and some real-time applications use TCP where appropriate.

For example, QUIC provides reliable streams and congestion control over UDP, and HTTP/3 uses QUIC.

# 20. PORT NUMBERS AND THEIR CLASSIFICATION

Port numbers are 16-bit numerical identifiers used by transport-layer protocols to identify communication endpoints.

Since port numbers are 16 bits long, their numerical range is:

0–65535

Port numbers are divided into three major categories by IANA.

## 20.1 Well-Known Ports

Range: 0–1023

These ports are associated with commonly used services and protocols.

Examples:

HTTP – 80
HTTPS – 443
FTP – 21
SSH – 22
DNS – 53

These ports are commonly used by standard network services.

## 20.2 Registered Ports

Range: 1024–49151

These ports are registered for particular applications and services.

Examples:

Microsoft SQL Server – 1433
MySQL – 3306
PostgreSQL – 5432
Remote Desktop Protocol – 3389

## 20.3 Dynamic or Private Ports

Range: 49152–65535

These ports are available for temporary or private use, including many client-side ephemeral connections.

For example, when a laptop connects to an HTTPS server, the client may use a temporary source port such as 53000 while the server listens on TCP port 443.

The source port helps distinguish the client's connection from other simultaneous connections.

An important point is that these ranges are administrative port classifications. Actual operating-system ephemeral port ranges may differ according to system configuration.

# 21. COMMON PORT NUMBERS AND THEIR APPLICATIONS

The following ports are frequently encountered in networking laboratories, system administration and security studies.

| Port | Protocol | Service | Practical Use |
|---:|---|---|---|
| 20 | TCP | FTP Data | Traditional FTP data transfer |
| 21 | TCP | FTP Control | FTP command communication |
| 22 | TCP | SSH | Secure remote login |
| 23 | TCP | Telnet | Unencrypted remote terminal |
| 25 | TCP | SMTP | Email transfer between mail servers |
| 53 | UDP/TCP | DNS | Domain name resolution |
| 67 | UDP | DHCP Server | DHCP server communication |
| 68 | UDP | DHCP Client | DHCP client communication |
| 69 | UDP | TFTP | Simple file transfer |
| 80 | TCP | HTTP | Web communication |
| 110 | TCP | POP3 | Email retrieval |
| 123 | UDP | NTP | Network time synchronization |
| 143 | TCP | IMAP | Email access and management |
| 161 | UDP | SNMP | Network monitoring |
| 162 | UDP | SNMP Trap | Network notifications |
| 179 | TCP | BGP | Inter-domain routing |
| 389 | TCP/UDP | LDAP | Directory services |
| 443 | TCP | HTTPS | Secure web communication |
| 445 | TCP | SMB | Windows file sharing |
| 514 | UDP | Syslog | Traditional syslog transmission |
| 587 | TCP | SMTP Submission | Email submission |
| 993 | TCP | IMAPS | Secure IMAP |
| 995 | TCP | POP3S | Secure POP3 |
| 1433 | TCP | Microsoft SQL Server | Database communication |
| 3306 | TCP | MySQL | Database communication |
| 3389 | TCP/UDP | RDP | Remote desktop communication |
| 5432 | TCP | PostgreSQL | Database communication |

Port numbers alone do not guarantee that a particular service is running or that the traffic is secure.

For example, port 443 is commonly used for HTTPS, but an application can technically use other ports for encrypted communication.

Similarly, DNS commonly uses UDP port 53 for ordinary queries, but TCP port 53 is also important for larger responses, zone transfers and other DNS operations.

# 22. CLIENT-SERVER COMMUNICATION MODEL

The client-server model is a networking architecture in which one system requests services and another system provides them.

The client initiates communication, while the server waits for incoming requests and processes them.

Examples include:

- Web browsers communicating with web servers.
- Email applications communicating with mail servers.
- Database applications communicating with database servers.
- Mobile applications communicating with cloud servers.

## 22.1 Client

A client is an application or device that requests a service.

Examples:

Google Chrome, Mozilla Firefox, an email application or a mobile banking application.

## 22.2 Server

A server is a system or application that provides services to clients.

Examples:

A web server, DNS server, database server or file server.

## 22.3 How Client-Server Communication Works

Consider a user accessing a website.

Step 1: The user enters a website address in a browser.

Step 2: The browser obtains the server's IP address through DNS resolution, if necessary.

Step 3: The client establishes the required transport communication.

Step 4: The browser sends an HTTP request to the server.

Step 5: The server processes the request.

Step 6: The server sends an HTTP response containing the requested information.

Step 7: The browser displays the webpage.

<diagram>
Client (Web Browser)
        |
        | Request
        v
   Network / Internet
        |
        v
Server (Web Application)
        |
        | Response
        v
   Network / Internet
        |
        v
Client Displays Webpage
</diagram>

A server may handle thousands of clients simultaneously.

For example, a popular website can receive requests from many users at the same time, and its server infrastructure uses transport-layer ports and connection-management mechanisms to distinguish individual communication sessions.

# 23. SOCKET PROGRAMMING AND IP ADDRESS-PORT COMBINATION

A socket is a software communication endpoint used by applications to exchange data over a network.

A socket is generally associated with:

- IP address.
- Transport protocol.
- Port number.

For example:

192.168.1.10:443

This represents a local or remote endpoint using port 443.

A TCP connection is commonly identified by a four-tuple:

1. Source IP address.
2. Source port.
3. Destination IP address.
4. Destination port.

The transport protocol is also part of the broader connection identification context.

Example:

Client:
192.168.1.20:53000

Server:
203.0.113.10:443

Protocol:
TCP

This combination identifies a particular TCP connection.

A second client can connect to the same server port using a different source port.

Therefore, a web server can handle many simultaneous client connections through the same listening port.

In socket programming, TCP applications commonly use operations such as:

- socket()
- bind()
- listen()
- accept()
- connect()
- send()
- recv()
- close()

UDP applications commonly use:

- socket()
- bind()
- sendto()
- recvfrom()
- close()

TCP server applications generally listen for incoming connections, whereas UDP applications can receive datagrams without establishing individual transport connections.

# 24. PACKETS, SEGMENTS AND DATAGRAMS

The terms packet, segment and datagram are related to different stages of network communication.

They should not be treated as completely interchangeable terms.

**Application Data**

Information generated by an application, such as a webpage request, an email or a file.

**TCP Segment**

A TCP header combined with application data.

**UDP Datagram**

A UDP header combined with application data.

**IP Packet**

An IP header combined with transport-layer data.

**Frame**

A data-link-layer unit containing an appropriate header and trailer, depending on the technology.

The encapsulation process can be represented as:

Application Data
↓
TCP Segment / UDP Datagram
↓
IP Packet
↓
Network Access Frame
↓
Physical Transmission

Example:

When a browser sends an HTTPS request using HTTP/2 over TCP:

1. HTTP produces application data.
2. TCP adds its header and creates a segment.
3. IP adds its header and creates an IP packet.
4. Ethernet or Wi-Fi encapsulates the packet into a frame.
5. The frame is transmitted through the network.

When using HTTP/3:

1. HTTP/3 produces application data.
2. QUIC provides transport functions over UDP.
3. UDP adds its header.
4. IP encapsulates the UDP datagram.
5. The network access layer transmits the resulting frame.

The terminology depends on the protocol being discussed.

# 25. APPLICATION LAYER AND ITS RELATIONSHIP WITH TCP AND UDP

The Application Layer provides network services directly to software applications.

It defines the rules for how applications exchange information.

TCP and UDP do not independently define the meaning of application data. Instead, application-layer protocols determine how the information should be structured and interpreted.

For example, TCP can transport an HTTP message, but HTTP defines the structure of the request and response.

Some important application-layer protocols are discussed below.

## 25.1 HTTP (Hypertext Transfer Protocol)

HTTP is an application-layer protocol used for transferring web resources between clients and servers.

It is commonly used for websites, APIs and web applications.

HTTP/1.1 and HTTP/2 commonly operate over TCP.

Example:

A browser requests:

GET /index.html HTTP/1.1

Host: example.com

The server responds with an HTTP status code and the requested resource.

HTTP is not encrypted by itself.

For secure communication, HTTPS uses HTTP over a protected transport, traditionally TLS over TCP.

## 25.2 HTTPS (Hypertext Transfer Protocol Secure)

HTTPS is the secure form of HTTP.

It uses TLS to provide encryption, authentication and integrity protection.

Traditional HTTPS commonly uses TCP port 443.

HTTP/3 also uses HTTPS but operates over QUIC, which runs over UDP.

Therefore, HTTPS should not be understood as exclusively a TCP protocol.

## 25.3 DNS (Domain Name System)

DNS translates human-readable domain names into IP addresses.

Example:

www.example.com → IP address

DNS commonly uses UDP port 53 for ordinary queries.

TCP port 53 is also used for specific DNS operations, including zone transfers and cases requiring TCP transport.

DNS is essential because users generally remember domain names more easily than numerical IP addresses.

## 25.4 FTP (File Transfer Protocol)

FTP is used for transferring files between clients and servers.

Traditional FTP uses:

TCP port 21 for control communication.

TCP port 20 for active-mode data communication.

In passive mode, the server generally uses a separately negotiated data port.

FTP does not provide encryption by default.

Therefore, secure alternatives such as SFTP or FTPS are often preferred.

SFTP operates over SSH, commonly using TCP port 22. It is not simply another name for FTP.

## 25.5 SMTP (Simple Mail Transfer Protocol)

SMTP is used for sending and relaying email messages.

Common ports include:

25 – Mail server-to-server transfer.

587 – Message submission.

465 – Commonly used for implicit TLS email submission.

SMTP is generally used for sending messages rather than retrieving them.

## 25.6 POP3 (Post Office Protocol Version 3)

POP3 is an email retrieval protocol.

Common ports:

110 – Standard POP3.

995 – POP3 over TLS.

POP3 traditionally focuses on downloading email messages from a server to a client.

## 25.7 IMAP (Internet Message Access Protocol)

IMAP allows users to access and manage email stored on a mail server.

Common ports:

143 – Standard IMAP.

993 – IMAP over TLS.

Unlike traditional POP3 usage, IMAP is designed to support synchronized access to server-side mailboxes across multiple devices.

## 25.8 DHCP (Dynamic Host Configuration Protocol)

DHCP automatically provides network configuration to devices.

It can assign:

- IP addresses.
- Subnet masks.
- Default gateways.
- DNS server addresses.
- Lease durations.

DHCP for IPv4 uses UDP ports 67 and 68.

A simplified DHCP process is known as DORA:

Discover – Client searches for DHCP servers.

Offer – Server offers an IP configuration.

Request – Client requests the offered configuration.

Acknowledge – Server confirms the lease.

DHCP makes large networks easier to administer because administrators do not need to manually configure every device.

## 25.9 SSH (Secure Shell)

SSH provides secure remote access to network devices and servers.

It commonly uses TCP port 22.

SSH encrypts the communication channel and supports secure remote login, command execution and file transfer through related mechanisms.

It is widely used in Linux administration and network-device management.

## 25.10 SNMP (Simple Network Management Protocol)

SNMP is used for monitoring and managing network devices.

Examples include:

- Routers.
- Switches.
- Servers.
- Printers.
- Network monitoring systems.

SNMP commonly uses UDP port 161 for requests and responses, and UDP port 162 for traps.

SNMPv3 adds important security capabilities such as authentication and privacy.

## 25.11 NTP (Network Time Protocol)

NTP synchronizes clocks across networked devices.

It commonly uses UDP port 123.

Correct time synchronization is important for log analysis, security certificates, authentication systems and distributed applications.

# 26. TCP AND UDP IN REAL-WORLD APPLICATIONS

The selection of TCP or UDP depends on the communication requirements of an application.

**Web browsing**

Traditional HTTP/1.1 and HTTP/2 generally use TCP because reliable, ordered delivery is important.

HTTP/3 uses QUIC over UDP while providing reliable streams at the QUIC layer.

**File transfer**

TCP is commonly used because file integrity and complete delivery are essential.

Examples include traditional FTP, SFTP and many download services.

**Video conferencing**

UDP is commonly used by real-time media transport because reducing delay is important.

RTP commonly operates over UDP.

However, modern conferencing applications may use additional transport mechanisms and fallback strategies.

**Online gaming**

UDP is frequently used for real-time game-state updates because receiving the newest information may be more important than retransmitting older updates.

TCP may still be used for account management, authentication or other reliable operations.

**DNS resolution**

UDP is commonly used for standard DNS queries because it has relatively low overhead.

TCP is also supported and required for certain operations.

**Email communication**

TCP is generally used for SMTP, POP3 and IMAP because email messages should be transferred reliably.

**Network monitoring**

SNMP commonly uses UDP because its request-response operations are relatively lightweight.

These examples demonstrate that protocol selection is based on application requirements rather than the assumption that one transport protocol is universally superior.

# 27. TCP AND UDP STANDARDS AND RFC DOCUMENTATION

TCP and UDP are standardized through documents published by the Internet Engineering Task Force (IETF).

Important RFC documents include:

**1. RFC 9293 – Transmission Control Protocol**

Defines the current core TCP specification and supersedes RFC 793.

**2. RFC 768 – User Datagram Protocol**

Defines the UDP protocol and its basic datagram structure.

**3. RFC 1122 – Requirements for Internet Hosts: Communication Layers**

Defines important requirements for Internet hosts, including transport-layer behaviour.

**4. RFC 5681 – TCP Congestion Control**

Describes standard TCP congestion-control algorithms and behaviour.

**5. RFC 6298 – Computing TCP's Retransmission Timer**

Describes the calculation of TCP retransmission timeout values.

**6. RFC 2018 – TCP Selective Acknowledgement Options**

Defines the TCP Selective Acknowledgement mechanism.

**7. RFC 9000 – QUIC: A UDP-Based Multiplexed and Secure Transport**

Defines QUIC, a modern transport protocol operating over UDP.

**8. RFC 9001 – Using TLS to Secure QUIC**

Describes the integration of TLS security into QUIC.

**9. RFC 9114 – HTTP/3**

Defines HTTP/3 communication over QUIC.

**10. RFC 6335 – Internet Assigned Numbers Authority (IANA) Procedures for the Management of the Service Name and Transport Protocol Port Number Registry**

Describes the management and classification of transport protocol port numbers.

These RFCs are useful references for understanding the technical specifications and development of modern transport-layer communication.

# 28. ADVANTAGES, DISADVANTAGES AND TECHNICAL LIMITATIONS

## TCP

**Advantages:**

- Provides reliable data transmission.
- Maintains correct data ordering.
- Supports retransmission of lost data.
- Includes flow control.
- Includes congestion control.
- Supports full-duplex communication.
- Suitable for file transfers, web communication and email services.

**Disadvantages:**

- Requires connection establishment.
- Has a larger header than UDP.
- Introduces acknowledgement and retransmission overhead.
- Can experience additional delays due to retransmissions.
- Maintains connection state at both endpoints.

**Technical limitations:**

TCP provides a byte stream rather than preserving application message boundaries. Applications requiring separate messages must define their own framing mechanism.

TCP's in-order delivery can also create head-of-line blocking within a connection. If an earlier segment is missing, later received data cannot normally be delivered to the application beyond that missing portion.

TCP reliability does not mean that delivery is guaranteed under every circumstance. A connection can still fail because of network outages, endpoint crashes or exhausted resources.

TCP also cannot independently guarantee confidentiality or authentication. These services require additional protocols such as TLS.

## UDP

**Advantages:**

- Small 8-byte header.
- No connection-establishment handshake.
- Low protocol overhead.
- Supports multicast and broadcast use cases through IP.
- Suitable for real-time applications.
- Allows applications to implement their own reliability mechanisms.
- Useful for simple request-response communication.

**Disadvantages:**

- Does not guarantee delivery.
- Does not guarantee packet ordering.
- Does not provide built-in retransmission.
- Does not provide TCP-style flow control.
- Does not provide TCP-style congestion control.
- Applications may need additional mechanisms to handle packet loss.

**Technical limitations:**

UDP itself does not guarantee that the receiving application will receive every datagram.

Applications using UDP over the Internet must consider congestion and implement suitable congestion-control behaviour where required.

Large UDP datagrams may also encounter IP fragmentation or packet-size restrictions. Applications often need to account for path MTU limitations.

UDP does not provide encryption, authentication or application-level security by itself.

An application may implement these services through a higher-level protocol such as QUIC or DTLS.

# 29. COMMON NETWORKING TERMS AND CONCEPTS

The following terms are important for understanding TCP and UDP.

**MSS (Maximum Segment Size):**

The maximum amount of TCP application data that can be carried in a TCP segment, excluding the TCP and IP headers.

**MTU (Maximum Transmission Unit):**

The maximum size of a network-layer packet that can be transmitted over a particular link without fragmentation at that layer.

For standard Ethernet, the common IP MTU is 1500 bytes.

**RTT (Round-Trip Time):**

The time required for a message to travel from sender to receiver and for a response to return.

**RTO (Retransmission Timeout):**

The timeout used by TCP to determine when transmitted data may need retransmission.

**ACK:**

An acknowledgement indicating successful receipt of data up to a specified sequence position.

**SYN:**

A TCP control flag used during connection establishment.

**FIN:**

A TCP control flag used to close a connection gracefully.

**RST:**

A TCP control flag used to reset a connection.

**Socket:**

A communication endpoint used by applications to exchange network data.

**Ephemeral Port:**

A temporary source port commonly allocated by a client for outgoing communication.

**Full-Duplex Communication:**

Communication in which both endpoints can transmit and receive data simultaneously.

**Half-Duplex Communication:**

Communication in which both directions are supported, but not simultaneously.

**Head-of-Line Blocking:**

A condition in which delayed or missing earlier data prevents later data from being delivered or processed in sequence.

**QUIC:**

A modern transport protocol that operates over UDP and provides features such as reliable streams, encryption and congestion control.

# 30. PRACTICAL COMMUNICATION EXAMPLES

## Example 1: Accessing a website using TCP

Suppose a user accesses a website hosted at:

Server IP: 203.0.113.10

Service: HTTPS

Protocol: TCP

Server Port: 443

Client IP: 192.168.1.20

Client Port: 53000

The communication endpoint information is:

Client: 192.168.1.20:53000

Server: 203.0.113.10:443

The browser establishes a TCP connection through the three-way handshake.

After the connection is established, TLS negotiation occurs, followed by HTTP communication.

The server sends the requested webpage data.

TCP ensures that the application receives an ordered byte stream and recovers from many forms of packet loss.

## Example 2: DNS query using UDP

Suppose a user enters:

www.example.com

The computer needs the IP address associated with the domain.

The DNS client sends a query:

Client IP: 192.168.1.20

Client Port: 53000

DNS Server IP: 8.8.8.8

Destination Port: 53

Protocol: UDP

The DNS server processes the request and sends a response.

The client then uses the resulting IP address to communicate with the web server.

If the DNS query or response is lost, the DNS software may retry the request.

## Example 3: Online multiplayer gaming

Suppose two players are participating in an online game.

The gaming application continuously exchanges information about:

- Player position.
- Movement.
- Actions.
- Game state.
- Real-time events.

UDP is often selected because it reduces transport-layer overhead and avoids waiting for retransmission of outdated information.

If a position update is lost, a later update can provide more relevant information.

However, the game may still use TCP or another reliable mechanism for login, payment or account information.

## Example 4: File downloading

Suppose a user downloads a 500 MB software file.

The application requires the complete file to be transferred accurately.

TCP divides the data into segments, tracks sequence numbers and uses acknowledgements to recover from missing data.

This makes TCP suitable for traditional file transfer.

