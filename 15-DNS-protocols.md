# DOMAIN NAME SYSTEM (DNS) AND DNS PROTOCOL
## Comprehensive Networking Study Notes — Beginner to Advanced

**Subject:** Computer Networks / Internet Protocols  
**Topic:** Domain Name System (DNS)  
**Level:** Fundamentals → Intermediate → Advanced  
**Approach:** Conceptual explanations, protocol mechanisms, packet structure, real-world applications, examples, diagrams, troubleshooting and security.

---

# TABLE OF CONTENTS

## PART 1 — INTRODUCTION TO DNS
1. What is DNS?
2. Why was DNS introduced?
3. What problem does DNS solve?
4. DNS versus IP addresses
5. DNS versus a traditional telephone directory
6. DNS as a distributed database
7. DNS terminology and fundamental keywords

## PART 2 — DNS HIERARCHY AND DOMAIN STRUCTURE
8. What is the DNS namespace?
9. Understanding the DNS hierarchical tree
10. Root domain (.)
11. Root DNS servers — the 13 logical identities
12. Top-Level Domains (TLDs)
13. Types of TLDs
14. Second-Level Domains (SLDs)
15. Third-level domains and subdomains
16. Fully Qualified Domain Names (FQDNs)
17. Domain, hostname and URL differences
18. Real-world DNS hierarchy examples

## PART 3 — DNS ARCHITECTURE AND COMPONENTS
19. DNS architecture overview
20. Stub resolver
21. Recursive resolver
22. Forwarder
23. Root name server
24. TLD name server
25. Authoritative name server
26. Primary and secondary DNS servers
27. DNS zones and domains
28. Delegation and glue records
29. DNS caching

## PART 4 — HOW DNS WORKS: COMPLETE RESOLUTION PROCESS
30. What happens when a user enters a website address?
31. Step-by-step DNS resolution
32. Recursive queries
33. Iterative queries
34. DNS referrals
35. Recursive versus iterative resolution
36. Cache hits and cache misses
37. Positive and negative caching
38. Complete DNS resolution flowchart
39. Example: Resolving www.example.com
40. What happens after DNS resolution?

## PART 5 — DNS PROTOCOL AND MESSAGE STRUCTURE
41. What is the DNS protocol?
42. DNS communication model
43. DNS transport protocols
44. UDP port 53
45. TCP port 53
46. DNS message format
47. DNS header
48. DNS flags and their meanings
49. Question section
50. Answer section
51. Authority section
52. Additional section
53. DNS query and response example
54. DNS packet structure diagram
55. DNS message compression
56. EDNS(0)

## PART 6 — DNS RESOURCE RECORDS
57. What is a Resource Record (RR)?
58. A record
59. AAAA record
60. CNAME record
61. NS record
62. MX record
63. PTR record
64. SOA record
65. TXT record
66. SRV record
67. CAA record
68. DNSKEY, DS, RRSIG and NSEC records
69. HTTPS and SVCB records
70. Complete comparison of DNS records
71. Practical DNS zone-file example

## PART 7 — DNS CACHING AND PERFORMANCE
72. What is DNS caching?
73. Time To Live (TTL)
74. DNS cache locations
75. Cache expiration
76. DNS propagation
77. Negative caching
78. DNS load distribution
79. Round-robin DNS
80. Anycast DNS
81. CDN and geographically distributed DNS responses

## PART 8 — ADVANCED DNS CONCEPTS
82. DNS zones versus domains
83. Forward lookup and reverse lookup
84. Reverse DNS and in-addr.arpa
85. IPv6 reverse lookup and ip6.arpa
86. Split-horizon DNS
87. Dynamic DNS (DDNS)
88. DNS forwarding
89. Zone transfers — AXFR and IXFR
90. Primary and secondary zone replication
91. Delegated subdomains
92. Wildcard DNS records
93. DNS search domains
94. Internationalized Domain Names (IDNs)

## PART 9 — DNS SECURITY
95. DNS security fundamentals
96. DNS spoofing
97. DNS cache poisoning
98. DNS hijacking
99. DNS amplification attacks
100. DNS tunnelling
101. DNSSEC
102. DNS over TLS (DoT)
103. DNS over HTTPS (DoH)
104. DNS over QUIC (DoQ)
105. DNSSEC versus DoH versus DoT
106. Protective DNS and filtering

## PART 10 — PRACTICAL IMPLEMENTATION AND TROUBLESHOOTING
107. DNS in Windows, Linux and mobile devices
108. DNS configuration
109. Common DNS commands
110. nslookup
111. dig
112. host
113. ipconfig /flushdns
114. resolvectl
115. Reading DNS query results
116. Common DNS errors
117. Troubleshooting methodology
118. Wireshark DNS packet analysis

## PART 11 — REAL-WORLD USE CASES
119. Website access
120. Email delivery
121. Enterprise networks
122. Cloud computing
123. Content Delivery Networks
124. E-commerce applications
125. Cybersecurity and threat detection
126. Internal company applications
127. Internet of Things (IoT)

## PART 12 — LIMITATIONS AND FINAL REVISION
128. Limitations of DNS
129. Common misconceptions
130. Important differences and comparison tables
131. Frequently asked questions
132. Important interview and examination questions
133. Glossary of DNS terminology
134. Technical references and further reading

---

# PART 1 — INTRODUCTION TO DNS

## 1. What is DNS?

DNS stands for **Domain Name System**.

It is a hierarchical and distributed naming system that translates human-readable domain names into information that computers and network devices can use.

Its most familiar function is resolving a domain name into an IP address.

For example:

A person wants to access:

`www.google.com`

However, computers communicate across IP networks using numerical IP addresses rather than relying on human-readable website names.

DNS helps the computer discover the IP address associated with the requested domain name.

### Simple example

| Human-readable name | Example IP address |
|---|---|
| google.com | 142.250.183.14 |
| example.com | 93.184.216.34 |

*Note: IP addresses shown are illustrative examples of DNS results and may change depending on time, location, network and CDN routing.*

### Basic DNS operation

```text
          USER
           |
           | Enters
           v
     www.example.com
           |
           v
     DNS RESOLUTION
           |
           | Finds associated IP
           v
      93.184.216.34
           |
           v
     IP COMMUNICATION
           |
           v
     WEB SERVER
           |
           v
     WEBSITE CONTENT
```

DNS does not itself transfer the website's HTML, images or videos. It primarily provides the information needed to locate the appropriate network service.

### Formal understanding

DNS is more than an IP address lookup service. It is a globally distributed database that stores different types of information associated with domain names.

This information is stored in units called **Resource Records (RRs)**.

DNS can therefore provide:

- IPv4 addresses.
- IPv6 addresses.
- Mail server information.
- Name server information.
- Domain ownership and verification data.
- Service discovery information.
- Cryptographic information for DNSSEC.
- Other application-specific information.

**Practical application:** When a user opens a website, an email system looks up a mail server, or a computer discovers a network service, DNS may be involved.

---

## 2. Why was DNS introduced?

To understand DNS, it is useful to understand how computers identified each other before DNS became the standard naming system.

### Early method: HOSTS.TXT

In the early Internet, a centrally maintained file named `HOSTS.TXT` contained mappings between computer names and their IP addresses.

An illustrative entry might look like:

```text
192.0.2.10       server1.example.com
192.0.2.20       server2.example.com
```

Every participating computer could obtain a copy of this file and use it to identify other computers.

### Problems with the HOSTS.TXT approach

**1. Centralized management**

One centrally maintained file had to contain information about participating hosts.

**2. Scalability**

As the Internet expanded, the number of computers increased considerably. Maintaining a single list became increasingly difficult.

**3. Frequent updates**

Whenever a computer's IP address changed or a new computer was introduced, the file needed to be updated and distributed.

**4. Duplicate names and administrative difficulties**

A growing global network needed a structured naming system with clearly defined administrative responsibilities.

**5. Update delays**

Different computers could possess different versions of the same file.

### Solution: Domain Name System

DNS was developed to replace the limitations of the centralized naming approach.

Paul Mockapetris designed DNS, and its foundational specifications were published in 1987:

- RFC 1034 — Domain Names: Concepts and Facilities.
- RFC 1035 — Domain Names: Implementation and Specification.

### Why DNS was better

| HOSTS.TXT | DNS |
|---|---|
| Centrally maintained list | Distributed database |
| Manual updates and distribution | Distributed administration |
| Difficult to scale | Designed for large-scale growth |
| Limited delegation | Hierarchical delegation |
| No standard DNS caching mechanism | Extensive caching |
| Limited flexibility | Supports many resource record types |

**Real-world application:** A company can independently administer its own domain and DNS records without requiring a central Internet administrator to edit one global file.

---

## 3. What problem does DNS solve?

Consider an organisation with thousands of computers.

A user needs to access:

- A website.
- An email server.
- An application server.
- A file server.
- An internal database.

Without a naming system, users and applications would need to remember numerical IP addresses.

DNS provides a common naming mechanism.

### Example

Instead of remembering:

```text
203.0.113.10
203.0.113.20
203.0.113.30
```

Users can work with:

```text
www.company.com
mail.company.com
files.company.com
```

DNS makes network resources easier to identify and manage.

### Important distinction

DNS does not eliminate IP addresses.

It provides a mapping between names and other network-related information.

The computer still uses IP addressing to communicate with the destination.

---

## 4. DNS versus IP addresses

An IP address identifies a network interface or endpoint for communication at the IP layer.

A domain name provides a human-readable name that DNS can associate with an IP address or other information.

### IPv4 example

```text
www.example.com
       |
       v
203.0.113.10
```

IPv4 addresses are 32 bits long.

Example:

`192.168.1.10`

### IPv6 example

```text
www.example.com
       |
       v
2001:db8::10
```

IPv6 addresses are 128 bits long.

Example:

`2001:db8::1`

### Why both IPv4 and IPv6 matter

The Internet uses both address families.

DNS supports:

- A records for IPv4.
- AAAA records for IPv6.

A domain may have an A record, an AAAA record, both, or neither.

---

## 5. DNS as a distributed database

A distributed database is a database whose information is maintained across multiple computers or locations rather than being held and managed by a single central machine.

DNS follows this model.

For example:

- Root servers provide information about the root zone.
- TLD servers provide delegation information about domains under their TLD.
- Authoritative servers provide records for the zones they manage.
- Recursive resolvers retrieve and cache answers for clients.

### Simplified architecture

```text
               DNS DATABASE
                    |
       +------------+------------+
       |            |            |
       v            v            v
     ROOT          TLD       AUTHORITATIVE
    SERVERS       SERVERS       SERVERS
       |            |            |
       +------------+------------+
                    |
                    v
             DNS INFORMATION
```

No single DNS server needs to store the complete set of DNS records for every domain.

### Important properties

**Distributed administration:** Different organisations control different parts of the namespace.

**Delegation:** A parent zone can delegate responsibility for a subdomain to another organisation or DNS operator.

**Replication:** Multiple authoritative servers can serve copies of a zone.

**Caching:** Recursive resolvers temporarily store DNS results to reduce repeated queries.

**Fault tolerance:** Multiple servers and distributed infrastructure help DNS continue operating despite individual failures.

---

## 6. Important DNS terminology

| Keyword | Meaning |
|---|---|
| DNS | Domain Name System |
| Domain | A node and its descendants in the DNS namespace |
| Domain name | A sequence of labels identifying a node |
| Namespace | The complete hierarchical naming structure |
| Resolver | Software that obtains DNS information |
| Stub resolver | A lightweight resolver on a client device |
| Recursive resolver | A resolver that obtains answers on behalf of a client |
| Authoritative server | Server providing authoritative information for a zone |
| Root server | Server providing information from the DNS root zone |
| TLD | Top-Level Domain |
| Zone | An administratively managed portion of the DNS namespace |
| Resource Record | An individual DNS data entry |
| TTL | Time To Live; limits how long cached information remains usable |
| FQDN | Fully Qualified Domain Name |
| Delegation | Transfer of DNS administrative authority to another set of name servers |
| Cache | Temporary storage of DNS results |
| Query | A DNS request for information |
| Response | A DNS reply to a query |
| Recursive query | A request for a final answer or an error from a resolver |
| Iterative query | A request where a server returns available information or a referral |
| Name server | Server that provides DNS information |
| Registrar | Organisation through which a domain registration is obtained |
| Registry | Operator responsible for a particular TLD registry |
| ICANN | Organisation coordinating important aspects of the global domain-name system |

---

# PART 2 — DNS HIERARCHY AND DOMAIN STRUCTURE

## 7. What is the DNS namespace?

The DNS namespace is the complete hierarchical structure in which domain names are organised.

Think of it as a tree.

A tree has:

- A root.
- Branches.
- Sub-branches.
- Individual endpoints.

DNS uses a similar arrangement.

Every domain name exists somewhere within this hierarchy.

### The DNS hierarchy

```text
                         ROOT (.)
                            |
            +---------------+---------------+
            |               |               |
           .com            .org            .in
            |               |               |
       google.com       wikipedia.org    example.in
            |                               |
       +----+----+                       +---+---+
       |         |                       |       |
      www       mail                    www     mail
```

This is a simplified representation. Real DNS contains many more levels and branches.

There is one DNS root domain, represented by a dot (`.`).

The root is the highest level of the DNS namespace.

The levels below it are organised hierarchically.

**Important:** The DNS hierarchy is logical. It does not mean that every level is physically hosted on one particular computer.

---

## 8. Understanding a domain name from right to left

Consider:

`www.shop.example.com.`

Read the domain from right to left to understand its hierarchy.

```text
www . shop . example . com .
 |     |       |       |   |
 |     |       |       |   +-- Root
 |     |       |       +------ Top-Level Domain
 |     |       +-------------- Second-Level Domain
 |     +---------------------- Third-level domain
 +---------------------------- Fourth-level label
```

The trailing dot represents the root.

Most web browsers hide this final dot in ordinary address-bar display.

Let's understand every level.

---

## 9. Root domain (.)

The root domain is the highest level of the DNS hierarchy.

It is represented by:

`.`

The root is the parent of all Top-Level Domains.

Examples of its immediate children include:

```text
                    ROOT (.)
                       |
       +---------------+----------------+
       |               |                |
      .com            .org             .in
       |               |                |
   Commercial      Organisation      India
```

### What does the root actually do?

Suppose a user wants to access:

`www.example.com`

A recursive DNS resolver does not initially know where `www.example.com` is hosted.

It can contact a root server.

The root server does not normally provide the final IP address of `www.example.com`.

Instead, it provides information directing the resolver towards the authoritative name servers responsible for the `.com` TLD.

The resolver then continues the lookup.

### Practical application

The root system is the starting point of DNS resolution when a recursive resolver needs to discover an answer and has no usable cached information.

### Important facts

- There is one logical DNS root.
- It is represented by a dot.
- It contains information about the top-level DNS hierarchy.
- Root servers provide referrals to TLD name servers.
- Root servers do not normally host every website's DNS records.

---

## 10. Root DNS servers — why are there 13?

You may have heard that there are 13 root DNS servers worldwide.

This statement needs an important clarification.

There are **13 named root server identities**, conventionally identified by the letters A through M.

They are not simply 13 individual physical machines.

The root server system is implemented through many server instances distributed geographically across the world.

These instances use techniques such as IP anycast to provide geographically distributed service.

### The 13 logical root server identities

| Identity | Root server name |
|---|---|
| A | a.root-servers.net |
| B | b.root-servers.net |
| C | c.root-servers.net |
| D | d.root-servers.net |
| E | e.root-servers.net |
| F | f.root-servers.net |
| G | g.root-servers.net |
| H | h.root-servers.net |
| I | i.root-servers.net |
| J | j.root-servers.net |
| K | k.root-servers.net |
| L | l.root-servers.net |
| M | m.root-servers.net |

### Why exactly 13 identities?

The original DNS response format and its practical packet-size constraints influenced the design of the root server system.

Thirteen named identities became the established arrangement.

Modern DNS supports extensions that allow larger responses, but the 13 root identities remain the conventional root server structure.

### How do these servers operate?

A root server identity may be served by multiple instances.

For example:

```text
             F.ROOT-SERVERS.NET
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Instance  Instance   Instance
          1          2          3
          |          |          |
       Region A   Region B   Region C
```

The diagram is illustrative, not a complete deployment map.

### What is IP anycast?

Anycast is a networking technique in which multiple geographically separated servers advertise the same IP address.

Network routing directs a client towards an available instance according to routing decisions.

Benefits include:

- Reduced network latency in many situations.
- Geographic distribution.
- Better resilience.
- Increased service availability.

**Real-world application:** A resolver in India may reach a nearby root-server instance rather than communicating with a single machine located on another continent.

---

## 11. Top-Level Domain (TLD)

A Top-Level Domain is the label immediately below the root domain.

Examples:

- `.com`
- `.org`
- `.net`
- `.edu`
- `.gov`
- `.in`
- `.uk`
- `.jp`

Consider:

`www.amazon.com`

The TLD is:

`.com`

It is the rightmost named label before the root.

### What is the role of a TLD?

A TLD identifies the registry-level part of the DNS hierarchy.

A TLD's authoritative infrastructure maintains information about registered domains within that TLD and provides delegation information.

For example:

```text
                    ROOT
                      |
                     .com
                      |
                   example
                      |
                     www
```

When a resolver contacts a `.com` TLD server, it can obtain a referral to the authoritative name servers responsible for `example.com`.

The TLD server does not normally provide the final A record for `www.example.com`.

### Types of TLDs

There are several categories.

#### A. Generic Top-Level Domains (gTLDs)

These are general-purpose or specialised domain extensions.

Examples:

| TLD | Common association |
|---|---|
| .com | Commercial and general use |
| .org | Organisations |
| .net | Originally network-related |
| .info | Information-related |
| .biz | Business-related |
| .app | Applications |
| .shop | Shopping and commerce |
| .tech | Technology |

Modern registration policies vary. These associations do not necessarily impose strict restrictions on every registrant.

#### B. Country Code Top-Level Domains (ccTLDs)

These represent countries or territories.

Examples:

| ccTLD | Country or territory |
|---|---|
| .in | India |
| .uk | United Kingdom |
| .us | United States |
| .jp | Japan |
| .de | Germany |
| .au | Australia |
| .ca | Canada |
| .cn | China |

**Real-world application:** An Indian business may use `example.in` to establish a domain associated with India.

#### C. Sponsored or restricted TLDs

Some TLDs have eligibility or policy requirements.

Examples include:

- `.edu`
- `.gov`
- `.mil`

Eligibility depends on the relevant registry's policies.

#### D. Infrastructure TLD

`.arpa` is used for special technical purposes, including reverse DNS.

For example:

- `in-addr.arpa` for IPv4 reverse DNS.
- `ip6.arpa` for IPv6 reverse DNS.

---

## 12. Second-Level Domain (SLD)

A Second-Level Domain is the label directly below the TLD.

Example:

`www.google.com`

Breakdown:

```text
www . google . com .
       |       |
       |       +-- TLD
       +---------- Second-Level Domain
```

Here:

- `.com` is the TLD.
- `google` is the second-level domain.

### What is its purpose?

It identifies a domain registered under a particular TLD.

Organisations generally obtain domain registrations through accredited registrars or other permitted registration channels.

### Real-world example

A company named Example Corporation wants an online presence.

It registers:

`example.com`

It can then create subdomains such as:

- `www.example.com`
- `mail.example.com`
- `support.example.com`
- `portal.example.com`

The organisation can manage these through its DNS provider.

### Important distinction

A second-level domain is not necessarily a company's name.

It is simply a position in the DNS hierarchy.

Also, some country-code domain structures have additional registration levels.

For example:

`example.co.in`

Here:

- `.in` is the ccTLD.
- `.co.in` is a commonly used second-level registration category within the Indian namespace.
- `example` is the registered label under that structure.

The exact registration structure varies by TLD.

---

## 13. Third-level domain and subdomain

A subdomain is a domain located below another domain in the DNS namespace.

Consider:

`mail.example.com`

Breakdown:

```text
mail . example . com .
 |        |       |
 |        |       +-- Root-level child: TLD
 |        +---------- Registered domain label
 +------------------- Subdomain
```

Here, `mail` is a subdomain of `example.com`.

Other examples:

| Domain | Common purpose |
|---|---|
| www.example.com | Website |
| mail.example.com | Mail-related services |
| blog.example.com | Blog |
| api.example.com | Application programming interface |
| dev.example.com | Development environment |
| staging.example.com | Testing environment |
| portal.example.com | User portal |
| vpn.example.com | VPN-related service |

### Why are subdomains useful?

Subdomains help organisations separate services and administrative responsibilities.

For example, an organisation may operate:

```text
example.com
    |
    +-- www.example.com
    |
    +-- mail.example.com
    |
    +-- api.example.com
    |
    +-- dev.example.com
    |
    +-- support.example.com
```

Each subdomain may point to a different IP address or another DNS name.

It may also be delegated to a separate authoritative DNS operator.

### Real-world application

A company can host its main website with one hosting provider and its API with a cloud provider while maintaining a common parent domain.

---

## 14. Fully Qualified Domain Name (FQDN)

FQDN stands for Fully Qualified Domain Name.

An FQDN identifies a domain name completely within the DNS namespace.

Example:

`www.example.com.`

It contains all the labels from the host or subdomain to the DNS root.

### FQDN structure

```text
www.example.com.
 |      |     | |
 |      |     | +-- Root
 |      |     +---- TLD
 |      +---------- Second-level label
 +----------------- Host/subdomain label
```

### FQDN versus short hostname

| FQDN | Short hostname |
|---|---|
| www.example.com. | www |
| mail.company.in. | mail |
| server.department.example.com. | server |

A short name may require a DNS search suffix or other local configuration to be resolved.

### Where are FQDNs used?

- Network administration.
- Server configuration.
- TLS certificates.
- Email infrastructure.
- Application configuration.
- DNS records.
- Enterprise networks.

**Important:** A hostname is a label used to identify a host. A domain name identifies a node in the DNS namespace. They are related concepts but are not always interchangeable.

---

## 15. Domain name versus URL versus hostname

These terms are often confused.

### Domain name

A name within the DNS hierarchy.

Example:

`example.com`

### Hostname

A name assigned to identify a host or network service.

Example:

`server1.example.com`

### URL

URL stands for Uniform Resource Locator.

It identifies a resource and may include:

- Scheme.
- Host.
- Port.
- Path.
- Query parameters.
- Fragment.

Example:

`https://www.example.com:443/products?id=10`

Breakdown:

| Component | Value |
|---|---|
| Scheme | https |
| Host | www.example.com |
| Port | 443 |
| Path | /products |
| Query | id=10 |

DNS normally resolves the hostname portion.

DNS does not resolve the complete URL path or query string.

---

## 16. Complete real-world hierarchy example

Suppose an online shopping company uses:

`www.store.example.com.`

The hierarchy is:

```text
                         ROOT (.)
                             |
                           .com
                             |
                          example
                             |
                           store
                             |
                            www
```

| Hierarchy level | Value | Explanation |
|---|---|---|
| Root | . | Highest DNS level |
| TLD | com | Top-Level Domain |
| Second-level label | example | Domain registered under .com |
| Third-level label | store | Subdomain of example.com |
| Fourth-level label | www | Subdomain of store.example.com |

### Practical interpretation

The company may configure:

- `example.com` for the main company domain.
- `store.example.com` for the shopping application.
- `www.store.example.com` for the public web interface.

DNS records determine how each name is resolved.

**Key learning:** A DNS name is not simply a collection of words separated by dots. Each label has a position in a structured namespace, and authority over different portions can be delegated.

---

# PART 3 — DNS ARCHITECTURE AND COMPONENTS

## 17. Overall DNS architecture

DNS involves several types of systems that work together.

The most important distinction is between a resolver and an authoritative name server.

A resolver obtains information.

An authoritative server provides information for zones over which it has authority.

### Main DNS components

```text
                 USER DEVICE
                      |
                      v
                STUB RESOLVER
                      |
                      v
              RECURSIVE RESOLVER
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
        ROOT         TLD      AUTHORITATIVE
       SERVER       SERVER       SERVER
          |           |           |
          +-----------+-----------+
                      |
                      v
               DNS RESPONSE
                      |
                      v
                USER DEVICE
```

The following components have different responsibilities.

---

## 18. Stub resolver

A stub resolver is a relatively lightweight DNS client component on a computer, phone or other device.

It accepts a DNS lookup request from an application and normally forwards that request to a configured recursive resolver.

### Example

A user opens:

`www.example.com`

The browser or operating system needs an IP address.

The stub resolver sends a query to the configured DNS resolver.

Common configured resolvers include:

- A router or local network DNS service.
- An ISP resolver.
- A public resolver.
- An organisation's internal DNS resolver.

### Responsibilities

- Generate DNS queries.
- Send requests to a configured resolver.
- Receive responses.
- Return lookup results to applications.
- Interact with local DNS caching mechanisms where implemented.

### Real-world example

A laptop configured to use its office DNS server sends a request to that server through its stub resolver.

---

## 19. Recursive resolver

A recursive resolver is a DNS server that obtains information on behalf of a client.

It may:

1. Check its cache.
2. Contact root servers.
3. Contact TLD servers.
4. Contact authoritative servers.
5. Cache the result.
6. Return the result to the client.

### Example

A laptop requests:

`www.example.com`

The recursive resolver may not have the answer cached.

It therefore performs the required DNS lookup process.

### Responsibilities

- Process client DNS requests.
- Perform recursion.
- Maintain a DNS cache.
- Contact other DNS servers.
- Validate DNSSEC information when configured.
- Return answers or errors.

### Real-world examples

Public recursive DNS services include:

- Google Public DNS.
- Cloudflare DNS.
- Quad9.

An organisation can also operate its own recursive resolver.

### Important distinction

A recursive resolver does not have to own or control the requested domain.

It retrieves the information from the relevant authoritative infrastructure.

---

## 20. Forwarder

A DNS forwarder is a DNS server that passes queries to another DNS server instead of independently performing the full resolution process.

### Example

In a company:

```text
Employee Computer
        |
        v
Company DNS Server
        |
        | Forwards queries
        v
Central Recursive Resolver
        |
        v
Internet DNS Infrastructure
```

### Why use forwarding?

- Centralised DNS management.
- Consistent filtering policies.
- Centralised logging.
- Better control over internal and external queries.
- Easier integration with security systems.

### Practical application

A branch office may forward all external DNS requests to a central company resolver.

---

## 21. Root name server

A root name server provides authoritative information from the DNS root zone.

Its principal role during normal iterative resolution is to provide referrals to TLD name servers.

Example:

A recursive resolver asks a root server about:

`www.example.com`

The root server directs the resolver towards the `.com` name servers.

It does not ordinarily return the final address of `www.example.com`.

---

## 22. TLD name server

A TLD name server provides information for a particular top-level domain.

Examples:

- `.com`
- `.org`
- `.in`
- `.net`

Suppose a resolver is resolving:

`www.example.com`

After receiving the `.com` referral from the root server, it contacts a `.com` TLD server.

The TLD server provides delegation information for `example.com`.

This includes the authoritative name servers for the registered domain.

---

## 23. Authoritative name server

An authoritative name server stores or serves authoritative DNS records for a particular DNS zone.

Example:

An authoritative server for `example.com` might contain:

```text
example.com.       A       93.184.216.34
www.example.com.  A       93.184.216.34
mail.example.com. A       192.0.2.25
```

These records are illustrative.

### Responsibilities

- Store or serve zone data.
- Answer DNS queries using authoritative information.
- Provide DNS records.
- Provide delegation information for child zones.
- Support zone transfers where configured.

### Real-world application

A company configures its DNS provider to serve records for its domain.

When a recursive resolver asks for `www.example.com`, the authoritative server returns the corresponding DNS record.

### Important

An authoritative server does not necessarily provide recursive resolution.

The authoritative role and recursive role are different logical functions, even though software can support both.

---

## 24. Primary and secondary DNS servers

Authoritative DNS zones can be served by multiple servers.

Two traditional terms are primary and secondary.

### Primary server

The primary server is associated with the authoritative source of zone data used for updates.

### Secondary server

A secondary server obtains and maintains a copy of the zone through zone transfer mechanisms.

It can also answer authoritative queries.

### Diagram

```text
              PRIMARY SERVER
               Zone Database
                    |
                    |
              Zone Transfer
               AXFR / IXFR
                    |
                    v
             SECONDARY SERVER
              Zone Replica
                    |
                    v
              DNS CLIENTS
```

### Why are multiple authoritative servers needed?

Imagine a company operates one authoritative DNS server.

If that server becomes unavailable, users may have difficulty resolving the company's domain.

With multiple authoritative servers, DNS service can remain available when one server or network path fails.

### Practical application

A company uses multiple authoritative DNS servers distributed across different regions or providers to improve availability.

---

## 25. DNS zones and domains

This is one of the most important concepts in DNS.

A domain and a zone are related, but they are not the same thing.

### Domain

A domain is a node in the DNS namespace and all of its descendants.

### Zone

A zone is an administratively managed portion of the DNS namespace served by authoritative name servers.

A zone can contain an entire domain or only part of it.

### Example

Suppose an organisation owns:

`example.com`

Initially, it manages all DNS information for that domain within one zone.

Later, it delegates:

`engineering.example.com`

to another team.

The DNS structure may look like:

```text
             example.com
                   |
          +--------+--------+
          |                 |
         www            engineering
                            |
                       engineering
                       zone servers
```

In this arrangement:

- The parent zone is `example.com`.
- The child zone is `engineering.example.com`.
- The parent zone contains delegation information for the child zone.
- The child zone has its own authoritative data.

### Why create separate zones?

- Separate administration.
- Different security policies.
- Independent operational control.
- Easier management of large environments.
- Delegation to another organisation or department.

### Domain versus zone comparison

| Domain | Zone |
|---|---|
| Logical namespace branch | Administrative DNS unit |
| Can contain descendants | Can exclude delegated descendants |
| Describes naming structure | Describes authority and data management |
| Exists as part of DNS hierarchy | Maintained by authoritative DNS servers |

---

## 26. DNS delegation

Delegation occurs when authority over a subdomain is assigned to different authoritative name servers.

### Example

A university owns:

`university.edu`

It wants its IT department to independently manage:

`it.university.edu`

The parent zone contains NS records directing queries for the child zone to the child's authoritative servers.

```text
              university.edu
                     |
                     |
               Delegation
                     |
                     v
              it.university.edu
                     |
                     v
             IT Department DNS
```

### Why is delegation useful?

A university does not need to manage every individual DNS record for every department.

It can delegate separate subdomains to:

- IT department.
- Research department.
- Student portal.
- Library.
- External service provider.

### Practical application

Large organisations use delegation to distribute DNS administration across teams.

---

## 27. Glue records

A glue record is address information included by a parent zone to help resolvers reach a delegated name server when its name is inside the delegated domain.

This situation is called a circular dependency.

### Example

Suppose:

`example.com` uses:

`ns1.example.com`

But to find the IP address of `ns1.example.com`, a resolver would normally need to query DNS for `example.com`.

The resolver needs to contact the authoritative server to find the authoritative server.

This creates a dependency problem.

### Solution

The parent zone can provide glue address information.

```text
             .COM TLD SERVER
                    |
                    |
             Delegation for
              example.com
                    |
                    v
              ns1.example.com
                    |
                    |
              Glue Address
                    |
                    v
                IP ADDRESS
```

### Important distinction

Glue records are address records supplied in the parent zone's delegation context.

They are not automatically equivalent to ordinary authoritative address records in the child zone.

---

# PART 4 — HOW DNS WORKS: COMPLETE RESOLUTION PROCESS

## 28. What happens when a user enters a website address?

Consider a user opening:

`www.example.com`

The browser needs to establish a connection to the destination.

Before it can communicate with the destination using its IP address, it may need to perform DNS resolution.

### Overall process

```text
       USER ENTERS WEBSITE
        www.example.com
                |
                v
       BROWSER / OS CHECKS
         AVAILABLE CACHE
                |
          +-----+-----+
          |           |
        FOUND       NOT FOUND
          |           |
          v           v
       USE IP     STUB RESOLVER
                      |
                      v
              RECURSIVE RESOLVER
                      |
                      v
                 ROOT SERVER
                      |
                      v
                  TLD SERVER
                      |
                      v
              AUTHORITATIVE SERVER
                      |
                      v
                  IP ADDRESS
                      |
                      v
              RETURN DNS RESULT
                      |
                      v
               BROWSER CONNECTS
```

This represents a full cold-cache resolution path. Real systems may skip steps when relevant information is already cached.

---

## 29. Step-by-step DNS resolution

Let's examine the complete process.

### Step 1: User enters a domain name

The user enters:

`www.example.com`

The browser needs to identify the destination server.

### Step 2: Browser and operating system check available information

Depending on the implementation, the system may check:

- Browser DNS cache.
- Operating system DNS cache.
- Local hosts file.
- Other configured local resolution mechanisms.

If a valid answer is already available, the system may avoid a new external DNS lookup.

### Step 3: Stub resolver sends a DNS query

If no suitable local answer exists, the stub resolver sends a DNS query to its configured DNS resolver.

For example:

```text
Client: 192.168.1.10
Resolver: 192.168.1.1

Question:
Name = www.example.com
Type = A
```

This is an illustrative query.

### Step 4: Recursive resolver checks its cache

The recursive resolver checks whether it already knows the answer.

If a valid cached answer exists, it can return the answer immediately.

If not, it begins resolution.

### Step 5: Recursive resolver contacts a root server

The resolver asks a root server about:

`www.example.com`

The root server returns a referral to the `.com` TLD servers.

The root server is not normally the source of the final website IP.

### Step 6: Resolver contacts a TLD server

The resolver asks the `.com` TLD server about:

`www.example.com`

The TLD server provides the delegation information for `example.com`.

This includes the authoritative name servers for the domain.

### Step 7: Resolver contacts the authoritative server

The resolver queries the authoritative server for the requested record.

For an A query, it asks for the IPv4 address of:

`www.example.com`

### Step 8: Authoritative server returns the answer

The authoritative server may return:

```text
www.example.com.  3600  IN  A  93.184.216.34
```

This is an illustrative DNS resource record.

### Step 9: Recursive resolver caches the answer

The resolver stores the answer according to its TTL and applicable caching rules.

### Step 10: Resolver returns the answer to the client

The client receives the IP address.

### Step 11: Browser communicates with the destination

The browser can now initiate the appropriate network connection.

For HTTPS, this commonly involves:

1. Establishing a TCP connection when using HTTP/1.1 or HTTP/2 over TCP, or an appropriate QUIC connection when using HTTP/3.
2. Performing TLS security negotiation where applicable.
3. Sending an HTTP request.
4. Receiving the requested web resource.

**Important:** DNS resolution and the subsequent web connection are separate processes.

---

## 30. Recursive query

A recursive query is a DNS request in which the client asks a resolver to obtain a final answer or report that the requested information cannot be obtained.

The client does not want to perform the entire DNS hierarchy lookup itself.

### Example

A computer asks its configured resolver:

"Please resolve www.example.com and return the result."

The resolver handles the work.

### Diagram

```text
          CLIENT
             |
             | Recursive query
             v
      RECURSIVE RESOLVER
             |
             | Performs lookup
             v
       DNS HIERARCHY
             |
             | Final result
             v
      RECURSIVE RESOLVER
             |
             | Final response
             v
          CLIENT
```

### Practical use

Normal end-user DNS resolution commonly uses recursive requests to a configured resolver.

---

## 31. Iterative query

An iterative query allows a DNS server to return the information it has available, including a referral to another DNS server.

The querying resolver follows the referral and continues the process.

### Example

The recursive resolver asks a root server about `www.example.com`.

The root server responds:

"I do not have the final record, but these servers can help you with the .com portion of the hierarchy."

The resolver then contacts the relevant TLD server.

### Diagram

```text
RESOLVER
   |
   | Query
   v
ROOT SERVER
   |
   | Referral to .com
   v
RESOLVER
   |
   | Query
   v
.COM SERVER
   |
   | Referral to example.com
   v
RESOLVER
   |
   | Query
   v
AUTHORITATIVE SERVER
   |
   | Final answer
   v
RESOLVER
```

### Practical use

Recursive resolvers commonly use iterative queries when traversing the DNS hierarchy.

---

## 32. Recursive versus iterative resolution

| Feature | Recursive | Iterative |
|---|---|---|
| Main responsibility | Obtain final answer | Return available answer or referral |
| Typical requester | Client/stub resolver | Recursive resolver |
| Work performed | Resolver performs lookup on client's behalf | Requester follows referrals |
| Final answer | Expected from recursive resolver | May require multiple queries |
| Typical use | Client to recursive resolver | Recursive resolver to hierarchy servers |

### Common misconception

Recursive and iterative queries are not two separate DNS protocols.

They are different query-processing behaviours within DNS.

---

## 33. Cache hits and cache misses

### Cache hit

A cache hit occurs when the resolver already has valid information for the requested name and record type.

Example:

A user requests `www.example.com`.

The resolver has a valid A record cached.

It immediately returns the cached answer.

### Cache miss

A cache miss occurs when the required information is unavailable in the cache or has expired.

The resolver must obtain the information from other DNS servers.

### Comparison

| Cache hit | Cache miss |
|---|---|
| Information already available | Information unavailable |
| Usually faster | May require more DNS queries |
| Avoids full hierarchy lookup | May involve root, TLD and authoritative servers |
| Reduces DNS traffic | Generates additional DNS traffic |

---

## 34. Positive and negative caching

### Positive caching

A successful DNS answer is temporarily stored.

Example:

```text
www.example.com -> 93.184.216.34
TTL = 3600 seconds
```

The resolver can reuse the information while its cache entry remains valid.

### Negative caching

Negative caching stores information about certain unsuccessful DNS lookups.

For example, if a queried domain name does not exist, a resolver may cache the negative result.

This avoids repeatedly asking authoritative servers for a name that has recently been confirmed not to exist.

Negative caching is specified in RFC 2308.

### Important terms

- NXDOMAIN: The queried domain name does not exist.
- NODATA: The name exists, but the requested record type is not available.
- Negative TTL: The period for which a negative response can be cached, subject to DNS rules.

---

## 35. Complete DNS resolution flowchart

Example: A user visits `www.example.com` for the first time.

```text
                   START
                     |
                     v
             User enters domain
                     |
                     v
             Check browser cache
                     |
              +------+------+
              |             |
            Found         Not Found
              |             |
              v             v
           Use IP      Check OS cache
                            |
                      +-----+-----+
                      |           |
                    Found       Not Found
                      |           |
                      v           v
                   Use IP    Check hosts file
                                  |
                            +-----+-----+
                            |           |
                          Found       Not Found
                            |           |
                            v           v
                         Use IP    Contact resolver
                                       |
                                       v
                                Resolver cache?
                                       |
                                +------+------+
                                |             |
                              Found         Not Found
                                |             |
                                v             v
                            Return IP     Contact root
                                              |
                                              v
                                         Contact TLD
                                              |
                                              v
                                     Authoritative server
                                              |
                                              v
                                          Get answer
                                              |
                                              v
                                         Cache answer
                                              |
                                              v
                                         Return IP
                                              |
                                              v
                                     Browser connects
                                              |
                                              v
                                             END
```

---

## 36. Example: Resolving www.example.com

Assume:

- Client: `192.168.1.10`
- Recursive resolver: `192.168.1.1`
- Requested name: `www.example.com`
- Requested type: A

Illustrative resolution:

| Stage | Server contacted | Information returned |
|---|---|---|
| 1 | Local resolver | No cached answer |
| 2 | Root server | Referral to .com |
| 3 | .com TLD server | Delegation for example.com |
| 4 | Authoritative server | A record for www.example.com |
| 5 | Recursive resolver | Final answer to client |

Example final response:

```text
Name:     www.example.com
Type:     A
Address:  93.184.216.34
TTL:      3600
```

The actual answer depends on the domain's live DNS configuration.

---

## 37. What happens after DNS resolution?

DNS resolution is only one part of accessing a website.

Once the browser has a usable destination IP address, it must establish communication.

### Example HTTPS flow

```text
USER
  |
  | Enters https://www.example.com
  v
DNS RESOLUTION
  |
  | Returns IP address
  v
NETWORK CONNECTION
  |
  | TCP or QUIC, depending on HTTP transport
  v
TLS NEGOTIATION
  |
  | Establishes secure communication where applicable
  v
HTTP REQUEST
  |
  v
WEB SERVER
  |
  v
HTTP RESPONSE
  |
  v
BROWSER RENDERS WEBSITE
```

DNS does not:

- Encrypt the website connection by itself.
- Authenticate the website's TLS certificate.
- Transfer the webpage.
- Guarantee that the destination server is available.

These responsibilities belong to other protocols and systems.

---

# PART 5 — DNS PROTOCOL AND MESSAGE STRUCTURE

## 38. What is the DNS protocol?

The DNS protocol defines how DNS clients and servers exchange queries and responses.

It specifies:

- DNS message format.
- Query structure.
- Response structure.
- Resource record formats.
- Query types.
- Communication rules.
- Protocol flags and status codes.

The original foundational specifications are:

- RFC 1034.
- RFC 1035.

DNS is primarily a request-response protocol.

A client sends a DNS query and a DNS server returns a DNS response.

### Basic model

```text
        DNS CLIENT
             |
             | DNS QUERY
             v
        DNS SERVER
             |
             | DNS RESPONSE
             v
        DNS CLIENT
```

Both queries and responses use the DNS message format.

---

## 39. DNS transport protocols

DNS can use different transport mechanisms.

The traditional DNS transport uses:

- UDP port 53.
- TCP port 53.

Other transports have also been standardised, including DNS over TLS, DNS over HTTPS and DNS over QUIC.

### Important ports

| Protocol | Port | Purpose |
|---|---:|---|
| DNS over UDP | 53 | Traditional DNS queries and responses |
| DNS over TCP | 53 | DNS communication over TCP |
| DNS over TLS | 853 | Encrypted DNS transport |
| DNS over HTTPS | 443 | DNS queries carried through HTTPS |
| DNS over QUIC | 853 by default | DNS queries carried over QUIC |

Port numbers are conventional defaults; deployment configurations may vary.

---

## 40. UDP port 53

UDP stands for User Datagram Protocol.

Traditional DNS commonly uses UDP port 53 for queries and responses.

### Why UDP?

UDP is connectionless.

It does not require a connection-establishment handshake before sending a DNS request.

This makes it suitable for many short DNS request-response exchanges.

### Example

```text
Client
192.168.1.10
    |
    | UDP destination port 53
    v
DNS Resolver
192.168.1.1
```

### Advantages

- Low protocol overhead.
- No connection setup.
- Efficient for short queries.
- Suitable for frequent DNS lookups.

### Limitations

- No built-in retransmission.
- No built-in delivery guarantee.
- No built-in encryption.
- Responses may be lost or reordered.
- Traditional UDP DNS can be vulnerable to spoofing if additional protections are absent.

DNS clients and resolvers implement their own handling for missing responses and retries.

---

## 41. TCP port 53

TCP stands for Transmission Control Protocol.

DNS also supports TCP.

### Why does DNS need TCP?

Some DNS responses may be too large for the available UDP response size or may be truncated.

A DNS server can indicate truncation using the TC flag.

The client can then retry over TCP.

TCP is also used for zone transfers.

### TCP connection process

```text
CLIENT                         DNS SERVER
  |                                |
  |-------- SYN ------------------>|
  |<------- SYN-ACK ---------------|
  |-------- ACK ------------------>|
  |                                |
  |--------- DNS QUERY ----------->|
  |<-------- DNS RESPONSE ---------|
  |                                |
  |--------- FIN ---------------->|
```

This is a simplified TCP connection and communication sequence.

### UDP versus TCP

| Feature | UDP | TCP |
|---|---|---|
| Connection-oriented | No | Yes |
| Connection handshake | No | Yes |
| Reliability | Not built in | Yes |
| Ordering | Not guaranteed | Yes |
| Common DNS port | 53 | 53 |
| Common DNS use | Ordinary queries | Large responses, fallback, zone transfers |

### Important clarification

It is incorrect to say that DNS always uses UDP.

DNS uses both UDP and TCP, depending on the operation and circumstances.

---

## 42. DNS message structure

Every DNS message contains a header and up to four logical sections.

```text
+----------------------------------+
|              HEADER              |
+----------------------------------+
|             QUESTION             |
+----------------------------------+
|              ANSWER              |
+----------------------------------+
|             AUTHORITY            |
+----------------------------------+
|            ADDITIONAL            |
+----------------------------------+
```

These sections are present according to the message type and content.

The header is always present.

### Four sections

1. Question section.
2. Answer section.
3. Authority section.
4. Additional section.

Let's examine each one.

---

## 43. DNS header

The DNS header is 12 bytes long in the base DNS message format.

It contains six 16-bit fields.

```text
+-------------------------------+
| Transaction ID (16 bits)      |
+-------------------------------+
| Flags (16 bits)               |
+-------------------------------+
| QDCOUNT (16 bits)             |
+-------------------------------+
| ANCOUNT (16 bits)             |
+-------------------------------+
| NSCOUNT (16 bits)             |
+-------------------------------+
| ARCOUNT (16 bits)             |
+-------------------------------+
```

### A. Transaction ID

A 16-bit identifier used to associate a response with a query.

Example:

```text
Query ID:    0x1234
Response ID: 0x1234
```

The matching identifier helps the requester associate the response with the request.

### B. Flags

The flags field contains information about the message and its processing.

Important flags include:

- QR
- Opcode
- AA
- TC
- RD
- RA
- Z
- AD
- CD

### C. QDCOUNT

Question Count.

Specifies the number of entries in the question section.

### D. ANCOUNT

Answer Record Count.

Specifies the number of resource records in the answer section.

### E. NSCOUNT

Authority Record Count.

Specifies the number of records in the authority section.

### F. ARCOUNT

Additional Record Count.

Specifies the number of records in the additional section.

---

## 44. DNS header flags explained

### QR — Query/Response

Identifies whether the message is a query or a response.

- `0` = Query.
- `1` = Response.

### Opcode

Identifies the type of DNS operation.

The most familiar standard query opcode is QUERY.

### AA — Authoritative Answer

Indicates that the responding server is providing an authoritative answer.

### TC — Truncated

Indicates that the message was truncated.

A client may retry using TCP.

### RD — Recursion Desired

The client requests recursive processing.

### RA — Recursion Available

Indicates that the server supports recursive service.

### Z

Reserved bits in the original header definition. Later protocol extensions have assigned meaning to some bits in modern DNS specifications.

### AD — Authentic Data

Indicates that the resolver considers the relevant answer data authenticated through DNSSEC validation.

### CD — Checking Disabled

Requests that DNSSEC checking be disabled for the query-processing operation.

### Flag summary

| Flag | Meaning | Purpose |
|---|---|---|
| QR | Query/Response | Identifies query or response |
| Opcode | Operation code | Identifies operation type |
| AA | Authoritative Answer | Indicates authoritative answer |
| TC | Truncated | Indicates truncated response |
| RD | Recursion Desired | Requests recursion |
| RA | Recursion Available | Indicates recursion availability |
| AD | Authentic Data | Indicates authenticated DNS data |
| CD | Checking Disabled | Controls DNSSEC checking behaviour |

---

## 45. Question section

The question section contains the information being requested.

A DNS question normally includes:

1. QNAME.
2. QTYPE.
3. QCLASS.

### QNAME

The domain name being queried.

Example:

`www.example.com`

### QTYPE

The type of information requested.

Examples:

- A.
- AAAA.
- MX.
- NS.
- TXT.
- CNAME.

### QCLASS

The class of DNS information.

The most commonly used class is IN, meaning Internet.

### Example

```text
QNAME:  www.example.com
QTYPE:  A
QCLASS: IN
```

Meaning:

"Please provide the IPv4 address record for www.example.com."

---

## 46. Answer section

The answer section contains resource records that answer the question.

Example:

```text
www.example.com.  3600  IN  A  93.184.216.34
```

This record contains:

- Name: www.example.com.
- TTL: 3600 seconds.
- Class: IN.
- Type: A.
- Data: 93.184.216.34.

---

## 47. Authority section

The authority section contains information about the authoritative source or relevant DNS zone.

It can include:

- NS records.
- SOA records.
- Other authority-related information.

For example, a referral response may contain NS records identifying the authoritative servers for a delegated zone.

---

## 48. Additional section

The additional section contains supplementary records that may help the requester.

For example, an MX lookup may return:

```text
example.com.      MX 10 mail.example.com.
mail.example.com. A     192.0.2.25
```

The address record for the mail server may be included as additional information.

This can help the resolver avoid an extra query.

The additional section can also contain EDNS information and other supplementary data.

---

## 49. DNS packet structure example

Suppose a client asks:

"What is the IPv4 address of www.example.com?"

An illustrative DNS query looks like:

```text
DNS QUERY
--------------------------------
Transaction ID: 0x1234
QR:             0
Opcode:         QUERY
RD:             1
QDCOUNT:        1
ANCOUNT:        0
NSCOUNT:        0
ARCOUNT:        1

QUESTION
--------------------------------
QNAME:          www.example.com
QTYPE:          A
QCLASS:         IN
```

An illustrative response:

```text
DNS RESPONSE
--------------------------------
Transaction ID: 0x1234
QR:             1
Opcode:         QUERY
AA:             1
RD:             1
RA:             1
RCODE:          NOERROR
QDCOUNT:        1
ANCOUNT:        1

QUESTION
--------------------------------
www.example.com IN A

ANSWER
--------------------------------
www.example.com
TTL: 3600
CLASS: IN
TYPE: A
DATA: 93.184.216.34
```

This is a simplified logical representation, not a complete hexadecimal packet capture.

---

## 50. DNS message compression

DNS uses message compression to reduce the size of domain names repeated within a message.

For example:

```text
www.example.com
mail.example.com
api.example.com
```

The suffix `example.com` appears repeatedly.

DNS compression can use pointers to previously encoded names instead of repeating the entire suffix.

### Why is compression useful?

- Reduces DNS message size.
- Saves network bandwidth.
- Helps keep responses compact.
- Improves protocol efficiency.

The compression mechanism is defined in RFC 1035.

---

## 51. EDNS(0)

EDNS stands for Extension Mechanisms for DNS.

The original DNS protocol had size limitations and limited space for adding new protocol features.

EDNS(0), specified in RFC 6891, extends DNS using a special OPT pseudo-resource record.

It enables features such as:

- Larger advertised UDP DNS message sizes.
- DNSSEC-related signalling.
- Additional protocol options.
- Extended response codes.

### Important distinction

EDNS(0) does not replace the DNS message format.

It extends its capabilities.

---

# PART 6 — DNS RESOURCE RECORDS

## 52. What is a Resource Record?

A Resource Record (RR) is an individual entry in the DNS database.

It associates a domain name with a particular type of information.

For example:

```text
www.example.com.  3600  IN  A  93.184.216.34
```

This record associates `www.example.com` with an IPv4 address.

### General Resource Record format

```text
NAME     TTL     CLASS     TYPE     RDATA
```

| Field | Meaning |
|---|---|
| NAME | Domain name associated with the record |
| TTL | Cache lifetime in seconds |
| CLASS | Record class, commonly IN |
| TYPE | Record type |
| RDATA | Actual record information |

### Example breakdown

```text
www.example.com.  3600  IN  A  93.184.216.34
```

- NAME: www.example.com.
- TTL: 3600.
- CLASS: IN.
- TYPE: A.
- RDATA: 93.184.216.34.

---

## 53. A record

An A record maps a domain name to an IPv4 address.

### Example

```text
www.example.com. IN A 93.184.216.34
```

### Meaning

When a client requests the A record of `www.example.com`, the DNS system can return the IPv4 address `93.184.216.34`.

### Real-world uses

- Website hosting.
- Application servers.
- Internal network services.
- Public web infrastructure.

### Practical scenario

A company hosts its website on an IPv4 server.

It creates an A record:

```text
www.company.com. IN A 203.0.113.10
```

Visitors can resolve the website name to the server's IPv4 address.

---

## 54. AAAA record

An AAAA record maps a domain name to an IPv6 address.

### Example

```text
www.example.com. IN AAAA 2001:db8::10
```

### Why is it called AAAA?

An IPv6 address is four times the size of an IPv4 address.

IPv4 = 32 bits.

IPv6 = 128 bits.

The AAAA record is the DNS record type used for IPv6 address mapping.

### Real-world use

A website supporting IPv6 can publish both A and AAAA records.

```text
www.example.com. IN A     203.0.113.10
www.example.com. IN AAAA  2001:db8::10
```

The client and network determine which address family is appropriate.

---

## 55. CNAME record

CNAME stands for Canonical Name.

A CNAME record creates an alias from one DNS name to another canonical DNS name.

### Example

```text
www.example.com. IN CNAME example.com.
```

Meaning:

`www.example.com` is an alias of `example.com`.

The resolver follows the alias to obtain the relevant target record.

### Practical application

A company wants both:

- `example.com`
- `www.example.com`

to refer to the same service.

It may use a CNAME for `www`.

### Important limitation

A CNAME generally cannot coexist with other ordinary data records at the same owner name.

There are protocol-defined exceptions and special cases involving certain record types, but the normal rule is that a CNAME owner name cannot also contain unrelated records.

A CNAME should not be used at the zone apex in ordinary DNS configurations because the zone apex must contain SOA and NS records.

Some DNS providers offer special features such as ALIAS or flattened CNAME behaviour. These are provider-specific mechanisms rather than standard CNAME records.

---

## 56. NS record

NS stands for Name Server.

An NS record identifies the authoritative name servers for a DNS zone or delegated domain.

### Example

```text
example.com. IN NS ns1.example.net.
example.com. IN NS ns2.example.net.
```

### Purpose

It tells DNS resolvers which name servers are responsible for providing authoritative information for the zone.

### Real-world application

When a business changes DNS providers, it may update the domain's delegated name servers through its registrar.

---

## 57. MX record

MX stands for Mail Exchange.

An MX record identifies the mail server responsible for receiving email for a domain.

### Example

```text
example.com. IN MX 10 mail.example.com.
```

### What does priority mean?

The number represents the preference value.

Lower values indicate higher preference.

Example:

```text
example.com. IN MX 10 mail1.example.com.
example.com. IN MX 20 mail2.example.com.
```

The mail system normally prefers `mail1.example.com` and can use `mail2.example.com` as an alternative.

### Real-world application

When someone sends an email to:

`user@example.com`

The sending mail server looks up the MX records for `example.com` to discover where the message should be delivered.

DNS does not transfer the email itself. SMTP performs the mail transfer.

---

## 58. PTR record

PTR stands for Pointer.

It is commonly used for reverse DNS lookups.

A normal forward lookup asks:

"What IP address belongs to this domain name?"

A reverse lookup asks:

"What DNS name is associated with this IP address?"

### Example

Forward DNS:

```text
mail.example.com -> 192.0.2.25
```

Reverse DNS:

```text
192.0.2.25 -> mail.example.com
```

PTR records are useful for:

- Mail server reputation checks.
- Network administration.
- Logging.
- Troubleshooting.
- Identifying infrastructure.

A PTR record does not guarantee that forward DNS points back to the same IP. Administrators commonly configure both directions consistently where appropriate.

---

## 59. SOA record

SOA stands for Start of Authority.

Every standard DNS zone has an SOA record at its apex.

It contains important administrative information about the zone.

### Example

```text
example.com. IN SOA ns1.example.com. admin.example.com. (
    2026121301
    3600
    900
    1209600
    300
)
```

### Fields explained

| Field | Meaning |
|---|---|
| Primary name server | Main server identified in the SOA |
| Responsible person | Administrative contact represented in DNS name format |
| Serial | Zone version identifier |
| Refresh | How often a secondary checks for updates |
| Retry | How long to wait before retrying a failed refresh |
| Expire | How long a secondary can continue using the zone without successful refresh |
| Minimum | Historically used as a minimum TTL; in modern negative caching it is used in determining negative-cache TTL |

### Why is SOA important?

It supports zone administration and replication.

Secondary servers can use SOA serial values to determine whether their copy needs updating.

---

## 60. TXT record

TXT records store text data associated with a DNS name.

### Example

```text
example.com. IN TXT "v=spf1 include:_spf.example.net -all"
```

### Uses

- Domain ownership verification.
- Email authentication.
- SPF information.
- Domain verification for cloud services.
- Application configuration.
- Security-related policy information.

### Real-world application

A cloud provider may ask a website owner to create a TXT record to prove control over the domain.

The provider checks whether the expected value exists.

---

## 61. SRV record

SRV stands for Service.

An SRV record identifies the host and port for a particular network service.

### General structure

```text
_service._protocol.name TTL IN SRV priority weight port target
```

### Example

```text
_sip._tcp.example.com. IN SRV 10 5 5060 sipserver.example.com.
```

### Fields

| Field | Meaning |
|---|---|
| Priority | Preference between target servers |
| Weight | Distribution among servers with equal priority |
| Port | Service port |
| Target | Hostname providing the service |

### Real-world application

Applications can use SRV records to discover the network location of services without hardcoding the server address and port.

---

## 62. CAA record

CAA stands for Certification Authority Authorization.

CAA records specify which certificate authorities are authorised by the domain owner to issue certificates for a domain, subject to the CAA specification.

### Example

```text
example.com. IN CAA 0 issue "letsencrypt.org"
```

### Purpose

It helps domain administrators express certificate issuance preferences.

### Real-world application

An organisation may restrict certificate issuance to approved certificate authorities.

---

## 63. DNSSEC-related records

DNSSEC stands for Domain Name System Security Extensions.

Several resource records support DNSSEC.

### DNSKEY

Contains a public key used in DNSSEC validation.

### DS

Delegation Signer.

It links a child zone's DNSSEC key information to its parent zone.

### RRSIG

Contains a cryptographic signature covering DNS resource record sets.

### NSEC

Provides authenticated information about the nonexistence of names or record types in a signed zone.

### NSEC3

Provides an alternative authenticated denial-of-existence mechanism using hashed owner names.

### Practical application

DNSSEC helps a validating resolver determine whether DNS data has been cryptographically authenticated and whether certain negative answers are authentic.

---

## 64. HTTPS and SVCB records

Modern DNS includes records designed to help clients discover service connection information.

### SVCB

Service Binding record.

It allows a domain to publish information about service endpoints and connection parameters.

### HTTPS

HTTPS record.

A service-binding record specifically intended for HTTPS service discovery.

Possible information includes:

- Alternative service endpoints.
- Supported application protocols.
- Connection parameters.
- Certain address hints.

These records are defined by modern DNS specifications and can help clients optimise service connections.

---

## 65. DNS resource record comparison

| Record | Full form | Primary purpose |
|---|---|---|
| A | Address | IPv4 address |
| AAAA | IPv6 Address | IPv6 address |
| CNAME | Canonical Name | Alias |
| NS | Name Server | Authoritative server identification |
| MX | Mail Exchange | Mail server discovery |
| PTR | Pointer | Reverse lookup |
| SOA | Start of Authority | Zone administration |
| TXT | Text | Arbitrary text data |
| SRV | Service | Service discovery |
| CAA | Certification Authority Authorization | Certificate issuance policy |
| DNSKEY | DNS Key | DNSSEC public key |
| DS | Delegation Signer | DNSSEC parent-child linkage |
| RRSIG | Resource Record Signature | DNSSEC signature |
| NSEC | Next Secure | Authenticated denial of existence |
| NSEC3 | Next Secure Version 3 | Hashed authenticated denial of existence |
| HTTPS | HTTPS Service Binding | HTTPS service discovery |
| SVCB | Service Binding | General service discovery |

---

## 66. Practical DNS zone-file example

A zone file contains resource records describing a DNS zone.

Example:

```dns
$ORIGIN example.com.
$TTL 3600

@ IN SOA ns1.example.com. admin.example.com. (
    2026121301
    3600
    900
    1209600
    300
)

@       IN NS      ns1.example.com.
@       IN NS      ns2.example.com.

@       IN A       203.0.113.10
www     IN CNAME   example.com.

mail    IN A       203.0.113.20

@       IN MX 10   mail.example.com.

@       IN TXT     "v=spf1 mx -all"

@       IN CAA 0   issue "letsencrypt.org"
```

### Explanation

- `$ORIGIN` sets the default domain-name origin.
- `$TTL` sets the default TTL.
- `@` represents the zone apex.
- SOA identifies zone administrative information.
- NS identifies authoritative name servers.
- A maps the apex to an IPv4 address.
- CNAME creates a DNS alias.
- MX identifies the mail server.
- TXT stores text information.
- CAA specifies a certificate issuance policy.

The IP addresses and configuration are illustrative, not a live production configuration.

---

# PART 7 — DNS CACHING AND PERFORMANCE

## 67. What is DNS caching?

DNS caching means temporarily storing DNS results so they can be reused without repeatedly contacting authoritative servers.

### Example

A user visits:

`www.example.com`

The recursive resolver obtains:

`93.184.216.34`

The resolver stores the result in its cache.

If another user requests the same name and record type while the cache entry remains valid, the resolver can return the cached answer.

### Why caching matters

1. Reduces lookup latency.
2. Reduces network traffic.
3. Reduces load on authoritative servers.
4. Improves DNS scalability.
5. Improves performance for frequently requested domains.

---

## 68. Time To Live (TTL)

TTL stands for Time To Live.

In DNS, TTL specifies how long a record may be cached before it needs to be refreshed.

### Example

```text
www.example.com.  3600  IN  A  93.184.216.34
```

TTL = 3600 seconds.

Calculation:

```text
3600 / 60 = 60 minutes
```

The record can be cached for up to one hour under the relevant caching rules.

### Common TTL examples

| TTL | Equivalent time |
|---|---|
| 60 seconds | 1 minute |
| 300 seconds | 5 minutes |
| 600 seconds | 10 minutes |
| 1800 seconds | 30 minutes |
| 3600 seconds | 1 hour |
| 86400 seconds | 24 hours |

### Why change TTL?

Suppose an organisation plans to migrate its website to another hosting provider.

It may lower the relevant DNS TTL ahead of the migration.

This can reduce the period during which previously cached answers remain in use.

### Important limitation

Lowering TTL does not instantly erase existing cached records.

Resolvers that cached an earlier answer may continue using it until its previous TTL expires.

---

## 69. Where does DNS caching happen?

DNS information can be cached at multiple levels.

```text
       BROWSER CACHE
             |
             v
       OPERATING SYSTEM
             |
             v
       LOCAL NETWORK DNS
             |
             v
       RECURSIVE RESOLVER
             |
             v
       DNS INFRASTRUCTURE
```

### Browser cache

Some browsers maintain their own DNS-related cache.

### Operating system cache

Operating systems may cache DNS information.

### Local network cache

A router or local DNS server may cache results.

### Recursive resolver cache

Public and enterprise recursive resolvers cache DNS responses.

### Why is this important?

A DNS record may have changed at the authoritative server, but different clients may still use previously cached information.

---

## 70. DNS propagation

DNS propagation is the commonly used term for the process by which DNS changes become visible across different resolvers and caches.

Suppose a website changes its IP address.

```text
OLD DNS RECORD
203.0.113.10
       |
       v
DNS RECORD UPDATED
       |
       v
NEW DNS RECORD
203.0.113.20
```

Different recursive resolvers may still hold the old record.

As caches expire and refresh, more resolvers begin returning the new information.

### Factors affecting propagation

- Previous TTL values.
- Negative caching.
- Resolver refresh behaviour.
- Zone publication delays.
- DNS provider configuration.
- Parent-zone delegation updates.
- Registrar and registry processes where nameserver delegation changes are involved.

### Important distinction

DNS propagation is not a single global update process in which every server changes simultaneously.

DNS is distributed and cache-based.

---

## 71. Round-robin DNS

Round-robin DNS is a simple technique for distributing DNS answers across multiple IP addresses.

### Example

```dns
www.example.com. IN A 203.0.113.10
www.example.com. IN A 203.0.113.20
www.example.com. IN A 203.0.113.30
```

A DNS server may return these records in varying orders.

### Purpose

- Distribute client connections.
- Provide simple traffic distribution.
- Support multiple server addresses.

### Limitation

Round-robin DNS does not inherently check whether the destination server is healthy.

It also does not guarantee an even distribution of actual user traffic.

Caching and client behaviour affect the outcome.

---

## 72. Anycast DNS

Anycast allows multiple DNS servers in different locations to advertise the same IP address.

Routing directs clients towards a reachable instance.

### Diagram

```text
             SAME DNS IP
             192.0.2.53
                   |
        +----------+----------+
        |          |          |
        v          v          v
      INDIA      EUROPE     AMERICA
      SERVER     SERVER      SERVER
        |          |          |
        +----------+----------+
                   |
             DNS CLIENTS
```

This is a conceptual illustration.

### Benefits

- Geographical distribution.
- Resilience.
- Lower latency in many cases.
- Improved availability.
- Distributed traffic handling.

### Practical application

Public recursive DNS providers and authoritative DNS operators may use anycast to serve users from many regions.

---

## 73. CDN and geographically distributed DNS responses

CDN stands for Content Delivery Network.

A CDN distributes content across multiple geographically separated locations.

DNS can help clients discover suitable CDN endpoints.

### Example

A user in India accesses:

`www.example.com`

Another user in Europe accesses the same domain.

Depending on the CDN and DNS configuration, the users may receive different destination addresses.

```text
        www.example.com
                |
        +-------+-------+
        |               |
        v               v
    USER INDIA      USER EUROPE
        |               |
        v               v
    CDN INDIA       CDN EUROPE
       EDGE             EDGE
```

### Why use DNS in CDN systems?

- Direct clients towards suitable endpoints.
- Distribute traffic.
- Improve content delivery.
- Support service availability.

### Important limitation

DNS-based location selection is not perfect.

Recursive resolvers, caching, routing and client location can influence the address returned.

---

# PART 8 — ADVANCED DNS CONCEPTS

## 74. Forward lookup

A forward lookup resolves a domain name into DNS information, commonly an IP address.

Example:

```text
www.example.com
       |
       v
93.184.216.34
```

Common forward lookup record types:

- A.
- AAAA.

### Real-world application

A browser needs the IP address of a website.

It performs a forward DNS lookup.

---

## 75. Reverse lookup

A reverse lookup starts with an IP address and requests the associated DNS name.

Example:

```text
192.0.2.25
     |
     v
mail.example.com
```

Reverse lookups commonly use PTR records.

### Why reverse lookup matters

- Mail server administration.
- Network logging.
- Security investigations.
- Infrastructure identification.
- Troubleshooting.

---

## 76. Reverse DNS: in-addr.arpa

IPv4 reverse DNS uses the special namespace:

`in-addr.arpa`

IPv4 address octets are reversed when constructing the lookup name.

### Example

IP address:

`192.0.2.25`

Reverse DNS name:

`25.2.0.192.in-addr.arpa`

### Why reverse the octets?

DNS hierarchy is organised from right to left.

Reversing the IPv4 octets allows the address hierarchy to be represented in DNS.

### Practical example

An administrator wants to find the PTR record associated with:

`192.0.2.25`

The resolver queries:

`25.2.0.192.in-addr.arpa`

The response may identify:

`mail.example.com`

---

## 77. IPv6 reverse DNS: ip6.arpa

IPv6 reverse DNS uses:

`ip6.arpa`

Unlike IPv4, IPv6 addresses are represented using hexadecimal nibbles for reverse DNS.

Each hexadecimal digit is reversed into the DNS name, separated by dots.

Example IPv6 address:

`2001:db8::1`

Expanded:

`2001:0db8:0000:0000:0000:0000:0000:0001`

Reverse DNS names use the reversed individual hexadecimal digits followed by `.ip6.arpa`.

### Practical application

IPv6 network administrators use PTR records to associate IPv6 addresses with DNS names.

---

## 78. Split-horizon DNS

Split-horizon DNS is a configuration in which different DNS answers are returned depending on the client or network context.

### Example

A company uses:

`internal.company.com`

Inside the company:

```text
internal.company.com
          |
          v
     10.0.0.10
```

Outside the company:

```text
internal.company.com
          |
          v
       No public answer
```

Or it may return a different public endpoint, depending on the design.

### Why is split-horizon DNS used?

- Internal network services.
- Security separation.
- Private IP address resolution.
- Different internal and external application endpoints.

### Real-world application

Employees accessing the company network resolve internal application names to private IP addresses, while external users cannot access those internal records.

---

## 79. Dynamic DNS (DDNS)

Dynamic DNS is a mechanism that automatically updates DNS information when an IP address changes.

### Why is DDNS required?

Some Internet connections use dynamically assigned public IP addresses.

An IP address may change after:

- Router restart.
- ISP reassignment.
- Lease expiration.
- Network reconfiguration.

If DNS remains unchanged, users may be directed towards an outdated address.

### Example

A home server uses:

`myhome.example.net`

Its public IP changes.

A DDNS client detects the new IP and updates the corresponding DNS record.

```text
HOME SERVER
     |
     v
IP ADDRESS CHANGES
     |
     v
DDNS CLIENT DETECTS CHANGE
     |
     v
DNS PROVIDER UPDATED
     |
     v
DOMAIN POINTS TO NEW IP
```

### Practical applications

- Home servers.
- Remote access.
- Small businesses.
- Dynamic network environments.

### Important limitation

DDNS does not automatically solve NAT, firewall or ISP restrictions.

---

## 80. DNS forwarding

DNS forwarding is the process of passing DNS requests to another configured DNS server.

### Example

```text
CLIENT
  |
  v
LOCAL DNS SERVER
  |
  | Forward external query
  v
CENTRAL DNS SERVER
  |
  v
RECURSIVE RESOLUTION
```

### Why use it?

- Centralised control.
- Security monitoring.
- Filtering.
- Internal domain resolution.
- Network administration.

### Conditional forwarding

An administrator can configure a DNS server to forward queries for particular domains to specific DNS servers.

For example:

Queries for `partner.example` may be forwarded to a partner organisation's DNS server.

---

## 81. Zone transfers: AXFR and IXFR

Zone transfers allow DNS zone information to be transferred between authoritative servers.

They are commonly used for synchronising primary and secondary DNS servers.

### AXFR

AXFR is a full DNS zone transfer.

It transfers the complete zone data.

### IXFR

IXFR is an incremental DNS zone transfer.

It transfers changes rather than requiring the complete zone to be transferred each time.

### Example

A company updates:

`www.example.com`

on its primary DNS server.

Its secondary DNS server must obtain the update.

```text
         PRIMARY DNS
        Updated Zone
              |
              | IXFR or AXFR
              v
        SECONDARY DNS
        Updated Copy
```

### Why are zone transfers important?

- Replication.
- Availability.
- Consistency.
- Distributed authoritative infrastructure.

### Security consideration

Zone transfers should be restricted to authorised secondary servers.

Exposing unrestricted zone transfers may reveal internal infrastructure information.

---

## 82. Wildcard DNS records

A wildcard DNS record uses an asterisk (`*`) as a special owner-name label.

Example:

```dns
*.example.com. IN A 203.0.113.10
```

It can provide matching DNS answers for names that do not otherwise exist in the relevant part of the zone, subject to wildcard synthesis rules.

### Example uses

- Multi-tenant applications.
- Dynamic subdomains.
- Testing environments.
- Applications that create user-specific subdomains.

### Important limitation

Wildcard behaviour is not the same as a universal catch-all.

Existing names, delegation boundaries and DNS wildcard rules affect whether a wildcard answer is synthesised.

---

## 83. DNS search domains

A DNS search domain is a suffix that a resolver may append to a short name.

Example:

A company configures:

`company.local`

A user queries:

`printer1`

The resolver may try:

`printer1.company.local`

### Practical application

Enterprise networks use search suffixes so employees can access internal systems using short hostnames.

### Limitation

Search-domain behaviour depends on client configuration and resolver settings.

---

## 84. Internationalized Domain Names (IDNs)

Internationalized Domain Names allow domain labels to represent characters from languages other than basic ASCII.

Examples include names using:

- Arabic characters.
- Chinese characters.
- Cyrillic characters.
- Devanagari characters.

The DNS protocol's traditional wire format uses ASCII-compatible labels.

IDNs commonly use Punycode encoding to represent internationalised labels in DNS-compatible form.

### Example

A displayed international domain may have a corresponding ASCII-compatible representation beginning with:

`xn--`

### Real-world application

IDNs make domain names more accessible to people who use different writing systems.

### Security concern

Some visually similar characters can be used in deceptive domain names.

This is known as an internationalised domain-name homograph risk.

---

# PART 9 — DNS SECURITY

## 85. DNS security fundamentals

DNS is critical infrastructure.

If DNS is manipulated, users may be directed to an incorrect server even when they enter a legitimate domain name.

Security problems can affect:

- Website access.
- Email delivery.
- Enterprise applications.
- Cloud services.
- Network authentication.
- Software updates.

DNS security involves protecting the integrity, authenticity, availability and confidentiality of DNS operations.

---

## 86. DNS spoofing

DNS spoofing occurs when false DNS information is supplied or presented to a requester.

### Example

A user wants:

`bank.example`

The attacker attempts to provide an incorrect DNS answer pointing to an attacker-controlled destination.

```text
USER
 |
 | Requests bank.example
 v
DNS LOOKUP
 |
 | False response
 v
MALICIOUS IP
 |
 v
FAKE WEBSITE
```

### Potential consequences

- Phishing.
- Credential theft.
- Malware distribution.
- Traffic redirection.
- Service disruption.

### Protection

- DNSSEC validation.
- Secure resolver configuration.
- Encrypted DNS transport where appropriate.
- Network monitoring.
- Endpoint security.

---

## 87. DNS cache poisoning

DNS cache poisoning is the introduction of false DNS information into a resolver's cache.

### Example

A recursive resolver normally caches:

```text
bank.example -> legitimate IP
```

An attacker attempts to insert:

```text
bank.example -> malicious IP
```

If the false information is accepted, users relying on that cache may be directed to the wrong destination.

### Why is this dangerous?

The incorrect information may affect multiple users until it is removed or expires.

### Protection

- DNSSEC validation.
- Source port randomisation.
- Transaction ID randomisation.
- Proper resolver security.
- Software updates.
- Network security monitoring.

---

## 88. DNS hijacking

DNS hijacking is the unauthorised alteration or redirection of DNS resolution.

It can happen through:

- Compromised router settings.
- Modified device DNS configuration.
- Account compromise at a DNS provider.
- Malicious software.
- Unauthorised registrar or domain-management changes.

### Example

A router's DNS server setting is changed without the owner's knowledge.

All connected devices may begin using a malicious DNS resolver.

### Protection

- Secure router administration.
- Strong DNS-provider account authentication.
- Multi-factor authentication.
- Registrar account protection.
- Monitoring DNS configuration changes.

---

## 89. DNS amplification attacks

DNS amplification is a type of distributed denial-of-service attack.

It uses DNS infrastructure and address spoofing to send large volumes of response traffic towards a victim.

### General concept

A small request may cause a larger response.

If an attacker uses spoofed source IP addresses, DNS responses can be directed towards an unintended destination.

### Why is it called amplification?

Because the response traffic can be larger than the original query traffic.

### Protection

- Source-address validation.
- Restricting open recursive resolvers.
- Response Rate Limiting.
- Network filtering.
- DDoS protection infrastructure.

---

## 90. DNS tunnelling

DNS tunnelling uses DNS queries and responses to carry information that is not simply ordinary DNS lookup data.

### How can it happen?

DNS traffic is often permitted through network firewalls because systems require DNS to function.

An attacker may attempt to misuse this permitted communication channel to move data.

### Potential uses by attackers

- Data exfiltration.
- Command-and-control communication.
- Covert communication.
- Bypassing some network restrictions.

### Detection indicators

- Unusually long DNS labels.
- Excessive query volume.
- Unusual TXT query patterns.
- High volumes of unique subdomains.
- Unusual DNS traffic destinations.
- Unexpected DNS activity from endpoints.

### Protection

- DNS traffic monitoring.
- Protective DNS.
- Query logging.
- Egress filtering.
- Anomaly detection.
- Endpoint security.

---

## 91. DNSSEC

DNSSEC stands for Domain Name System Security Extensions.

It adds cryptographic authentication to DNS data.

Its purpose is to help DNS resolvers verify that DNS data has not been modified and that authenticated negative responses are genuine.

### What problem does DNSSEC solve?

Traditional DNS does not inherently provide cryptographic authentication of DNS answers.

An attacker may attempt to inject false information.

DNSSEC introduces cryptographic signatures that allow a validating resolver to check DNS data.

### How DNSSEC works

A zone owner signs DNS resource record sets using cryptographic keys.

The signed information is published in DNS.

A validating resolver checks the signatures and the chain of trust.

### DNSSEC components

| Component | Function |
|---|---|
| DNSKEY | Publishes DNSSEC public key information |
| RRSIG | Contains cryptographic signatures |
| DS | Connects child-zone key information to the parent |
| NSEC | Authenticated denial of existence |
| NSEC3 | Alternative authenticated denial of existence |

### Simplified DNSSEC chain of trust

```text
              ROOT TRUST ANCHOR
                      |
                      v
                 ROOT DNSKEY
                      |
                      v
                 ROOT SIGNATURE
                      |
                      v
                 .COM DS RECORD
                      |
                      v
                 .COM DNSKEY
                      |
                      v
              EXAMPLE.COM DS
                      |
                      v
             EXAMPLE.COM DNSKEY
                      |
                      v
               RRSIG VALIDATION
                      |
                      v
              AUTHENTICATED DATA
```

This is a simplified conceptual representation.

### What is a trust anchor?

A trust anchor is a starting point for DNSSEC validation.

For public DNS, the root zone's trust anchor is used to build the validation chain.

### Benefits

- Helps detect forged DNS responses.
- Provides data integrity authentication.
- Supports authenticated denial of existence.
- Helps protect against certain cache-poisoning attacks.

### Limitations

DNSSEC does not:

- Encrypt DNS queries.
- Hide the domain name being requested.
- Prevent all DNS attacks.
- Guarantee that a legitimate domain is harmless.
- Guarantee the availability of a DNS server.

A correctly signed malicious domain can still return authenticated DNS data.

---

## 92. DNS over TLS (DoT)

DoT stands for DNS over TLS.

It carries DNS messages over a TLS-protected connection.

Its commonly used port is:

`853/TCP`

### Why was it introduced?

Traditional DNS traffic is often unencrypted.

An observer on the network may be able to inspect DNS queries.

DoT protects the DNS communication channel between the client and the DNS resolver.

### Diagram

```text
CLIENT
  |
  | TLS-encrypted DNS
  | TCP port 853
  v
DNS RESOLVER
  |
  v
DNS RESPONSE
```

### Benefits

- Encrypts DNS transport.
- Helps protect against network eavesdropping.
- Provides transport integrity.
- Reduces straightforward on-path manipulation.

### Limitations

- Does not automatically authenticate the final website.
- Does not replace DNSSEC.
- The resolver still sees the queries.
- Network operators may need additional controls for monitoring.

---

## 93. DNS over HTTPS (DoH)

DoH stands for DNS over HTTPS.

It sends DNS queries and responses using HTTPS.

The standard is defined in RFC 8484.

It commonly operates through HTTPS on port 443.

### Diagram

```text
CLIENT
  |
  | HTTPS connection
  | Port 443
  v
DNS OVER HTTPS RESOLVER
  |
  v
DNS RESPONSE
```

### Benefits

- Encrypts DNS queries in transit.
- Uses HTTPS infrastructure.
- Can operate alongside ordinary web traffic.
- Helps protect against certain forms of DNS monitoring and manipulation on the local network.

### Limitations

- The selected resolver can still see the requested names.
- It does not provide DNS data authentication by itself.
- It can make network-level DNS policy enforcement more complicated.
- It does not guarantee privacy from all network observers or services.

---

## 94. DNS over QUIC (DoQ)

DoQ stands for DNS over QUIC.

It carries DNS queries over QUIC, a transport protocol built on UDP with encrypted transport capabilities.

Its standard default port is 853/UDP.

### Benefits

- Encrypted DNS transport.
- Low-latency connection establishment in appropriate circumstances.
- Multiplexing.
- Improved connection handling.

### Important distinction

DoQ is different from ordinary DNS over UDP.

Traditional DNS over UDP does not itself provide QUIC's encrypted transport features.

---

## 95. DNSSEC versus DoT versus DoH versus DoQ

These technologies solve different problems.

| Feature | DNSSEC | DoT | DoH | DoQ |
|---|---|---|---|---|
| Main purpose | Authenticate DNS data | Encrypt DNS transport | Encrypt DNS transport | Encrypt DNS transport |
| Cryptographic DNS data validation | Yes | Not inherently | Not inherently | Not inherently |
| Encrypted client-resolver communication | No, not by itself | Yes | Yes | Yes |
| Typical transport | DNS over UDP/TCP | TLS over TCP | HTTPS | QUIC over UDP |
| Common port | 53 for ordinary DNS transport | 853 | 443 | 853 |
| Hides query from local network observer | No, not by itself | Generally yes | Generally yes | Generally yes |
| Replaces DNSSEC | No | No | No | No |

### Remember

DNSSEC provides authentication of DNS data.

DoT, DoH and DoQ provide encrypted transport between the client and resolver.

They are complementary technologies.

---

## 96. Protective DNS and filtering

Protective DNS uses DNS resolution as a point at which potentially harmful domains can be blocked or monitored.

### Example

A company configures its recursive resolver to block known malicious domains.

```text
EMPLOYEE DEVICE
       |
       v
DNS QUERY
       |
       v
PROTECTIVE DNS
       |
       v
THREAT INTELLIGENCE CHECK
       |
       +-------------+
       |             |
     SAFE          BLOCKED
       |             |
       v             v
   RESOLVE        DENY ANSWER
```

### Common applications

- Malware protection.
- Phishing prevention.
- Command-and-control detection.
- Corporate acceptable-use policies.
- Threat intelligence integration.

### Limitation

DNS filtering is one security layer. It does not replace endpoint detection, firewalls, secure browsing or network monitoring.

---

# PART 10 — PRACTICAL IMPLEMENTATION AND TROUBLESHOOTING

## 97. DNS in Windows

Windows devices use DNS client functionality and configured DNS servers to resolve names.

Common DNS configuration can be viewed using:

```cmd
ipconfig /all
```

This displays network configuration, including DNS server addresses.

### Flush the DNS cache

```cmd
ipconfig /flushdns
```

Purpose:

Clears the Windows DNS client resolver cache.

### Display DNS cache

```cmd
ipconfig /displaydns
```

### Register DNS records

```cmd
ipconfig /registerdns
```

This requests dynamic registration of the computer's DNS names, where supported and configured.

### Practical scenario

A user reports that a website's DNS information has recently changed but their Windows machine continues using an old cached answer.

An administrator may inspect the cache and flush it when appropriate.

---

## 98. DNS in Linux

Linux DNS behaviour depends on the distribution and resolver configuration.

Common tools include:

- `dig`
- `host`
- `nslookup`
- `resolvectl`

### Check resolver configuration

```bash
cat /etc/resolv.conf
```

This file may contain resolver configuration or point to a locally managed resolver service.

### Query DNS

```bash
dig example.com
```

### Query a specific record type

```bash
dig example.com MX
```

### Query a particular DNS server

```bash
dig @8.8.8.8 example.com A
```

This sends the query to the specified DNS server.

### Practical application

A network administrator can compare answers from different resolvers to identify configuration or caching problems.

---

## 99. nslookup

`nslookup` is a command-line utility used to query DNS servers.

### Basic command

```cmd
nslookup example.com
```

It requests DNS information for the specified domain.

### Query an A record

```cmd
nslookup -type=A example.com
```

### Query an MX record

```cmd
nslookup -type=MX example.com
```

### Query a specific DNS server

```cmd
nslookup example.com 8.8.8.8
```

### Reverse lookup

```cmd
nslookup 8.8.8.8
```

### Real-world use

An administrator wants to verify whether a domain is resolving correctly through a particular DNS resolver.

---

## 100. dig

`dig` stands for Domain Information Groper.

It is a flexible DNS query utility commonly used in Linux and network administration.

### Basic lookup

```bash
dig example.com
```

### A record

```bash
dig example.com A
```

### AAAA record

```bash
dig example.com AAAA
```

### MX record

```bash
dig example.com MX
```

### NS record

```bash
dig example.com NS
```

### TXT record

```bash
dig example.com TXT
```

### Trace DNS resolution

```bash
dig +trace www.example.com
```

This attempts to show the iterative DNS resolution path from the root through the hierarchy.

### Query a specific resolver

```bash
dig @1.1.1.1 example.com
```

### Short answer only

```bash
dig +short example.com
```

### Practical application

A DNS administrator uses `dig` to inspect records, TTLs, response flags, authoritative information and delegation behaviour.

---

## 101. host

The `host` command is another DNS lookup utility.

### Basic command

```bash
host example.com
```

### MX query

```bash
host -t MX example.com
```

### NS query

```bash
host -t NS example.com
```

### Reverse lookup

```bash
host 192.0.2.25
```

It is useful for quick DNS checks.

---

## 102. resolvectl

`resolvectl` is a command-line utility used with systemd-resolved.

### View DNS status

```bash
resolvectl status
```

### Query a domain

```bash
resolvectl query example.com
```

### Flush resolver caches

```bash
sudo resolvectl flush-caches
```

Availability and behaviour depend on the Linux distribution and whether systemd-resolved is being used.

---

## 103. Common DNS errors

### NXDOMAIN

Meaning:

The queried domain name does not exist according to the responding DNS server.

Possible causes:

- Misspelled domain.
- Nonexistent domain.
- Missing DNS record or name.
- Incorrect DNS configuration.

### SERVFAIL

Meaning:

The server could not successfully process the query.

Possible causes:

- DNSSEC validation failure.
- Authoritative server problem.
- Network communication failure.
- Incorrect zone configuration.

### REFUSED

Meaning:

The DNS server refuses to perform the requested operation.

Possible causes:

- Access restrictions.
- Resolver policy.
- Query not permitted.

### NOERROR

Meaning:

The DNS query completed successfully at the protocol level.

Important: NOERROR does not necessarily mean the requested record type was found. A NODATA response can also have NOERROR.

### Common error comparison

| Status | Meaning |
|---|---|
| NOERROR | Query processed successfully |
| NXDOMAIN | Name does not exist |
| SERVFAIL | Server failed to process query |
| REFUSED | Server refused the operation |
| FORMERR | Format error |
| NOTIMP | Operation not implemented |

---

## 104. DNS troubleshooting methodology

Suppose a user reports:

"I cannot access a website."

A good administrator should not immediately assume that DNS is the problem.

Follow a systematic process.

### Step 1: Check connectivity

```bash
ping 1.1.1.1
```

This tests basic IP connectivity, although ping responses may be blocked.

### Step 2: Check DNS resolution

```bash
nslookup example.com
```

### Step 3: Query another resolver

```bash
nslookup example.com 8.8.8.8
```

### Step 4: Inspect record details

```bash
dig example.com
```

### Step 5: Check authoritative information

```bash
dig example.com NS
```

### Step 6: Trace resolution

```bash
dig +trace example.com
```

### Step 7: Check network configuration

Windows:

```cmd
ipconfig /all
```

Linux:

```bash
resolvectl status
```

### Step 8: Investigate cache behaviour

Check and clear relevant DNS caches if appropriate.

### Troubleshooting flowchart

```text
           WEBSITE NOT OPENING
                    |
                    v
             CHECK IP CONNECTIVITY
                    |
             +------+------+
             |             |
           FAIL          SUCCESS
             |             |
             v             v
        NETWORK ISSUE   CHECK DNS
                           |
                     +-----+-----+
                     |           |
                   FAIL        SUCCESS
                     |           |
                     v           v
               DNS PROBLEM   CHECK PORT
                                 |
                           +-----+-----+
                           |           |
                         FAIL        SUCCESS
                           |           |
                           v           v
                     SERVICE OR    CHECK TLS /
                     FIREWALL      APPLICATION
```

---

## 105. Wireshark DNS packet analysis

Wireshark is a network protocol analyser.

It can capture and inspect DNS packets.

### What can be observed?

- Source IP.
- Destination IP.
- Source port.
- Destination port.
- DNS transaction ID.
- Query name.
- Query type.
- Response code.
- TTL.
- Resource records.
- DNS flags.

### DNS display filter

```text
dns
```

### Filter only queries

```text
dns.flags.response == 0
```

### Filter only responses

```text
dns.flags.response == 1
```

### Filter for a specific domain

```text
dns.qry.name == "example.com"
```

### What does a DNS exchange look like?

```text
Packet 1:
Client -> Resolver
DNS Query: example.com A

Packet 2:
Resolver -> Client
DNS Response: example.com A = IP
```

### Practical use

A network engineer can determine whether a DNS query is:

- Being sent.
- Receiving a response.
- Timing out.
- Returning an error.
- Returning unexpected data.

Note that ordinary packet captures may not expose DNS names when encrypted DNS transports are being used.

---

# PART 11 — REAL-WORLD USE CASES

## 106. Website access

This is the most familiar use of DNS.

A user enters a domain name.

DNS resolves the hostname to an appropriate address.

The browser then communicates with the web server.

```text
USER
 |
 v
www.example.com
 |
 v
DNS RESOLUTION
 |
 v
SERVER IP
 |
 v
HTTP / HTTPS
 |
 v
WEBSITE
```

**Application:** Public websites, online banking, news portals and e-commerce platforms.

---

## 107. Email delivery

Email systems use DNS to discover where messages should be delivered.

### Example

A sender wants to email:

`customer@example.com`

The sender's mail server queries:

`example.com MX`

DNS returns the mail exchange information.

The mail server then uses SMTP to deliver the message to the appropriate destination.

```text
SENDER
   |
   v
SENDER MAIL SERVER
   |
   v
DNS MX LOOKUP
   |
   v
RECIPIENT MAIL SERVER
   |
   v
SMTP DELIVERY
```

### Other DNS records involved in email

- MX: Mail routing.
- A/AAAA: Mail server address resolution.
- TXT: SPF, verification and other email-related information.
- DKIM: Public-key information is commonly published using TXT records.
- DMARC: Policy information is commonly published using TXT records.
- PTR: Reverse DNS, often relevant to mail server reputation and validation.

---

## 108. Enterprise networks

Organisations commonly use internal DNS for private applications and infrastructure.

Example:

```text
employee.company.internal
files.company.internal
printer.company.internal
erp.company.internal
```

### Benefits

- Centralised naming.
- Internal application discovery.
- Easier administration.
- Integration with directory services.
- Simplified network management.

### Practical scenario

An employee enters:

`erp.company.internal`

The internal DNS resolver returns the private IP address of the company's ERP system.

---

## 109. Cloud computing

Cloud environments use DNS for service discovery, application routing and infrastructure management.

### Examples

- Cloud-hosted websites.
- API endpoints.
- Load balancers.
- Database service names.
- Container environments.
- Microservices.

### Practical application

An application communicates with:

`api.company.com`

The DNS provider can direct clients towards the relevant cloud-hosted service.

The underlying cloud infrastructure can change without requiring users to remember a new IP address.

---

## 110. Content Delivery Networks

CDNs use distributed infrastructure to deliver content closer to users.

DNS can assist in selecting suitable delivery endpoints.

### Example

A video platform has users in multiple countries.

DNS-based routing can help direct users towards appropriate CDN locations.

Benefits:

- Reduced latency.
- Better content availability.
- Improved scalability.
- Distribution of traffic.

---

## 111. E-commerce applications

DNS supports different components of an online shopping platform.

Example:

```text
shop.example.com
api.example.com
payment.example.com
images.example.com
mail.example.com
```

Each name may refer to a different service.

### Practical application

The main shopping interface, payment application, API and image delivery infrastructure can operate independently while sharing the same domain namespace.

---

## 112. Cybersecurity and threat detection

DNS can be a valuable source of security information.

Security teams analyse DNS activity to identify:

- Connections to suspicious domains.
- Malware command-and-control behaviour.
- Unusual DNS tunnelling.
- Unexpected DNS configuration changes.
- Potential phishing activity.

### Example

An endpoint generates an unusually large number of TXT queries to random-looking subdomains.

A security analyst may investigate whether this is normal application activity or a possible DNS tunnelling attempt.

---

## 113. Internet of Things (IoT)

IoT devices use DNS to discover cloud services and other network endpoints.

Examples:

- Smart cameras.
- Home automation devices.
- Industrial sensors.
- Smart appliances.
- Environmental monitoring systems.

### Practical scenario

A smart camera connects to:

`device-cloud.example.com`

DNS resolves the hostname to the appropriate service endpoint.

The device then communicates using the relevant application protocol.

---

# PART 12 — LIMITATIONS AND FINAL REVISION

## 114. Limitations of DNS

Although DNS is essential, it has several limitations.

### 1. DNS is not instantaneous

Caching can delay the visibility of changes.

### 2. DNS is not inherently encrypted

Traditional DNS over UDP or TCP does not provide transport encryption by itself.

### 3. DNS is not inherently authenticated

Traditional DNS does not cryptographically authenticate answers.

DNSSEC helps address this limitation.

### 4. DNS does not guarantee server availability

A domain can resolve successfully even when its destination server is offline.

### 5. DNS caching can produce stale results

Users may temporarily receive previously cached information.

### 6. DNS can be abused

DNS infrastructure can be misused for:

- Spoofing.
- Cache poisoning.
- Tunnelling.
- Amplification attacks.
- Malicious redirection.

### 7. DNS does not guarantee privacy

Encrypted DNS protects the client-resolver connection but does not prevent the resolver from seeing queries.

### 8. DNS-based load balancing is not always precise

Caching and resolver location can affect routing decisions.

### 9. DNS is dependent on correct configuration

Incorrect records, delegation or zone settings can interrupt access to services.

### 10. DNS is not a complete network security solution

It must work alongside firewalls, endpoint security, TLS, network monitoring and other protective mechanisms.

---

## 115. Important DNS comparisons

### DNS versus DHCP

| DNS | DHCP |
|---|---|
| Domain Name System | Dynamic Host Configuration Protocol |
| Resolves names to DNS information | Assigns network configuration |
| Provides A, AAAA, MX and other records | Can provide IP, subnet mask, gateway and DNS server settings |
| Helps locate services | Helps devices join networks |

**Example:** DHCP gives a laptop an IP address and DNS server configuration. DNS then helps the laptop resolve `example.com`.

### DNS versus ARP

| DNS | ARP |
|---|---|
| Maps domain names to DNS data | Maps IPv4 addresses to link-layer addresses on a local network |
| Operates through DNS infrastructure | Operates on the local network link |
| Can work across the Internet | Used within a local broadcast domain |

ARP is for IPv4. IPv6 uses Neighbor Discovery rather than ARP.

### DNS versus HTTP

| DNS | HTTP |
|---|---|
| Resolves names and provides other DNS information | Transfers web application resources |
| DNS queries and responses | HTTP requests and responses |
| Commonly port 53 | Commonly port 80 or 443 |
| Helps locate a service | Communicates with the service |

### DNS versus URL

DNS resolves the hostname portion of a URL. A URL identifies a resource and may contain additional components such as paths and query parameters.

---

## 116. Common DNS misconceptions

**Misconception 1: There are only 13 physical root servers in the world.**

Correction: There are 13 logical root-server identities, served by many distributed instances.

**Misconception 2: DNS only translates domain names into IP addresses.**

Correction: DNS stores many types of resource records, including MX, NS, TXT, SRV and DNSSEC records.

**Misconception 3: DNS always uses UDP.**

Correction: DNS supports both UDP and TCP, alongside newer encrypted transports.

**Misconception 4: The root server provides the final IP address of every website.**

Correction: Root servers normally provide referrals towards TLD name servers.

**Misconception 5: DNS and DHCP are the same.**

Correction: DHCP provides network configuration; DNS resolves names and provides other naming information.

**Misconception 6: DNSSEC encrypts DNS queries.**

Correction: DNSSEC authenticates DNS data. DoT, DoH and DoQ protect DNS transport.

**Misconception 7: A domain and a zone are identical.**

Correction: A domain is a logical namespace branch; a zone is an administratively managed portion of the namespace.

**Misconception 8: Changing a DNS record updates every computer immediately.**

Correction: Cached information may remain in use until its applicable TTL expires.

---

## 117. Important examination questions

### Beginner-level questions

1. What is DNS?
2. Why is DNS required?
3. What is the purpose of a domain name?
4. What is the DNS hierarchy?
5. What is the root domain?
6. What is a TLD?
7. What is an SLD?
8. What is a subdomain?
9. What is an FQDN?
10. What are the 13 root-server identities?

### Intermediate-level questions

11. Explain the working of DNS with a diagram.
12. What is a recursive resolver?
13. Differentiate between recursive and iterative queries.
14. What is an authoritative name server?
15. Explain DNS zones and domains.
16. What is DNS delegation?
17. What are glue records?
18. Explain DNS caching and TTL.
19. Differentiate between UDP and TCP in DNS.
20. Explain the DNS message format.
21. What are the four DNS message sections?
22. Explain A, AAAA, CNAME, MX, NS and PTR records.
23. What is a zone transfer?
24. Differentiate between AXFR and IXFR.
25. Explain reverse DNS.

### Advanced-level questions

26. Explain DNSSEC and its chain of trust.
27. Differentiate between DNSSEC and DoH.
28. Explain DNS cache poisoning.
29. What is DNS amplification?
30. Explain DNS tunnelling.
31. What is split-horizon DNS?
32. Explain dynamic DNS.
33. What is DNS anycast?
34. How does DNS support CDN infrastructure?
35. Explain EDNS(0).
36. What is DNS message compression?
37. What are negative DNS responses?
38. Explain DNS over TLS, HTTPS and QUIC.
39. How would you troubleshoot a DNS resolution failure?
40. How can Wireshark be used to analyse DNS packets?

---

## 118. Quick revision sheet

| Concept | Remember this |
|---|---|
| DNS | Distributed hierarchical naming system |
| Root | Highest level, represented by `.` |
| Root server system | 13 logical identities, many distributed instances |
| TLD | Domain level immediately below root |
| SLD | Label below TLD |
| Subdomain | Domain below another domain |
| FQDN | Fully qualified domain name |
| Stub resolver | Client-side DNS resolution component |
| Recursive resolver | Obtains answers for clients |
| Authoritative server | Serves authoritative zone information |
| UDP 53 | Traditional DNS transport |
| TCP 53 | DNS TCP transport and zone transfers |
| DoT | DNS over TLS |
| DoH | DNS over HTTPS |
| DoQ | DNS over QUIC |
| A | IPv4 |
| AAAA | IPv6 |
| CNAME | Alias |
| MX | Mail server |
| NS | Name server |
| PTR | Reverse DNS |
| SOA | Zone administrative information |
| TXT | Text data |
| SRV | Service discovery |
| TTL | Cache lifetime |
| AXFR | Full zone transfer |
| IXFR | Incremental zone transfer |
| DNSSEC | Cryptographic authentication of DNS data |
| Anycast | Same IP advertised from multiple locations |
| NXDOMAIN | Name does not exist |
| SERVFAIL | Server failed to process query |
| REFUSED | Server refused the query |

---

## 119. Glossary of important technical keywords

**Authoritative:** Information provided by a server with authority over the relevant DNS zone.

**Cache:** Temporary storage of DNS information.

**Canonical name:** The target name represented by a CNAME record.

**Delegation:** Assignment of responsibility for a subdomain to other authoritative servers.

**DNS query:** A request for a particular name and record type.

**DNS response:** The reply to a DNS query.

**DNSSEC validation:** The process of checking cryptographic signatures and the chain of trust for DNS data.

**Domain namespace:** The hierarchical structure of DNS names.

**FQDN:** A domain name expressed completely within the DNS namespace.

**Glue:** Parent-zone address information used to help resolve delegated name servers.

**Hostname:** A name used to identify a host.

**Iterative resolution:** A process in which the querying resolver follows referrals between DNS servers.

**Negative caching:** Temporary storage of unsuccessful DNS lookup information.

**Recursive resolution:** A process in which a resolver obtains an answer on behalf of a client.

**Resource Record:** A DNS database entry.

**Resolver:** A software component that performs DNS lookup operations.

**Root hints:** Information used by recursive resolvers to locate root name servers.

**TTL:** The permitted caching lifetime of a DNS record.

**Zone:** An administratively managed portion of the DNS namespace.

**Zone transfer:** Replication of DNS zone data between authoritative servers.

---

# PART 13 — RESEARCH REFERENCES AND TECHNICAL DOCUMENTATION

The following references are standards documents and technical publications used to establish the underlying concepts of DNS. RFCs are particularly useful because they specify the protocol behaviour rather than merely describing it at an introductory level.

## A. Foundational DNS standards

1. **RFC 1034 — Domain Names: Concepts and Facilities (1987)**

   Defines DNS architecture, hierarchy, delegation, zones, name servers and resolvers.

   https://www.rfc-editor.org/rfc/rfc1034

2. **RFC 1035 — Domain Names: Implementation and Specification (1987)**

   Defines DNS message format, resource record structure, queries and protocol implementation.

   https://www.rfc-editor.org/rfc/rfc1035

3. **RFC 9499 — DNS Terminology (2024)**

   Provides updated DNS terminology and definitions.

   https://www.rfc-editor.org/rfc/rfc9499

## B. DNS record and caching standards

4. **RFC 2181 — Clarifications to the DNS Specification**

   https://www.rfc-editor.org/rfc/rfc2181

5. **RFC 2308 — Negative Caching of DNS Queries**

   https://www.rfc-editor.org/rfc/rfc2308

6. **RFC 3596 — DNS Extensions to Support IP Version 6**

   https://www.rfc-editor.org/rfc/rfc3596

7. **RFC 2782 — A DNS RR for Specifying the Location of Services (DNS SRV)**

   https://www.rfc-editor.org/rfc/rfc2782

8. **RFC 6891 — Extension Mechanisms for DNS (EDNS(0))**

   https://www.rfc-editor.org/rfc/rfc6891

9. **RFC 4592 — The Role of Wildcards in the Domain Name System**

   https://www.rfc-editor.org/rfc/rfc4592

## C. DNS security standards

10. **RFC 4033 — DNS Security Introduction and Requirements**

    https://www.rfc-editor.org/rfc/rfc4033

11. **RFC 4034 — Resource Records for DNS Security Extensions**

    https://www.rfc-editor.org/rfc/rfc4034

12. **RFC 4035 — Protocol Modifications for DNS Security Extensions**

    https://www.rfc-editor.org/rfc/rfc4035

13. **RFC 7858 — Specification for DNS over Transport Layer Security (DoT)**

    https://www.rfc-editor.org/rfc/rfc7858

14. **RFC 8484 — DNS Queries over HTTPS (DoH)**

    https://www.rfc-editor.org/rfc/rfc8484

15. **RFC 9250 — DNS over Dedicated QUIC Connections (DoQ)**

    https://www.rfc-editor.org/rfc/rfc9250

## D. Official technical organisations

16. **IANA — DNS Parameters**

    Maintains registries for DNS protocol parameters, including record types and protocol flags.

    https://www.iana.org/assignments/dns-parameters

17. **IANA — Root Zone Database**

    Information about top-level domain delegations.

    https://www.iana.org/domains/root/db

18. **Root Server Technical Information**

    https://www.root-servers.org/

19. **ICANN — Internet Corporation for Assigned Names and Numbers**

    Information about domain names, registries, registrars and the DNS ecosystem.

    https://www.icann.org/

20. **NIST — Secure Domain Name System (DNS) Deployment Guide, SP 800-81 Rev. 3**

    A security-focused technical publication covering DNS architecture, deployment and protection.

    https://csrc.nist.gov/pubs/sp/800/81/r3/final

## E. Practical learning and packet analysis

21. **Wireshark Documentation**

    https://www.wireshark.org/docs/

22. **ISC BIND 9 Documentation**

    https://bind9.readthedocs.io/

23. **Google Public DNS Documentation**

    https://developers.google.com/speed/public-dns

24. **Cloudflare Learning Center — DNS**

    https://www.cloudflare.com/learning/dns/what-is-dns/

---

# FINAL CONCEPTUAL SUMMARY

The easiest way to understand DNS is to connect all its components into one working system.

```text
              HUMAN ENTERS DOMAIN
                www.example.com
                       |
                       v
                STUB RESOLVER
                       |
                       v
               RECURSIVE RESOLVER
                       |
                CHECK DNS CACHE
                       |
                +------+------+
                |             |
              FOUND         NOT FOUND
                |             |
                |             v
                |         ROOT SERVER
                |             |
                |             v
                |         TLD SERVER
                |             |
                |             v
                |     AUTHORITATIVE SERVER
                |             |
                |             v
                |         DNS RECORD
                |             |
                +------+------+
                       |
                       v
                 RETURN IP ADDRESS
                       |
                       v
                CLIENT CONNECTS
                       |
                       v
                  WEB SERVER
                       |
                       v
                   WEBSITE
```

**The complete idea:**

DNS provides a distributed, hierarchical mechanism for locating network resources using names rather than requiring users to remember numerical addresses.

The root establishes the top of the hierarchy. TLD servers provide information about registered domains. Authoritative servers provide the actual records for their zones. Recursive resolvers perform the lookup process for clients, and caching reduces the amount of repeated work.

The DNS protocol defines how these systems exchange information through structured queries, responses and resource records. UDP and TCP are traditional DNS transports, while DoT, DoH and DoQ provide encrypted transport options. DNSSEC adds cryptographic authentication of DNS data.

Together, these components make DNS one of the foundational services that allows the modern Internet to operate.

**End of study notes.**