# SUBNETTING IN COMPUTER NETWORKS
## Comprehensive Academic Study Notes

---

# TABLE OF CONTENTS

1. Introduction to IP Addressing
2. Fundamentals of IPv4 Address Structure
3. Understanding Network ID and Host ID
4. What is Subnetting?
5. Why Subnetting is Required
6. Working Mechanism of Subnetting
7. Subnet Masks and Their Function
8. IPv4 Address Classes and Their Ranges
9. Classful Addressing and Classless Addressing
10. CIDR (Classless Inter-Domain Routing)
11. CIDR Notation vs. Subnet Mask
12. Mathematical Principles of Subnetting
13. Subnetting Formulas and Calculations
14. Step-by-Step Subnetting Examples
15. VLSM (Variable Length Subnet Masking)
16. FLSM (Fixed Length Subnet Masking)
17. Public and Private IP Address Ranges
18. Network Address, Broadcast Address and Usable Host Range
19. Subnetting at the Binary Level
20. Subnetting and Routing Mechanism
21. Subnetting in Real-World Networks
22. Advantages and Disadvantages of Subnetting
23. Limitations and Technical Considerations
24. Standards and Protocols Related to Subnetting
25. Difference Between Subnetting, Supernetting and VLAN
26. Common Subnetting Mistakes
27. Important Examination Questions
28. Conclusion

---

# 1. INTRODUCTION TO IP ADDRESSING

IP (Internet Protocol) addressing is a fundamental component of computer networking. It provides a logical addressing mechanism through which devices connected to a network can identify and communicate with one another.

Every device participating in an IPv4 network requires an IP address to communicate over that network. Examples of such devices include computers, servers, routers, printers, smartphones and network switches with management interfaces.

An IPv4 address is a 32-bit logical address represented in dotted-decimal notation.

Example:

192.168.1.10

This address consists of four octets, each containing 8 bits.

Binary representation:

11000000.10101000.00000001.00001010

Since each octet contains 8 bits, the total length is:

8 × 4 = 32 bits.

An IP address is logically divided into two major components:

- Network portion: Identifies the network to which a device belongs.
- Host portion: Identifies an individual device within that network.

This division is important because routers use network information to determine where packets should be forwarded.

For example, consider two computers:

Computer A: 192.168.1.10/24
Computer B: 192.168.1.20/24

Both devices belong to the same IP network, 192.168.1.0/24. Therefore, they can communicate directly at the local network level without requiring a router for communication between them, assuming they have appropriate connectivity and configuration.

# 2. FUNDAMENTALS OF IPv4 ADDRESS STRUCTURE

IPv4 addresses use a binary numbering system. Although humans generally work with decimal numbers, computers process IP addresses in binary form.

Each bit in an IPv4 address represents a power of 2.

For an 8-bit octet, the positional values are:

128, 64, 32, 16, 8, 4, 2, 1

For example:

Binary: 11000000

Calculation:

128 + 64 = 192

Therefore:

11000000 = 192

An IPv4 address contains four such octets.

Example:

192.168.10.25

| Octet | Decimal | Binary |
|---|---:|---|
| 1 | 192 | 11000000 |
| 2 | 168 | 10101000 |
| 3 | 10 | 00001010 |
| 4 | 25 | 00011001 |

The total address space of IPv4 is:

2³² = 4,294,967,296 possible addresses.

However, not all these addresses are available for ordinary host assignment because certain ranges are reserved for specific purposes, including private addressing, multicast, loopback and other special uses.

# 3. UNDERSTANDING NETWORK ID AND HOST ID

An IPv4 address contains network and host information. The division between these two portions is determined by the subnet mask or prefix length.

Consider:

IP Address: 192.168.1.25
Subnet Mask: 255.255.255.0

The corresponding prefix is /24.

This means:

- First 24 bits represent the network portion.
- Remaining 8 bits represent the host portion.

Network ID: 192.168.1.0
Host ID: 25 (in the last octet)

The network ID identifies the network, whereas the host portion distinguishes devices within that network.

For example:

192.168.1.10
192.168.1.20
192.168.1.30

All three addresses belong to the same /24 network.

However, if another device has the address 192.168.2.10/24, it belongs to a different network.

**Importance:** Routers examine the destination IP address and compare it against their routing tables to decide the appropriate forwarding path. Consequently, the network portion plays a central role in inter-network communication.

# 4. WHAT IS SUBNETTING?

Subnetting is the process of dividing a larger IP network into multiple smaller logical networks called subnets.

It is performed by borrowing bits from the host portion of an IP address and allocating those bits to the network portion.

Each resulting subnet has its own network address, broadcast address and usable host address range.

For example, consider the network:

192.168.1.0/24

A /24 network contains 256 total addresses, of which 254 are normally usable for host assignment.

If this network is divided into four equal subnets, two additional bits are borrowed from the host portion.

Original prefix: /24
New prefix: /26

The four resulting subnets are:

1. 192.168.1.0/26
2. 192.168.1.64/26
3. 192.168.1.128/26
4. 192.168.1.192/26

Each subnet contains 64 total addresses and normally provides 62 usable host addresses.

This demonstrates the basic principle of subnetting: a single large network is divided into smaller networks by increasing the number of network bits.

**Practical use:** An educational institution may have separate networks for administration, computer laboratories, faculty members and students. Instead of placing every device in one large network, subnetting allows the institution to organize its IP addressing structure.

# 5. WHY SUBNETTING IS REQUIRED

In early networking environments, assigning a large number of devices to a single network could create unnecessary broadcast traffic and make network administration difficult.

Subnetting addresses these problems by creating smaller logical network segments.

For instance, imagine an organization with 200 computers distributed across four departments.

Without subnetting, all computers might operate within one large IP network.

With subnetting, the organization can allocate separate IP networks to different departments.

This provides several operational benefits:

**Broadcast management:** IPv4 broadcasts are generally restricted to their local subnet. Dividing a network into smaller subnets reduces the number of devices receiving each subnet's broadcast traffic.

**Improved organization:** Different departments can receive separate IP ranges, making network administration and troubleshooting easier.

**Address utilization:** Subnetting allows administrators to allocate address space according to actual requirements rather than assigning unnecessarily large networks.

**Security architecture:** Different subnets can be controlled through routers, access control lists and firewalls. However, subnetting alone does not provide security; appropriate filtering policies are necessary.

**Routing efficiency:** A properly designed addressing hierarchy can support route aggregation and more organized routing tables.

# 6. WORKING MECHANISM OF SUBNETTING

The fundamental mechanism of subnetting involves borrowing host bits and converting them into network bits.

Consider the following network:

192.168.10.0/24

Its original subnet mask is:

255.255.255.0

Binary representation:

11111111.11111111.11111111.00000000

The first 24 bits are network bits, and the remaining 8 bits are host bits.

Suppose an administrator wants to create four smaller networks.

The number of borrowed bits is determined by:

2ⁿ ≥ Number of required subnets

For four subnets:

2² = 4

Therefore, two host bits must be borrowed.

The new prefix becomes:

24 + 2 = /26

New subnet mask:

255.255.255.192

Binary representation:

11111111.11111111.11111111.11000000

Now, the number of remaining host bits is:

32 - 26 = 6

The total addresses per subnet are:

2⁶ = 64

Normally usable host addresses:

64 - 2 = 62

The resulting subnet structure is:

| Subnet | Network Address | Usable Host Range | Broadcast |
|---|---|---|---|
| 1 | 192.168.10.0 | .1 – .62 | .63 |
| 2 | 192.168.10.64 | .65 – .126 | .127 |
| 3 | 192.168.10.128 | .129 – .190 | .191 |
| 4 | 192.168.10.192 | .193 – .254 | .255 |

The subtraction of two addresses applies to ordinary IPv4 subnets with at least two host bits: one address identifies the subnet itself, and the other is its directed broadcast address.

# 7. SUBNET MASKS AND THEIR FUNCTION

A subnet mask is a 32-bit value used to identify which bits of an IPv4 address represent the network portion and which bits represent the host portion.

In a conventional IPv4 subnet mask:

- Network bits are represented by binary 1.
- Host bits are represented by binary 0.

Example:

255.255.255.0

Binary:

11111111.11111111.11111111.00000000

This mask represents /24.

A device uses the subnet mask to determine whether a destination IPv4 address belongs to its local subnet.

The network address is calculated using a bitwise AND operation between the IP address and the subnet mask.

Example:

IP address: 192.168.1.25
Subnet mask: 255.255.255.0

Binary operation:

11000000.10101000.00000001.00011001
11111111.11111111.11111111.00000000
------------------------------------------------
11000000.10101000.00000001.00000000

Result:

192.168.1.0

Therefore, the network address is 192.168.1.0.

**Advantages:** Subnet masks provide a standardized method of identifying network boundaries, support local-versus-remote destination decisions and enable flexible network division.

**Limitations:** A subnet mask does not itself control traffic, provide encryption or prevent unauthorized communication. It only defines the address boundary. Routers, firewalls and other security mechanisms perform traffic control.

# 8. IPv4 ADDRESS CLASSES AND THEIR RANGES

Historically, IPv4 addressing used a classful addressing system. Addresses were divided into five classes: A, B, C, D and E.

Each class had a predefined network and host boundary.

| Class | First Octet Range | Default Mask | Original Purpose |
|---|---|---|---|
| A | 1–126 | 255.0.0.0 (/8) | Large networks |
| B | 128–191 | 255.255.0.0 (/16) | Medium-sized networks |
| C | 192–223 | 255.255.255.0 (/24) | Smaller networks |
| D | 224–239 | Not applicable | Multicast |
| E | 240–255 | Not applicable | Reserved/experimental |

Important details:

- 0.0.0.0 is reserved for special purposes.
- 127.0.0.0/8 is reserved for loopback.
- Class A usable unicast space traditionally begins at 1.0.0.0.
- Class D is used for multicast addressing.
- Class E is reserved and is not ordinary unicast host space.

**Example:**

A Class C address:

192.168.1.10

Historically, its default subnet mask was:

255.255.255.0

However, modern networks do not depend on fixed address classes. CIDR-based addressing allows network boundaries to be determined by explicit prefix lengths.

**Limitation of classful addressing:** Fixed network boundaries frequently resulted in inefficient address allocation. For example, an organization requiring 500 addresses could not be accommodated by a single traditional Class C network, which offered only 254 usable host addresses.

This limitation was one of the reasons for adopting classless addressing.

# 9. CLASSFUL ADDRESSING AND CLASSLESS ADDRESSING

Classful addressing is the older method of IPv4 allocation in which the network and host portions were determined by the address class.

For example:

Class A = /8
Class B = /16
Class C = /24

Classless addressing does not depend on these predefined boundaries. Instead, the prefix length explicitly specifies the number of network bits.

Example:

192.168.1.0/26

Here, /26 determines the network portion regardless of the historical Class C classification of the address.

Classless addressing provides more flexibility because an organization can allocate address blocks according to actual network requirements.

| Feature | Classful Addressing | Classless Addressing |
|---|---|---|
| Network boundary | Fixed by class | Defined by prefix |
| Flexibility | Limited | High |
| Address utilization | Less efficient | More efficient |
| Subnet masks | Historically default masks | Variable masks |
| Modern relevance | Mostly historical | Standard practice |

# 10. CIDR (CLASSLESS INTER-DOMAIN ROUTING)

CIDR stands for Classless Inter-Domain Routing.

It was introduced to overcome the limitations of classful IPv4 addressing and improve the allocation and routing of IP address blocks.

CIDR represents an IP network using an address followed by a slash and a prefix length.

Example:

192.168.1.0/24

Here:

- 192.168.1.0 is the network address.
- /24 indicates that the first 24 bits represent the network portion.
- The remaining 8 bits represent the host portion.

CIDR supports networks of different sizes rather than restricting administrators to Class A, B or C boundaries.

For example:

192.168.1.0/25
192.168.1.128/25

A /24 network can be divided into two /25 networks.

Each /25 subnet contains:

2⁷ = 128 total addresses.

Normally usable addresses:

128 - 2 = 126.

CIDR is also important in Internet routing because it allows route aggregation, also known as supernetting.

For example, multiple contiguous networks may be represented by a single summarized route when their address boundaries align appropriately.

This reduces the number of routing table entries and supports scalable Internet routing.

# 11. CIDR NOTATION VS. SUBNET MASK

CIDR notation and subnet masks represent the same network boundary in two different formats.

Consider:

192.168.1.0/24

Its equivalent subnet mask is:

255.255.255.0

The /24 indicates 24 consecutive network bits, while the subnet mask expresses those bits in dotted-decimal form.

| CIDR Prefix | Subnet Mask | Total Addresses |
|---|---|---:|
| /8 | 255.0.0.0 | 16,777,216 |
| /16 | 255.255.0.0 | 65,536 |
| /20 | 255.255.240.0 | 4,096 |
| /24 | 255.255.255.0 | 256 |
| /25 | 255.255.255.128 | 128 |
| /26 | 255.255.255.192 | 64 |
| /27 | 255.255.255.224 | 32 |
| /28 | 255.255.255.240 | 16 |
| /29 | 255.255.255.248 | 8 |
| /30 | 255.255.255.252 | 4 |
| /31 | 255.255.255.254 | 2 |
| /32 | 255.255.255.255 | 1 |

An important distinction is that CIDR is an addressing and routing methodology, whereas a subnet mask is the traditional dotted-decimal representation of an IPv4 prefix.

A /31 prefix is useful for point-to-point links under RFC 3021, where both addresses can be assigned to the two endpoints. A /32 identifies a single address or host route and is not an ordinary multi-host subnet.

# 12. MATHEMATICAL PRINCIPLES OF SUBNETTING

Subnetting is based on binary arithmetic and powers of two.

The total number of available IPv4 addresses depends on the number of host bits.

For example:

If 8 bits are available for hosts:

2⁸ = 256 total addresses.

If 6 bits are available:

2⁶ = 64 total addresses.

If 4 bits are available:

2⁴ = 16 total addresses.

When creating ordinary IPv4 subnets, two addresses are generally reserved:

1. Network address.
2. Broadcast address.

Therefore:

Usable hosts = 2ʰ - 2

Where h represents the number of host bits.

Similarly, the number of subnets created by borrowing bits is:

Number of subnets = 2ⁿ

Where n represents the number of borrowed bits.

Example:

An organization has a /24 network and wants to create eight equal subnets.

Since:

2³ = 8

Three bits must be borrowed.

New prefix:

24 + 3 = /27

Remaining host bits:

32 - 27 = 5

Total addresses per subnet:

2⁵ = 32

Usable hosts:

32 - 2 = 30

Therefore, the /24 network can be divided into eight /27 subnets, each supporting 30 normally usable host addresses.

# 13. SUBNETTING FORMULAS AND CALCULATIONS

The following formulas are commonly used in subnetting calculations.

**1. Number of subnets**

2ⁿ

n = number of borrowed bits.

**2. Number of host addresses**

2ʰ

h = number of remaining host bits.

**3. Usable hosts per ordinary subnet**

2ʰ - 2

**4. New prefix length**

Original prefix + borrowed bits.

**5. Block size**

256 - subnet mask value in the interesting octet.

The interesting octet is the octet in which the subnet mask is neither 255 nor 0.

Example:

Subnet mask: 255.255.255.192

Interesting octet: Fourth octet.

Block size:

256 - 192 = 64

Therefore, the network addresses increase in intervals of 64:

0, 64, 128, 192.

This is a useful shortcut for determining subnet boundaries without converting the entire address into binary.

# 14. STEP-BY-STEP SUBNETTING EXAMPLES

## Example 1: Divide a /24 network into four equal subnets

Given:

Network: 192.168.1.0/24
Required subnets: 4

Step 1: Calculate borrowed bits.

2² = 4

Borrowed bits = 2.

Step 2: Calculate the new prefix.

24 + 2 = /26.

Step 3: Determine the subnet mask.

255.255.255.192.

Step 4: Calculate block size.

256 - 192 = 64.

Step 5: Identify subnet boundaries.

0, 64, 128, 192.

Final result:

| Subnet | Network | First Host | Last Host | Broadcast |
|---|---|---|---|---|
| 1 | 192.168.1.0 | .1 | .62 | .63 |
| 2 | 192.168.1.64 | .65 | .126 | .127 |
| 3 | 192.168.1.128 | .129 | .190 | .191 |
| 4 | 192.168.1.192 | .193 | .254 | .255 |

## Example 2: Find the network and broadcast address

Given:

IP address: 192.168.10.75/26

Step 1: Convert the prefix into a subnet mask.

255.255.255.192.

Step 2: Calculate block size.

256 - 192 = 64.

Step 3: Identify subnet ranges.

0–63
64–127
128–191
192–255

Step 4: Locate the given host address.

75 belongs to the range 64–127.

Therefore:

Network address: 192.168.10.64

First usable host: 192.168.10.65

Last usable host: 192.168.10.126

Broadcast address: 192.168.10.127

## Example 3: Calculate the number of hosts

Given:

Network: 172.16.0.0/20

Step 1: Determine host bits.

32 - 20 = 12.

Step 2: Calculate total addresses.

2¹² = 4096.

Step 3: Calculate usable addresses.

4096 - 2 = 4094.

Therefore, the network supports 4094 normally usable IPv4 host addresses.

# 15. VLSM (VARIABLE LENGTH SUBNET MASKING)

VLSM is a subnetting technique in which different subnetworks are assigned different subnet masks according to their individual host requirements.

Unlike traditional fixed-length subnetting, VLSM allows an administrator to divide an address block into subnets of unequal sizes.

Consider an organization with the following departments:

- Administration: 100 hosts.
- Computer Laboratory: 50 hosts.
- Faculty Department: 25 hosts.
- Router point-to-point connection: 2 endpoints.

Assume the organization has:

192.168.10.0/24

A suitable allocation is:

| Department | Required Hosts | Allocated Subnet | Usable Hosts |
|---|---:|---|---:|
| Administration | 100 | /25 | 126 |
| Computer Lab | 50 | /26 | 62 |
| Faculty | 25 | /27 | 30 |
| Point-to-point link | 2 | /31 | 2 |

One possible allocation is:

Administration: 192.168.10.0/25

Computer Lab: 192.168.10.128/26

Faculty: 192.168.10.192/27

Point-to-point link: 192.168.10.224/31

The remaining addresses can be reserved for future expansion.

VLSM is particularly useful in large enterprise networks where departments have different numbers of devices.

**Advantages:** It reduces address wastage, supports flexible allocation and makes better use of limited IPv4 address space.

**Disadvantages:** It requires careful planning and accurate calculations. Incorrect subnet allocation may cause overlapping address ranges and routing problems.

**Limitation:** All allocated subnet blocks must follow valid binary boundaries and must not overlap. Routing infrastructure must also support the corresponding classless prefixes.

# 16. FLSM (FIXED LENGTH SUBNET MASKING)

FLSM is a subnetting technique in which all resulting subnets use the same subnet mask.

For example:

192.168.1.0/24 is divided into four /26 networks.

Every subnet contains:

64 total addresses and 62 normally usable host addresses.

FLSM is relatively straightforward to design and administer because every subnet has the same size.

However, it may waste IP addresses when different departments have significantly different host requirements.

For example, assigning 62 usable addresses to a department that requires only 10 devices results in unused address capacity.

VLSM is therefore generally more efficient for networks with varying host requirements, while FLSM can be useful in simpler environments with uniform subnet sizes.

# 17. PUBLIC AND PRIVATE IP ADDRESS RANGES

IPv4 addresses are broadly categorized into public and private address spaces.

Public IP addresses are globally routable on the Internet, subject to routing policies and other network conditions.

Private IP addresses are reserved for internal networks and are not globally routed across the public Internet.

RFC 1918 defines three major private IPv4 address ranges:

| Private Class | Address Range | CIDR |
|---|---|---|
| Class A private block | 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| Class B private block | 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| Class C private block | 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

The terms Class A, B and C in this table describe historical address classes; modern private allocation is based on CIDR.

Example:

A home router may assign the following addresses:

Laptop: 192.168.1.10
Mobile: 192.168.1.11
Smart TV: 192.168.1.12

These are private addresses.

The router commonly uses Network Address Translation (NAT) to allow devices using private addresses to communicate with external Internet services through a public-facing address.

NAT is not the same as subnetting. Subnetting divides address space into networks, whereas NAT translates addresses between addressing domains.

# 18. NETWORK ADDRESS, BROADCAST ADDRESS AND USABLE HOST RANGE

Every conventional IPv4 subnet has specific address boundaries.

Consider:

192.168.1.0/24

Network address:

192.168.1.0

It identifies the subnet itself and is not normally assigned to an ordinary host.

Broadcast address:

192.168.1.255

It represents the directed broadcast destination for that subnet.

Usable host range:

192.168.1.1 – 192.168.1.254

These addresses can normally be assigned to network devices.

Another example:

192.168.1.64/26

Network address: 192.168.1.64

Broadcast address: 192.168.1.127

Usable host range: 192.168.1.65 – 192.168.1.126

An important exception concerns /31 point-to-point networks, which use both addresses as endpoint addresses under RFC 3021 rather than reserving network and broadcast addresses in the usual way.

# 19. SUBNETTING AT THE BINARY LEVEL

Binary-level subnetting explains why subnet boundaries occur at particular numerical intervals.

Consider:

192.168.1.0/26

The final octet of the subnet mask is:

192

Binary representation:

11000000

This means:

- First two bits of the fourth octet are network bits.
- Remaining six bits are host bits.

The possible combinations of the two borrowed bits are:

00
01
10
11

These combinations produce four subnets.

| Borrowed Bits | Decimal Subnet Boundary |
|---|---:|
| 00 | 0 |
| 01 | 64 |
| 10 | 128 |
| 11 | 192 |

The six host bits generate 64 possible addresses within each subnet.

This is the mathematical foundation behind the block-size method.

Understanding binary subnetting is particularly important when working with unusual prefixes such as /19, /21, /23 or /27, where subnet boundaries may occur within an octet rather than at the traditional octet boundaries.

# 20. SUBNETTING AND ROUTING MECHANISM

Subnetting and routing are closely connected concepts.

Subnetting defines logical network boundaries, while routing determines how packets travel between different networks.

Suppose two devices have the following configurations:

Computer A:
IP: 192.168.1.10/24

Computer B:
IP: 192.168.2.20/24

These devices belong to different subnets.

When Computer A wants to communicate with Computer B, it compares the destination IP address with its own network information.

Since the destination belongs to another subnet, Computer A forwards the packet to its configured default gateway.

The router then examines its routing table to identify the appropriate outgoing interface or next hop.

A simplified communication process is:

1. The sender generates an IP packet.
2. The sender determines whether the destination is local or remote.
3. If the destination is remote, the packet is sent to the default gateway.
4. The router examines the destination IP address.
5. The router selects a route using the longest-prefix-match principle.
6. The packet is forwarded towards the destination network.

Subnetting alone does not guarantee communication between different subnets. A router or Layer 3 switch must provide the required routing, and appropriate routing and security configurations must be present.

# 21. SUBNETTING IN REAL-WORLD NETWORKS

Subnetting is widely implemented in different networking environments.

**1. Educational institutions**

Universities often create separate subnets for computer laboratories, faculty offices, administrative departments and student networks.

This improves network organization and allows different access policies to be implemented.

**2. Corporate networks**

Organizations use separate subnets for departments, servers, employee devices, guest Wi-Fi and management systems.

This allows administrators to apply different routing and firewall rules.

**3. Data centres**

Data centres use structured IP addressing to organize servers, storage systems, management interfaces and network infrastructure.

VLSM and CIDR help optimize address allocation.

**4. Internet Service Providers**

ISPs use CIDR-based address allocation and route aggregation to manage large networks efficiently.

**5. Home networks**

A typical home router creates a private IPv4 subnet such as 192.168.1.0/24 and assigns addresses to connected devices through DHCP.

**6. Cloud computing**

Cloud platforms use virtual networks and subnetworks to organize virtual machines, application services, databases and other cloud resources.

Subnetting in these environments helps structure network connectivity and control traffic flows.

# 22. ADVANTAGES AND DISADVANTAGES OF SUBNETTING

Subnetting provides several benefits, but its implementation also introduces certain administrative and technical challenges.

**Advantages:**

- Reduces the size of individual broadcast domains.
- Improves network organization and address management.
- Allows IP address space to be allocated according to departmental requirements.
- Supports network segmentation.
- Makes troubleshooting easier by separating network sections.
- Supports structured routing and hierarchical addressing.
- Can improve security when combined with access control lists and firewall policies.
- Enables more efficient utilization of IPv4 address space through VLSM.

**Disadvantages:**

- Requires proper planning and subnet calculations.
- Introduces additional routing requirements.
- Incorrect subnet masks can cause communication failures.
- Excessive subnetting may increase administrative complexity.
- Network communication between subnets requires Layer 3 routing.
- Misconfigured routes or firewall policies may prevent legitimate communication.

The overall effectiveness of subnetting depends on proper network design rather than simply increasing the number of subnets.

# 23. LIMITATIONS AND TECHNICAL CONSIDERATIONS

Although subnetting is an essential networking technique, it does not solve every networking problem.

First, subnetting does not automatically provide security. Devices belonging to separate subnets may still communicate if routing and firewall policies permit it.

Second, creating additional subnets introduces the need for routing configuration. Incorrect routing tables can result in unreachable networks or inefficient traffic paths.

Third, IPv4 address space is limited to 32 bits. Even though subnetting and CIDR improve address allocation, they cannot increase the total IPv4 address space.

Fourth, overly small subnets may create address shortages. For example, a /28 subnet provides only 14 normally usable host addresses, which may be insufficient for a growing department.

Fifth, excessive network segmentation may increase configuration and troubleshooting complexity.

Finally, subnetting cannot independently control bandwidth, eliminate network congestion or prevent malicious traffic. These requirements involve additional networking technologies and security mechanisms.

# 24. STANDARDS AND PROTOCOLS RELATED TO SUBNETTING

Subnetting and IPv4 addressing are based on standards published primarily through the Internet Engineering Task Force (IETF).

Important standards include:

**1. RFC 791 – Internet Protocol**

Defines the original IPv4 protocol and its packet addressing structure.

**2. RFC 950 – Internet Standard Subnetting Procedure**

Describes the historical subnetting procedure for IPv4 networks.

**3. RFC 1519 – Classless Inter-Domain Routing (CIDR)**

Introduced CIDR to improve address allocation and routing efficiency. It was later obsoleted by RFC 4632.

**4. RFC 4632 – Classless Inter-domain Routing (CIDR): The Internet Address Assignment and Aggregation Plan**

Provides guidance on classless addressing, address allocation and route aggregation.

**5. RFC 1918 – Address Allocation for Private Internets**

Defines private IPv4 address ranges used in internal networks.

**6. RFC 3021 – Using 31-Bit Prefixes on IPv4 Point-to-Point Links**

Allows the use of /31 prefixes on point-to-point links.

**7. RFC 1812 – Requirements for IP Version 4 Routers**

Defines requirements for IPv4 routers, including routing and forwarding behaviour.

These standards form the technical foundation for modern IPv4 addressing and subnetting practices.

# 25. DIFFERENCE BETWEEN SUBNETTING, SUPERNETTING AND VLAN

These three concepts are related to network organization but perform different functions.

**Subnetting**

Subnetting divides a larger IP network into smaller logical IP networks.

Example:

192.168.1.0/24 can be divided into four /26 subnets.

**Supernetting**

Supernetting combines multiple contiguous IP networks into a larger address block represented by a shorter prefix.

Example:

192.168.0.0/24
192.168.1.0/24
192.168.2.0/24
192.168.3.0/24

These four appropriately aligned networks can be summarized as:

192.168.0.0/22

This reduces the number of routing entries.

**VLAN (Virtual Local Area Network)**

A VLAN is a Layer 2 technology that logically separates devices into different broadcast domains on a switched network.

For example, a switch may have:

VLAN 10 – Administration
VLAN 20 – Faculty
VLAN 30 – Students

Each VLAN is commonly associated with a separate IP subnet, although VLANs and IP subnets are technically different concepts.

Inter-VLAN communication generally requires a Layer 3 device.

| Feature | Subnetting | Supernetting | VLAN |
|---|---|---|---|
| Main purpose | Divide networks | Combine network prefixes | Separate Layer 2 networks |
| Primary layer | Layer 3 | Layer 3 | Layer 2 |
| Addressing impact | Creates smaller prefixes | Creates larger summarized prefixes | Does not itself define an IP prefix |
| Common use | Network segmentation | Route aggregation | Switch-based segmentation |

# 26. COMMON SUBNETTING MISTAKES

The following mistakes are frequently observed during subnetting calculations and practical network configuration.

**1. Confusing network address with host address**

The network address identifies the subnet and should not normally be assigned to a device.

**2. Incorrectly calculating the block size**

The correct method is:

Block size = 256 - interesting subnet-mask octet.

**3. Forgetting the two reserved addresses**

For ordinary IPv4 subnets, usable host calculations generally subtract the network and broadcast addresses.

**4. Confusing CIDR prefix and subnet mask**

For example, /26 is equivalent to 255.255.255.192, not 255.255.255.0.

**5. Overlapping subnet ranges**

Assigning overlapping address blocks can cause routing and communication problems.

**6. Using the wrong default gateway**

The default gateway must be configured with an address belonging to the appropriate local subnet.

**7. Assuming that different subnets cannot communicate**

Different subnets can communicate through routers or Layer 3 switches when routing and security policies allow it.

**8. Treating VLAN and subnet as identical**

A VLAN operates at Layer 2, while an IP subnet is a Layer 3 addressing concept.






