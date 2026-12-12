# DHCP (DYNAMIC HOST CONFIGURATION PROTOCOL)
## Complete Study Notes – Computer Networking

---

# TABLE OF CONTENTS

1. Introduction to DHCP
2. Why DHCP Is Required
3. What Configuration Does DHCP Provide?
4. DHCP Architecture and Components
5. DHCP Working Environment
6. DHCP DORA Process (Complete Explanation)
7. DHCP Lease Mechanism
8. DHCP Renewal and Rebinding Process
9. DHCP Release and Decline
10. DHCP Message Types
11. DHCP Packet Structure
12. DHCP Options and Their Functions
13. DHCP Ports and Transport Protocol
14. DHCP Scope, Pool, Exclusion and Reservation
15. DHCP Relay Agent
16. DHCP Allocation Methods
17. DHCPv4 vs DHCPv6
18. DHCPv6 Working Mechanism
19. DHCP in Real-World Networks
20. Practical Configuration Examples
21. DHCP Security and Common Attacks
22. DHCP Limitations
23. DHCP Troubleshooting
24. Important Networking Terms
25. DHCP vs DNS vs BOOTP vs Static IP
26. Summary and Revision Points
27. Technical References

---

# 1. INTRODUCTION TO DHCP

## 1.1 What is DHCP?

DHCP stands for Dynamic Host Configuration Protocol.

It is a network management protocol that automatically provides IP configuration information to devices connected to a network.

Whenever a computer, smartphone, printer, or other network-enabled device joins a network, it needs certain configuration parameters to communicate properly.

These typically include:

- IP address
- Subnet mask
- Default gateway
- DNS server address
- Lease duration

Without this configuration, a device may be connected physically or wirelessly but still be unable to communicate properly with other networks.

DHCP automates this configuration process.

### Real-world example

Imagine an office with 200 employees.

Every employee has a laptop. Whenever someone connects their laptop to the office Wi-Fi, the laptop needs an IP address.

Without DHCP, the network administrator would have to manually configure the IP address, subnet mask, gateway and DNS settings on every laptop.

This creates unnecessary work and increases the possibility of configuration errors.

With DHCP:

1. The employee connects to Wi-Fi.
2. The laptop requests network configuration.
3. A DHCP server provides the required settings.
4. The laptop configures itself.
5. The employee can start accessing network resources.

The entire process is generally automatic.

## 1.2 Basic definition

DHCP is a client-server protocol that dynamically assigns IP addresses and distributes network configuration parameters to devices.

**Standard:** RFC 2131 for DHCPv4.

**Related standard:** RFC 2132 for DHCP options.

---

# 2. WHY DHCP IS REQUIRED

To understand DHCP, first understand what a device needs before it can communicate over an IP network.

Consider a laptop joining a Wi-Fi network.

It needs the following information:

| Parameter | Example | Purpose |
|---|---|---|
| IP address | 192.168.1.25 | Identifies the device on the network |
| Subnet mask | 255.255.255.0 | Identifies the local network portion |
| Default gateway | 192.168.1.1 | Provides access to other networks |
| DNS server | 8.8.8.8 | Resolves domain names into IP addresses |
| Lease time | 24 hours | Determines how long the address can be used |

### What happens without DHCP?

The administrator must configure each device manually.

For example:

Laptop 1:
- IP: 192.168.1.10

Laptop 2:
- IP: 192.168.1.11

Laptop 3:
- IP: 192.168.1.12

If two devices are accidentally configured with the same IP address, an IP address conflict can occur.

### Problems DHCP solves

1. Manual configuration: eliminates the need to configure every device individually.
2. IP conflicts: helps prevent duplicate allocation through centralized address management.
3. Network scalability: makes it easier to manage hundreds or thousands of devices.
4. Address reuse: allows addresses to return to the available pool after leases expire or are released.
5. Centralized administration: allows administrators to manage network configuration from a DHCP server.

**Important:** DHCP reduces IP configuration errors, but it does not guarantee that conflicts can never occur. Incorrect static configurations or rogue DHCP servers can still cause problems.

---

# 3. WHAT CONFIGURATION DOES DHCP PROVIDE?

DHCP can provide more than just an IP address.

It distributes configuration parameters through DHCP options.

## 3.1 IP Address

Example: 192.168.1.25

An IP address identifies a device's network interface at the IP layer.

## 3.2 Subnet Mask

Example: 255.255.255.0

A subnet mask helps a device determine which IP addresses belong to its local network.

For example:

IP address: 192.168.1.25  
Subnet mask: 255.255.255.0

Network address: 192.168.1.0/24

The device can use this information to determine whether another destination is local or must be reached through a router.

## 3.3 Default Gateway

Example: 192.168.1.1

A default gateway is normally the router interface that forwards traffic to destinations outside the local subnet.

Example:

Laptop → Router → Internet

When the laptop wants to contact 8.8.8.8, it sends traffic through its default gateway if the destination is outside its local subnet.

## 3.4 DNS Server

Example: 8.8.8.8

DNS translates domain names into IP addresses.

For example:

www.example.com → IP address

DHCP can tell the client which DNS server to use.

## 3.5 Lease Duration

A lease specifies how long the client may use the assigned address.

Example:

A DHCP server provides:

IP: 192.168.1.25  
Lease: 24 hours

The client must renew the lease before its validity expires if it wants to continue using that address.

---

# 4. DHCP ARCHITECTURE AND COMPONENTS

DHCP follows a client-server architecture.

There are several important components.

## 4.1 DHCP Client

A DHCP client is the device requesting network configuration.

Examples:
- Laptop
- Smartphone
- Desktop computer
- Network printer
- IP camera

Its responsibility is to request and apply network configuration.

## 4.2 DHCP Server

A DHCP server manages IP address allocation and provides configuration information.

Examples:
- Windows Server DHCP
- Linux DHCP server
- Router with built-in DHCP functionality
- Enterprise network DHCP appliance

The server maintains information about available addresses and active leases.

## 4.3 DHCP Scope

A scope defines the IP address range available for allocation on a particular network.

Example:

Network: 192.168.1.0/24

DHCP scope:
192.168.1.50 – 192.168.1.200

The server can allocate addresses from this range, subject to exclusions, reservations and existing leases.

## 4.4 DHCP Pool

The pool is the collection of addresses available for dynamic assignment.

Example:

192.168.1.50
192.168.1.51
192.168.1.52
...
192.168.1.200

## 4.5 DHCP Relay Agent

A relay agent forwards DHCP messages between clients and servers located on different IP networks.

This is important because DHCPv4's initial client broadcasts are normally limited to the local broadcast domain.

A relay agent allows a centralized DHCP server to serve multiple networks.

## 4.6 DHCP Administrator

The administrator configures:
- Address ranges
- Subnet masks
- Gateways
- DNS servers
- Lease durations
- Exclusions
- Reservations
- Security policies

### DHCP architecture diagram

                  DHCP SERVER
               (192.168.1.10)
                      |
              Manages IP Pool
                      |
        ---------------------------
        |            |            |
      Laptop       Desktop      Printer
      Client        Client       Client
        |            |            |
        ---------------------------
               Network Switch

The server provides configuration to clients through DHCP messages.

---

# 5. DHCP WORKING ENVIRONMENT

Before understanding DORA, understand what happens when a device joins a network.

Suppose a laptop connects to an office network for the first time.

It does not yet have a usable IPv4 address assigned through DHCP.

The laptop initially needs to locate a DHCP server.

However, it does not necessarily know:
- The DHCP server's IP address.
- Its own valid IPv4 address.
- Which server is available.
- Which address it should use.

DHCP is designed to solve this initial configuration problem.

## 5.1 Broadcast communication

A broadcast is a packet sent to all devices within a particular broadcast domain.

For initial DHCPv4 discovery, the client commonly uses:

Source IP: 0.0.0.0  
Destination IP: 255.255.255.255

The client uses 0.0.0.0 because it does not yet have its assigned IPv4 address.

The destination 255.255.255.255 is the limited broadcast address.

**Why broadcast?**

Because the client does not know the DHCP server's IP address.

Broadcasting allows available DHCP servers on the local network to receive the discovery message.

---

# 6. DHCP DORA PROCESS

DORA is the most important concept in DHCPv4.

DORA represents four messages:

D – Discover  
O – Offer  
R – Request  
A – Acknowledgment

These messages establish the normal four-message process for obtaining an IPv4 address.

## 6.1 Complete DORA flowchart

       DHCP CLIENT                  DHCP SERVER
            |                            |
            |                            |
            |------ DISCOVER ----------->|
            |                            |
            |<------- OFFER -------------|
            |                            |
            |------ REQUEST ------------>|
            |                            |
            |<------- ACK ---------------|
            |                            |
            |                            |
       IP CONFIGURATION COMPLETE

Let's understand each stage.

## 6.2 Stage 1 – DHCPDISCOVER

**Definition:**

DHCPDISCOVER is the message sent by a DHCP client to locate available DHCP servers.

### What happens?

A laptop joins a Wi-Fi network.

It does not have an IPv4 address assigned by DHCP.

The client sends a DHCPDISCOVER message.

Since it does not know the DHCP server's address, it commonly sends a broadcast.

Example:

Source IP: 0.0.0.0  
Destination IP: 255.255.255.255  
UDP source port: 68  
UDP destination port: 67

The message essentially communicates:

"I have joined this network. Is there a DHCP server available to provide me with an IP address?"

### Real-world example

An employee opens their laptop and connects to the company Wi-Fi.

The laptop broadcasts DHCPDISCOVER to locate a DHCP server.

The DHCP server receives the message and checks its available address pool.

## 6.3 Stage 2 – DHCPOFFER

**Definition:**

DHCPOFFER is the response sent by a DHCP server containing a proposed IP address and configuration parameters.

### What happens?

The DHCP server receives DHCPDISCOVER.

It checks:
- Whether an address is available.
- Which subnet the client belongs to.
- Whether the client has a previous lease.
- Which configuration options must be provided.

Suppose the server selects:

IP address: 192.168.1.50  
Subnet mask: 255.255.255.0  
Gateway: 192.168.1.1  
DNS: 8.8.8.8  
Lease duration: 24 hours

The server sends a DHCPOFFER.

The message essentially communicates:

"I can provide you with 192.168.1.50 and the following network configuration."

### Important point

An OFFER is a proposal. It is not yet the final confirmation that the client has obtained the address.

The client still needs to send a DHCPREQUEST.

## 6.4 Stage 3 – DHCPREQUEST

**Definition:**

DHCPREQUEST is the message through which a client requests the offered IP address from a selected DHCP server.

### What happens?

The client receives one or more DHCP offers.

If multiple DHCP servers respond, the client generally selects one offer.

It then broadcasts DHCPREQUEST to indicate which server and address it has selected.

Example:

Selected server: 192.168.1.10  
Requested IP: 192.168.1.50

The message essentially communicates:

"I have selected your offer. Please assign me this IP address."

### Why broadcast the request?

In the initial selection process, broadcasting also informs other DHCP servers that the client has selected a particular offer.

Other servers can then withdraw their unselected offers and make their proposed addresses available again.

## 6.5 Stage 4 – DHCPACK

**Definition:**

DHCPACK is the acknowledgment sent by the DHCP server confirming the client's configuration.

### What happens?

The selected DHCP server processes DHCPREQUEST.

It confirms the allocation and sends DHCPACK.

The message includes the assigned address and applicable configuration parameters.

Example:

IP: 192.168.1.50  
Subnet mask: 255.255.255.0  
Gateway: 192.168.1.1  
DNS: 8.8.8.8  
Lease: 24 hours

The client configures its network interface.

DORA is complete.

### Real-world result

The laptop can now communicate with other devices and access the internet, assuming routing, DNS and other network services are working correctly.

## 6.6 Complete DORA example

Imagine a college computer laboratory with 50 computers.

The DHCP server has the following pool:

192.168.10.50 – 192.168.10.100

A student switches on a computer.

| Stage | Message | Action |
|---|---|---|
| 1 | Discover | Computer searches for a DHCP server |
| 2 | Offer | Server offers 192.168.10.50 |
| 3 | Request | Computer requests 192.168.10.50 |
| 4 | ACK | Server confirms the address |

Final configuration:

IP: 192.168.10.50  
Subnet mask: 255.255.255.0  
Gateway: 192.168.10.1  
DNS: 192.168.10.2

The computer is now configured.

---

# 7. DHCP LEASE MECHANISM

## 7.1 What is a DHCP lease?

A DHCP lease is the period during which a client is permitted to use an assigned IP address.

DHCP generally does not allocate every address permanently.

Instead, addresses are leased for a specified period.

### Example

A smartphone connects to a home router.

The router assigns:

IP: 192.168.1.105  
Lease time: 12 hours

The smartphone may use this address during the lease period.

When the lease approaches expiration, the client attempts to renew it.

## 7.2 Why does DHCP use leases?

Consider a university with 1,000 students but only 300 available network addresses.

Students connect and disconnect throughout the day.

If addresses were permanently assigned, many could remain unavailable even when their original devices were no longer using the network.

Lease management allows unused addresses to be reclaimed and reassigned.

## 7.3 Lease lifecycle

       Address Available
              |
              v
        Address Offered
              |
              v
        Address Assigned
              |
              v
          Lease Active
              |
              v
        Renewal Attempt
          /       \
      Success    Failure
        |           |
        v           v
    Lease       Rebinding
    Extended       |
                   v
              Expiration
                   |
                   v
             Address Returns
               to Pool

The exact server-side handling depends on the lease state and implementation.

---

# 8. DHCP RENEWAL AND REBINDING PROCESS

DORA is not repeated every time a lease needs extending.

DHCPv4 uses lease timers to manage renewal.

Two important timers are:

- T1: Renewal time
- T2: Rebinding time

## 8.1 T1 – Renewal Time

T1 is normally set to 50% of the lease duration unless otherwise configured.

At T1, the client attempts to contact the original DHCP server to renew its lease.

Example:

Lease duration: 24 hours

T1 = 12 hours

At the 12-hour mark, the client sends a DHCPREQUEST to the original DHCP server.

This is generally a unicast request.

The server may respond with DHCPACK.

The lease is extended.

## 8.2 T2 – Rebinding Time

T2 is normally set to 87.5% of the lease duration unless otherwise configured.

It is used when the client has not successfully renewed its lease with the original server.

At T2, the client enters rebinding.

It broadcasts DHCPREQUEST so that any available DHCP server can respond.

Example:

Lease duration: 24 hours

T1 = 12 hours  
T2 = 21 hours

If the original server is unavailable, the client attempts to renew through another available server.

## 8.3 Renewal timeline

Example: 24-hour lease

0 hours         12 hours       21 hours       24 hours
   |                |              |              |
   |----------------|--------------|--------------|
   |                |              |              |
 Lease begins       T1             T2          Expiry
                    |              |
                    |              |
             Unicast request   Broadcast request
             to original       to available
             DHCP server       DHCP servers

If the lease expires without successful renewal, the client must stop using that leased address.

**Important:** The 50% and 87.5% values are normal defaults, not universal fixed values.

---

# 9. DHCP RELEASE AND DECLINE

These are two different DHCP messages.

## 9.1 DHCPRELEASE

A client sends DHCPRELEASE when it voluntarily gives up its leased IP address.

Example:

An employee disconnects a device from a managed network and the operating system releases its lease.

The DHCP server can mark the address as available for reuse.

The message is normally sent to the server that provided the lease.

## 9.2 DHCPDECLINE

A client sends DHCPDECLINE when it detects that an offered or assigned IPv4 address is already in use.

Example:

A DHCP server offers:

192.168.1.50

The client performs an address conflict check and discovers that another device is already using that address.

The client can send DHCPDECLINE to report the conflict.

The server should investigate and avoid allocating the conflicting address.

---

# 10. DHCP MESSAGE TYPES

Important DHCPv4 message types:

| Message | Purpose |
|---|---|
| DHCPDISCOVER | Locate DHCP servers |
| DHCPOFFER | Offer an IP address |
| DHCPREQUEST | Request or renew an address |
| DHCPACK | Confirm configuration |
| DHCPNAK | Reject a request |
| DHCPDECLINE | Report an address conflict |
| DHCPRELEASE | Release a leased address |
| DHCPINFORM | Request configuration parameters without requesting an IP lease |

## 10.1 DHCPNAK

DHCPNAK means DHCP Negative Acknowledgment.

The server sends it when it cannot accept a client's request.

Example:

A laptop has an old lease from Network A.

It moves to Network B but tries to use the old address.

The new network's DHCP server may reject the request using DHCPNAK.

The client then needs to obtain appropriate configuration for the new network.

## 10.2 DHCPINFORM

DHCPINFORM is used by a client that already has an IP address configured through another method but needs additional configuration information from DHCP.

Example:

A device has a manually configured IP address but needs the DHCP server to provide DNS server information.

---

# 11. DHCP PACKET STRUCTURE

DHCPv4 messages use a BOOTP-compatible packet format.

The DHCP message is carried inside UDP.

Understanding the packet structure helps when analysing network traffic using Wireshark.

## 11.1 Main packet fields

| Field | Size | Meaning |
|---|---:|---|
| OP | 1 byte | Message operation: request or reply |
| HTYPE | 1 byte | Hardware address type |
| HLEN | 1 byte | Hardware address length |
| HOPS | 1 byte | Relay hop count |
| XID | 4 bytes | Transaction identifier |
| SECS | 2 bytes | Seconds elapsed |
| FLAGS | 2 bytes | Broadcast-related flags |
| CIADDR | 4 bytes | Client IP address |
| YIADDR | 4 bytes | Your/client offered IP address |
| SIADDR | 4 bytes | Next server address |
| GIADDR | 4 bytes | Relay agent IP address |
| CHADDR | 16 bytes | Client hardware address field |
| SNAME | 64 bytes | Optional server hostname |
| FILE | 128 bytes | Optional boot filename |
| OPTIONS | Variable | DHCP options |

## 11.2 Important fields explained

### XID – Transaction ID

A transaction identifier used to associate DHCP requests and responses.

Example:

Client sends DHCPDISCOVER with XID 123456.

The corresponding server response uses the same transaction ID so the client can identify the related exchange.

### CHADDR – Client Hardware Address

Contains the client's hardware address field.

For a typical Ethernet client, it carries the client's MAC address.

Example:

00:1A:2B:3C:4D:5E

### CIADDR – Client IP Address

Used when the client already has an address, such as during lease renewal.

### YIADDR – Your IP Address

Contains the IP address being offered or assigned to the client.

### GIADDR – Gateway/Relay Agent Address

Used by DHCP relay agents to identify the network from which the client request originated.

This helps the DHCP server choose the correct scope.

### FLAGS

Contains flags, including the broadcast flag, which indicates whether the client requests broadcast delivery of the server response.

---

# 12. DHCP OPTIONS AND THEIR FUNCTIONS

DHCP options provide additional network configuration parameters.

RFC 2132 defines many DHCPv4 options.

Important examples:

| Option | Code | Function |
|---|---:|---|
| Subnet Mask | 1 | Provides subnet mask |
| Router | 3 | Provides default gateway |
| DNS Server | 6 | Provides DNS server addresses |
| Host Name | 12 | Provides or identifies hostname information |
| Domain Name | 15 | Provides domain name |
| Broadcast Address | 28 | Provides subnet broadcast address |
| Requested IP Address | 50 | Requests a particular IP address |
| Lease Time | 51 | Specifies lease duration |
| Message Type | 53 | Identifies DHCP message type |
| Server Identifier | 54 | Identifies DHCP server |
| Parameter Request List | 55 | Lists requested configuration options |
| Renewal Time | 58 | Specifies T1 |
| Rebinding Time | 59 | Specifies T2 |

### Example

A DHCP server provides the following:

Option 1: 255.255.255.0  
Option 3: 192.168.1.1  
Option 6: 8.8.8.8  
Option 51: 86400 seconds

This means:

- Subnet mask: 255.255.255.0
- Gateway: 192.168.1.1
- DNS server: 8.8.8.8
- Lease: 24 hours

The client uses these values to configure its network interface.

---

# 13. DHCP PORTS AND TRANSPORT PROTOCOL

DHCP uses UDP (User Datagram Protocol).

It does not use TCP for normal DHCPv4 client-server communication.

## 13.1 DHCPv4 ports

| Device | UDP Port |
|---|---:|
| DHCP Server | 67 |
| DHCP Client | 68 |

Typical initial discovery:

Client: UDP source port 68  
Server: UDP destination port 67

Typical server-to-client response:

Server: UDP source port 67  
Client: UDP destination port 68

## 13.2 Why UDP?

UDP is connectionless.

It does not require a TCP three-way handshake before sending a message.

This is useful because a DHCP client may not yet have a configured IP address.

DHCP has its own message exchange, transaction identifiers, retransmissions and timers to manage communication.

## 13.3 Important distinction

DHCP is an application-layer protocol.

UDP operates at the transport layer.

IP operates at the internet/network layer.

Ethernet or Wi-Fi provides the link-layer transport.

### Protocol encapsulation

Ethernet / Wi-Fi
       |
       v
       IP
       |
       v
       UDP
       |
       v
      DHCP

---

# 14. SCOPE, POOL, EXCLUSION AND RESERVATION

These terms are important in DHCP administration.

## 14.1 Scope

A scope is a configured address range and associated configuration for a subnet.

Example:

Network: 192.168.10.0/24

Scope: 192.168.10.50 – 192.168.10.200

## 14.2 Pool

The available addresses from which the DHCP server can allocate addresses.

Example:

192.168.10.50 – 192.168.10.200

## 14.3 Exclusion Range

An exclusion range is an address or range of addresses that the server must not allocate dynamically from its scope.

Example:

Scope: 192.168.10.50 – 192.168.10.200

Excluded:
192.168.10.50 – 192.168.10.60

These addresses might be used for infrastructure devices.

## 14.4 Reservation

A DHCP reservation associates a particular client identifier, commonly a MAC address for Ethernet clients, with a particular IP address.

Example:

Printer MAC: 00:11:22:33:44:55

Reserved IP: 192.168.10.20

When the printer requests configuration, the server can provide its reserved address.

### Difference between dynamic allocation and reservation

Dynamic allocation:
- Address comes from the available pool.
- Different addresses may be assigned over time.

Reservation:
- A particular client identifier is associated with a specified address.
- Useful when a device needs predictable addressing.

**Practical example:** A company printer may use a DHCP reservation so employees can consistently access it using the same IP address.

---

# 15. DHCP RELAY AGENT

## 15.1 What is a DHCP relay agent?

A DHCP relay agent forwards DHCP messages between clients and DHCP servers located on different IP networks.

It is commonly configured on a router or Layer 3 switch.

## 15.2 Why is it required?

DHCPv4 discovery messages are broadcast on the local network.

Routers generally do not forward ordinary IPv4 broadcasts between subnets.

Consider this network:

Network A:
192.168.1.0/24

Network B:
192.168.2.0/24

DHCP server:
192.168.1.10

Client:
192.168.2.25 (address to be allocated)

The client is on Network B, but the DHCP server is on Network A.

The client's broadcast cannot normally cross the router.

A DHCP relay solves this problem.

## 15.3 Relay mechanism

             DHCP SERVER
              192.168.1.10
                    |
                    |
              ROUTER / L3
              DHCP RELAY
                    |
             ----------------
                    |
              NETWORK B
                    |
               DHCP CLIENT
               No IPv4 lease

### Step-by-step

1. Client broadcasts DHCPDISCOVER on Network B.
2. Router receives the broadcast through its DHCP relay configuration.
3. Relay agent forwards the DHCP request to the DHCP server.
4. The relay identifies the client-side network, including through the GIADDR field in DHCPv4.
5. The DHCP server selects the appropriate scope.
6. Server sends its response back through the relay.
7. Relay forwards the response to the client.

## 15.4 Real-world use

A company has 20 branch offices.

Instead of installing a separate DHCP server at every branch, it can use centralized DHCP servers and configure DHCP relay agents on branch routers.

This simplifies administration.

---

# 16. DHCP ALLOCATION METHODS

DHCPv4 commonly supports three address allocation mechanisms.

## 16.1 Dynamic Allocation

The server allocates an address from a pool for a limited lease duration.

Example:

Laptop joins office network.

Server assigns:
192.168.1.50

After the lease is released or expires, the address may become available again.

Use case:
- Employee laptops
- Smartphones
- Guest Wi-Fi

## 16.2 Automatic Allocation

The server permanently assigns an address from its pool to a client.

The client generally receives the same address on subsequent requests.

Use case:
- Environments where persistent automatic assignment is useful.

## 16.3 Manual Allocation

The administrator configures a specific address for a client, while DHCP delivers that configured address.

This is commonly implemented through DHCP reservations.

Use case:
- Printers
- Network appliances
- Specific servers

Note: Product implementations may use different terminology for these mechanisms.

---

# 17. DHCPv4 VS DHCPv6

DHCPv4 provides configuration for IPv4 networks.

DHCPv6 provides configuration for IPv6 networks.

Although they perform similar functions, their message formats, addressing and procedures differ.

| Feature | DHCPv4 | DHCPv6 |
|---|---|---|
| IP version | IPv4 | IPv6 |
| Server UDP port | 67 | 547 |
| Client UDP port | 68 | 546 |
| Initial discovery | Broadcast | Multicast |
| Common initial exchange | DORA | Solicit, Advertise, Request, Reply |
| Address format | 32-bit | 128-bit |
| Relay support | Yes | Yes |
| Address allocation | Yes | Yes |
| Prefix delegation | Not applicable in the same way | Supported |

## 17.1 Important DHCPv6 concept: SLAAC

SLAAC stands for Stateless Address Autoconfiguration.

It allows an IPv6 device to configure an address using information advertised by routers.

SLAAC is not DHCPv6.

An IPv6 network may use:
- SLAAC alone.
- DHCPv6 for additional configuration.
- DHCPv6 for address assignment.
- A combination of these methods.

Router Advertisements contain flags that help clients determine whether DHCPv6 should be used.

## 17.2 Stateful DHCPv6

In stateful DHCPv6, the DHCPv6 server manages the allocation of IPv6 addresses or delegated prefixes.

The server maintains information about those assignments.

## 17.3 Stateless DHCPv6

In stateless DHCPv6, the client obtains its IPv6 address through another mechanism, typically SLAAC, and uses DHCPv6 to obtain additional configuration information.

Example:

A client generates its IPv6 address using SLAAC but obtains DNS server information through DHCPv6.

---

# 18. DHCPv6 WORKING MECHANISM

DHCPv6 does not use the DHCPv4 DORA message names.

Its common four-message address assignment exchange is:

S – Solicit  
A – Advertise  
R – Request  
R – Reply

## 18.1 Solicit

The client searches for available DHCPv6 servers.

## 18.2 Advertise

A DHCPv6 server responds to indicate that it is available.

## 18.3 Request

The client selects a server and requests an IPv6 address, prefix or other configuration.

## 18.4 Reply

The server confirms the assignment and provides the requested information.

### DHCPv6 flowchart

       DHCPv6 CLIENT             DHCPv6 SERVER
             |                         |
             |------ SOLICIT --------->|
             |                         |
             |<----- ADVERTISE --------|
             |                         |
             |------ REQUEST -------->|
             |                         |
             |<------ REPLY -----------|
             |                         |
             v
       IPv6 CONFIGURATION

Other important DHCPv6 messages include:

| Message | Purpose |
|---|---|
| Confirm | Check whether assigned addresses are appropriate on the current link |
| Renew | Renew an existing lease with the original server |
| Rebind | Contact available servers if renewal fails |
| Release | Release assigned addresses or prefixes |
| Decline | Report an address conflict |
| Information-request | Request configuration information without requesting an address |
| Reply | Provide a response to the client |

---

# 19. DHCP IN REAL-WORLD NETWORKS

DHCP is used in many different environments.

## 19.1 Home Networks

A home router generally includes a DHCP server.

Example:

Router IP: 192.168.1.1

Available pool:
192.168.1.100 – 192.168.1.200

When a smartphone joins Wi-Fi, the router provides its IP configuration.

## 19.2 Corporate Networks

Large companies use centralized DHCP services.

Different departments may have separate scopes.

Example:

HR: 10.10.1.0/24

Finance: 10.10.2.0/24

IT: 10.10.3.0/24

A centralized DHCP server can provide configuration for these networks through DHCP relay agents.

## 19.3 Educational Institutions

A university may have thousands of student devices.

DHCP dynamically allocates addresses to:
- Student laptops
- Smartphones
- Lab computers
- Staff computers
- Guest devices

## 19.4 Data Centres

DHCP may be used for certain infrastructure and provisioning networks.

However, critical servers frequently use static addressing or carefully managed reservations and configuration management.

## 19.5 Guest Wi-Fi

Guest devices frequently join and leave.

Dynamic address allocation is convenient because addresses can be reused when leases end.

## 19.6 Internet Service Providers

ISPs may use DHCP to provide network configuration to customer devices.

Some providers also use DHCPv6 Prefix Delegation to assign IPv6 prefixes to customer routers.

The customer router can then use the delegated prefix to configure its internal networks.

---

# 20. PRACTICAL CONFIGURATION EXAMPLES

## 20.1 Example: Home router DHCP configuration

Suppose the home network is:

Router: 192.168.1.1

Subnet: 255.255.255.0

DHCP pool:
192.168.1.100 – 192.168.1.200

DNS:
8.8.8.8

Lease duration:
24 hours

A smartphone connects.

The router assigns:

IP: 192.168.1.100  
Mask: 255.255.255.0  
Gateway: 192.168.1.1  
DNS: 8.8.8.8

The device can now communicate using the configured network parameters.

## 20.2 Example: Windows DHCP server

On a Windows Server installation, DHCP can be configured through Server Manager and the DHCP management console.

Typical steps:

1. Install the DHCP Server role.
2. Authorize the DHCP server in an Active Directory domain where required.
3. Create an IPv4 scope.
4. Specify the starting and ending addresses.
5. Configure exclusions.
6. Set subnet mask and lease duration.
7. Configure gateway and DNS options.
8. Activate the scope.

The server can now allocate addresses to eligible clients.

## 20.3 Example: Linux DHCP server

ISC DHCP Server is a historically common implementation, although it has been declared end-of-life by its maintainers; new deployments should evaluate actively maintained alternatives.

A simplified configuration example for an ISC DHCP server:

    subnet 192.168.1.0 netmask 255.255.255.0 {
        range 192.168.1.100 192.168.1.200;
        option routers 192.168.1.1;
        option subnet-mask 255.255.255.0;
        option domain-name-servers 8.8.8.8;
        default-lease-time 600;
        max-lease-time 7200;
    }

Explanation:

- subnet: defines the network.
- range: defines the dynamic allocation pool.
- option routers: provides the default gateway.
- option subnet-mask: provides the subnet mask.
- option domain-name-servers: provides DNS servers.
- default-lease-time: sets the default lease duration in seconds.
- max-lease-time: sets the maximum permitted lease duration.

This is an illustrative configuration, not a complete production deployment.

---

# 21. DHCP SECURITY AND COMMON ATTACKS

DHCP is essential, but its unauthenticated operation creates security risks.

## 21.1 Rogue DHCP Server

A rogue DHCP server is an unauthorized DHCP server operating on a network.

Example:

An attacker connects an unauthorized router to an office switch.

The router starts distributing DHCP configuration.

Clients may receive:
- Incorrect gateway
- Malicious DNS server
- Incorrect IP configuration

This can redirect traffic or interrupt connectivity.

**Prevention:** DHCP snooping and network access controls.

## 21.2 DHCP Starvation Attack

A DHCP starvation attack attempts to exhaust the available DHCP address pool.

The attacker generates many DHCP requests using different client identifiers or hardware addresses.

The DHCP server may allocate most or all available addresses.

Legitimate devices may then be unable to obtain an IP address.

**Prevention:**
- DHCP snooping
- Port security
- Rate limiting
- Network access controls
- Appropriate pool monitoring

## 21.3 DHCP Spoofing

An attacker may send fraudulent DHCP responses to clients.

A client may accept incorrect configuration, including a malicious gateway or DNS server.

This can enable traffic interception or redirection.

## 21.4 DHCP Snooping

DHCP snooping is a security feature available on many managed switches.

It distinguishes trusted and untrusted switch ports.

Example:

Port 1: Connected to authorized DHCP server or uplink — trusted.

Port 2: Connected to ordinary employee laptop — untrusted.

The switch can block unauthorized DHCP server responses arriving on untrusted ports.

---

# 22. DHCP LIMITATIONS

Although DHCP simplifies network administration, it has limitations.

## 22.1 Requires DHCP Server Availability

If no reachable DHCP server is available, a new client may fail to obtain valid configuration.

## 22.2 Depends on Correct Configuration

Incorrect subnet masks, gateways or DNS settings can affect connectivity.

## 22.3 IP Address Conflicts Can Still Occur

Incorrect static addressing, duplicated reservations or rogue DHCP servers can cause conflicts.

## 22.4 DHCP Is Not an Authentication Protocol

Receiving an IP address does not prove that a device or user is authorized to access the network.

Additional authentication and access-control systems are needed.

## 22.5 Broadcast Traffic

Initial DHCPv4 discovery uses broadcasts.

This can create additional broadcast traffic, particularly in poorly designed or very large networks.

## 22.6 Lease Expiration

If a client cannot renew its lease before expiry, it must stop using the expired address.

This can interrupt network connectivity.

## 22.7 DHCP Does Not Provide Internet Access by Itself

DHCP only provides configuration.

Internet connectivity additionally requires:
- Working physical or wireless connectivity
- Correct routing
- Functional DNS, when using domain names
- Appropriate firewall and NAT configuration, where needed
- An available upstream connection

---

# 23. DHCP TROUBLESHOOTING

Network administrators frequently encounter DHCP-related issues.

## 23.1 Client Cannot Obtain an IP Address

Possible causes:
- DHCP server is down.
- DHCP scope is exhausted.
- DHCP relay is incorrectly configured.
- DHCP traffic is blocked by a firewall.
- Network cable or Wi-Fi connection is faulty.

Solution:
1. Check network connectivity.
2. Verify the DHCP server status.
3. Check available addresses in the scope.
4. Verify relay configuration.
5. Inspect DHCP messages using Wireshark.

## 23.2 APIPA Address

APIPA stands for Automatic Private IP Addressing.

In Windows, if a DHCP client cannot obtain an IPv4 address, it may self-assign an address in:

169.254.0.0/16

Example:

169.254.10.25

This is a link-local IPv4 address.

It generally allows communication with other appropriately configured devices on the same local link, but it does not normally provide access to other networks through a default gateway.

**Important:** APIPA does not mean DHCP assigned that address. The operating system assigned it automatically.

## 23.3 Duplicate IP Address

Possible causes:
- Manually configured IP overlaps with the DHCP pool.
- Duplicate reservations.
- Multiple DHCP servers with conflicting configuration.

Solution:
- Check the DHCP lease database.
- Inspect static IP configurations.
- Verify exclusions and reservations.
- Investigate unauthorized DHCP servers.

## 23.4 Incorrect Default Gateway

Symptoms:
- Local network communication works.
- External network communication fails.

Possible cause:
The DHCP server is providing the wrong router option.

Solution:
Verify DHCP option 3.

## 23.5 Incorrect DNS Configuration

Symptoms:
- Internet connectivity by IP address works.
- Domain names fail to resolve.

Possible cause:
The DHCP server is providing an incorrect DNS server.

Solution:
Verify DHCP option 6.

## 23.6 Useful Windows commands

Display current IP configuration:

    ipconfig /all

Release DHCP configuration:

    ipconfig /release

Request a new DHCP configuration:

    ipconfig /renew

Display DNS cache:

    ipconfig /displaydns

## 23.7 Useful Linux commands

Display IP addresses:

    ip addr

Display routes:

    ip route

Display DHCP-related network information:

    nmcli device show

The exact command for renewing a lease depends on the network manager and DHCP client installed.

## 23.8 Wireshark analysis

A network administrator can inspect DHCP packets in Wireshark.

Useful display filter:

    dhcp

Depending on the Wireshark version and protocol dissector, the older filter may also be available:

    bootp

Important messages to identify:

- Discover
- Offer
- Request
- ACK
- NAK
- Release

A packet capture can help determine which stage of DORA is failing.

---

# 24. IMPORTANT NETWORKING TERMS

| Keyword | Definition |
|---|---|
| DHCP | Protocol that distributes IP configuration |
| DHCP Client | Device requesting configuration |
| DHCP Server | System providing configuration |
| DHCP Scope | Configured address range and options for a subnet |
| DHCP Pool | Addresses available for allocation |
| Lease | Period for which an IP address can be used |
| DORA | Discover, Offer, Request, Acknowledgment |
| Broadcast | Message delivered to all devices in a broadcast domain |
| Unicast | Message sent to a specific destination |
| Relay Agent | Forwards DHCP messages between different networks |
| Reservation | Maps a client identifier to a particular address |
| Exclusion | Prevents dynamic allocation of selected addresses |
| APIPA | Automatic IPv4 link-local addressing |
| T1 | Lease renewal timer |
| T2 | Lease rebinding timer |
| DHCP Snooping | Switch security mechanism for controlling DHCP traffic |
| GIADDR | DHCPv4 relay agent address field |
| XID | DHCP transaction identifier |
| DHCPOFFER | Proposed configuration from server |
| DHCPACK | Server confirmation of configuration |
| DHCPNAK | Negative acknowledgment |
| SLAAC | IPv6 Stateless Address Autoconfiguration |
| Prefix Delegation | Mechanism for assigning an IPv6 prefix to a requesting router |

---

# 25. DHCP VS DNS VS BOOTP VS STATIC IP

These concepts are related but perform different functions.

## 25.1 DHCP vs DNS

| DHCP | DNS |
|---|---|
| Provides IP configuration | Resolves names into IP addresses |
| Assigns or manages addresses | Provides name-resolution information |
| Uses UDP 67 and 68 for DHCPv4 | Usually uses UDP/TCP 53 |
| Example: Assigns 192.168.1.50 | Example: Resolves example.com |

### How they work together

1. A laptop joins Wi-Fi.
2. DHCP assigns the laptop an IP address.
3. DHCP provides the DNS server address.
4. The user opens a website.
5. The laptop sends a DNS query.
6. DNS returns the destination IP address.
7. The laptop communicates with the destination.

## 25.2 DHCP vs BOOTP

BOOTP stands for Bootstrap Protocol.

It was developed to provide configuration information to devices during network bootstrapping.

DHCP builds upon BOOTP and adds dynamic address allocation, reusable leases and additional configuration capabilities.

| BOOTP | DHCP |
|---|---|
| Older protocol | More flexible successor |
| Commonly uses predefined mappings | Supports dynamic allocation |
| No DHCP-style lease lifecycle | Supports leases |
| Used in older network boot environments | Widely used for modern network configuration |

## 25.3 DHCP vs Static IP

| DHCP | Static IP |
|---|---|
| Configuration is automatically provided | Configuration is manually or otherwise explicitly configured |
| Easier for large networks | Useful for devices needing fixed addresses |
| Supports dynamic lease management | Does not inherently use DHCP leases |
| Common for client devices | Common for certain servers and infrastructure |

---

# 26. SUMMARY AND REVISION POINTS

## 26.1 DHCP in one paragraph

DHCP is a client-server protocol used to automatically provide IP configuration to network devices. It can assign IPv4 addresses, subnet masks, gateways, DNS server information and other parameters. DHCPv4 commonly uses the DORA process: Discover, Offer, Request and Acknowledgment. It uses UDP ports 67 and 68. IP addresses are commonly allocated through leases, which can be renewed using T1 and T2 timers. DHCP relay agents allow centralized servers to provide configuration across different networks.

## 26.2 Important facts to remember

1. DHCP stands for Dynamic Host Configuration Protocol.
2. DHCPv4 is specified primarily in RFC 2131.
3. DHCP options are specified in RFC 2132.
4. DHCP uses a client-server architecture.
5. DHCPv4 uses UDP.
6. DHCPv4 server port is 67.
7. DHCPv4 client port is 68.
8. DORA stands for Discover, Offer, Request and Acknowledgment.
9. DHCP can provide an IP address, subnet mask, gateway and DNS server.
10. A lease defines how long a client can use an assigned address.
11. T1 is normally 50% of the lease duration.
12. T2 is normally 87.5% of the lease duration.
13. A relay agent forwards DHCP messages between different networks.
14. DHCP snooping helps protect networks against rogue DHCP servers.
15. DHCPv6 uses UDP ports 546 and 547.
16. DHCPv6 uses Solicit, Advertise, Request and Reply for its common four-message allocation exchange.
17. SLAAC is a separate IPv6 address autoconfiguration mechanism.
18. DHCP does not itself provide internet connectivity.

## 26.3 Final conceptual flow

       DEVICE JOINS NETWORK
                |
                v
       DOES IT HAVE CONFIGURATION?
                |
           No   |
                v
        DHCP DISCOVER
                |
                v
          DHCP OFFER
                |
                v
         DHCP REQUEST
                |
                v
           DHCP ACK
                |
                v
       DEVICE CONFIGURES IP
                |
                v
       NETWORK COMMUNICATION
                |
                v
         LEASE RENEWAL
                |
          ---------------
          |             |
       Success        Failure
          |             |
       Continue      Rebinding
       using IP          |
                         v
                   Lease expires
                   if unsuccessful

---

# 27. TECHNICAL REFERENCES AND FURTHER READING

The following are primary standards and official technical references.

1. RFC 2131 – Dynamic Host Configuration Protocol (DHCP)
   https://www.rfc-editor.org/rfc/rfc2131

   Main reference for DHCPv4 architecture, message exchanges, leases, renewal and relay agents.

2. RFC 2132 – DHCP Options and BOOTP Vendor Extensions
   https://www.rfc-editor.org/rfc/rfc2132

   Defines DHCP configuration options, including subnet mask, router, DNS and lease information.

3. RFC 8415 – Dynamic Host Configuration Protocol for IPv6 (DHCPv6)
   https://www.rfc-editor.org/rfc/rfc8415

   Detailed reference for DHCPv6 messages, address allocation, renewal and prefix delegation.

4. RFC 9915 – Updated DHCPv6 Standard
   https://www.rfc-editor.org/rfc/rfc9915

   The updated DHCPv6 specification, published in 2026, supersedes RFC 8415.

5. RFC 8357 – DHCP Relay Source Port
   https://www.rfc-editor.org/rfc/rfc8357

   Describes an extension related to DHCP relay source ports.

6. IANA – Service Name and Transport Protocol Port Number Registry
   https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml

   Official registry for registered service and transport ports.

7. RFC 4862 – IPv6 Stateless Address Autoconfiguration
   https://www.rfc-editor.org/rfc/rfc4862

   Explains SLAAC and IPv6 address autoconfiguration.

8. RFC 4030 – Secure DHCPv6
   https://www.rfc-editor.org/rfc/rfc4030

   Historical technical specification concerning DHCPv6 authentication and authorization mechanisms.

**Study recommendation:** Read RFC 2131 first for DHCPv4 fundamentals, RFC 2132 for options, and RFC 8415/RFC 9915 when moving to IPv6. The standards contain implementation details beyond the scope of these introductory study notes.