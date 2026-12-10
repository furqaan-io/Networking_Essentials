# HTTPS Protocol — Complete Study Notes

## Table of Contents
1. [Core Overview & Protocol Stack](#1-core-overview--protocol-stack)
2. [Keywords & Core Concepts (2–3 Line Definitions)](#2-keywords--core-concepts-23-line-definitions)
3. [Sub-Concepts & Micro-Mechanisms](#3-sub-concepts--micro-mechanisms)
   - [3.1 Symmetric & Asymmetric Cryptography](#31-symmetric--asymmetric-cryptography)
   - [3.2 Key Exchange, Forward Secrecy & HKDF](#32-key-exchange-forward-secrecy--hkdf)
   - [3.3 TLS 1.2 vs. TLS 1.3 Handshakes](#33-tls-12-vs-tls-13-handshakes)
   - [3.4 Session Resumption & 0-RTT](#34-session-resumption--0-rtt)
   - [3.5 PKI, X.509 Certificates, Trust & Revocation](#35-pki-x509-certificates-trust--revocation)
   - [3.6 SNI, ECH, ALPN & HTTP/2 / HTTP/3](#36-sni-ech-alpn--http2--http3)
4. [Security Guarantees & Transport Defenses](#4-security-guarantees--transport-defenses)
5. [Real-World Use Cases](#5-real-world-use-cases)
6. [Limitations, Edge Cases & Attack Vectors](#6-limitations-edge-cases--attack-vectors)
7. [Visual Representations & Examples](#7-visual-representations--examples)
8. [Standards & References](#8-standards--references)

---

## 1. Core Overview & Protocol Stack

* **HTTPS (Hypertext Transfer Protocol Secure):** HTTPS carries standard HTTP messages inside a TLS encryption layer so requests and responses stay private and tamper-proof. It defaults to port `443` and combines HTTP semantics (RFC 9110) with TLS transport security.
* **HTTP Over TLS, Not a Separate App Protocol:** HTTPS does not invent a new web language; HTTP methods (`GET`, `POST`, `PUT`, `DELETE`), headers, and status codes (`200`, `301`, `404`, `500`) work identically once inside the encrypted tunnel. Instead, TLS protects the channel beneath HTTP.
* **TCP/TLS vs. QUIC/HTTP3 Stack:** Classic HTTPS (HTTP/1.1 and HTTP/2) runs TLS over TCP on port `443`. Modern HTTP/3 runs over QUIC on UDP port `443`, weaving TLS 1.3 directly into the transport handshake for faster setup and fewer stalls on packet loss.
* **TLS Record Layer:** After the handshake finishes, TLS splits HTTP bytes into framed records such as `Application Data` (type `23` / `0x17`). Each record includes a header, encrypted data, and an authentication tag checked before HTTP reads the payload.

---

## 2. Keywords & Core Concepts (2–3 Line Definitions)

* **TLS (Transport Layer Security):** The cryptographic protocol that secures network connections by providing encryption, integrity checks, and server authentication. TLS 1.3 (RFC 8446) is the modern standard, while TLS 1.2 remains common on older systems.
* **SSL (Secure Sockets Layer):** An older encryption protocol that preceded TLS before being replaced by it. SSL 2.0 and SSL 3.0 have severe vulnerabilities and are deprecated, though people still casually call TLS certificates "SSL certificates."
* **Confidentiality:** Confidentiality keeps message contents unreadable to outsiders who capture packets on Wi-Fi, cellular, or ISP networks. It protects passwords, session cookies, tokens, and personal data from eavesdropping.
* **Integrity:** Integrity guarantees that data was not altered, dropped, or injected while traveling across the network. If a packet is modified in transit, cryptographic checks fail and the receiver rejects the data.
* **Authentication:** Authentication proves that the client is talking to the genuine server for the target domain rather than an impostor. It relies on digital certificates signed by trusted authorities and checked against the hostname.
* **Symmetric Encryption:** Symmetric encryption uses a single shared secret key to both encrypt and decrypt data. Because it runs much faster than asymmetric math, it is used for bulk data transfer after the handshake.
* **Asymmetric Encryption:** Asymmetric encryption uses a public key (shared openly) and a private key (kept secret by the owner). It is slower than symmetric ciphers and is used for digital signatures, identity verification, and key agreement.
* **Cipher Suite:** A cipher suite defines the set of cryptographic algorithms agreed upon for a secure connection. In TLS 1.3, cipher suites specify the symmetric cipher and hash algorithm (for example, `TLS_AES_256_GCM_SHA384`).
* **AEAD (Authenticated Encryption with Associated Data):** AEAD is a cipher mode (such as AES-GCM or ChaCha20-Poly1305) that encrypts data and computes an integrity tag together. It protects both encrypted payloads and unencrypted associated metadata against tampering.
* **PFS (Perfect Forward Secrecy):** PFS ensures that stealing a server's long-term private key later cannot decrypt past recorded traffic. Each session generates short-lived ephemeral keys that are discarded when the connection closes.
* **PKI (Public Key Infrastructure):** PKI is the framework of digital certificates, Certificate Authorities, trust stores, and validation rules that establishes web identity. It lets a client verify an unfamiliar server using pre-trusted root authorities.
* **CA (Certificate Authority):** A CA is a trusted issuer that checks domain or identity control and signs digital certificates. Operating systems and browsers store trusted Root CA certificates in a Trust Store to verify chains.
* **MitM (Man-in-the-Middle):** A MitM attack occurs when an attacker sits between client and server and tries to read, inject, or alter traffic. Proper certificate validation and encryption stop an active MitM from impersonating the target site.

---

## 3. Sub-Concepts & Micro-Mechanisms

### 3.1 Symmetric & Asymmetric Cryptography
* **Block & Stream Ciphers:** Symmetric encryption relies on block ciphers (like AES, processing fixed-size blocks) or stream ciphers (like ChaCha20, generating a keystream). Modern HTTPS pairs these ciphers with authenticated modes to guarantee both secrecy and tamper detection.
* **Nonce (Number Used Once):** A nonce is a unique per-record value combined with the symmetric key so identical plaintexts produce different ciphertexts. Reusing a nonce with the same key in AES-GCM or ChaCha20-Poly1305 can break confidentiality and authenticity.
* **Authentication Tag:** An AEAD cipher produces an integrity tag over ciphertext and unencrypted associated data. During decryption, the receiver recomputes the tag; even a one-bit flip causes verification to fail.
* **RSA vs. Elliptic Curve (ECDSA / Ed25519):** Servers sign handshake proofs using algorithms such as ECDSA or RSA. Elliptic-curve keys provide strong security with much smaller keys and faster signatures than traditional RSA keys.

### 3.2 Key Exchange, Forward Secrecy & HKDF
* **Ephemeral Diffie-Hellman (ECDHE / X25519):** Both peers generate temporary private numbers for one session and exchange public shares. Elliptic-curve math lets both sides compute the exact same shared secret without sending the secret across the wire.
* **Why Ephemeral Beats Static Key Exchange:** Older static RSA key exchange allowed anyone who later stole the server's private key to decrypt recorded sessions. Ephemeral key exchange deletes temporary secrets after the session, preserving forward secrecy.
* **HKDF Key Schedule:** TLS 1.3 runs shared secrets and handshake transcript hashes through HKDF (HMAC-based Extract-and-Expand Key Derivation Function). It derives separate keys for handshake traffic, client-to-server data, and server-to-client data.

### 3.3 TLS 1.2 vs. TLS 1.3 Handshakes
* **TLS 1.2 Handshake:** After the TCP three-way handshake (`SYN`, `SYN-ACK`, `ACK`), peers exchange `ClientHello`, `ServerHello`, certificate/key-exchange messages, `ChangeCipherSpec`, and `Finished`. It typically takes up to two round-trip times (RTTs) after TCP before encrypted HTTP begins.
* **TLS 1.3 Handshake:** TLS 1.3 completes the full handshake in a single round-trip time (1-RTT) after transport setup. The client sends `ClientHello` plus a guessed `KeyShare` immediately, letting the server respond with its parameters and signature proof in one flight.
* **Encrypted Handshake & Removed Ciphers:** In TLS 1.3, handshake messages after `ServerHello` are encrypted to hide certificate details from passive sniffers. TLS 1.3 also removes weak legacy options like static RSA key exchange, SHA-1, RC4, and CBC padding.

### 3.4 Session Resumption & 0-RTT
* **Session Tickets & PSK (Pre-Shared Key):** Servers can issue session tickets or establish PSKs so returning clients reconnect faster. A returning client presents its ticket/PSK to derive keys without repeating a full certificate handshake.
* **0-RTT (`early_data`) Mechanism:** In TLS 1.3, a client holding a valid PSK can send encrypted HTTP data (`early_data`) inside the very first `ClientHello` flight. This cuts connection latency to zero extra round-trips on repeat visits.
* **0-RTT Replay Risk:** Because `early_data` is sent before fresh connection liveness is verified, an attacker on the network can capture and replay that first packet. Therefore, 0-RTT should only carry idempotent requests (such as `GET`) and never state-changing actions like payments.

### 3.5 PKI, X.509 Certificates, Trust & Revocation
* **X.509 Certificate Structure:** An X.509 certificate binds a public key to an identity and includes the `Issuer`, validity dates (`Not Before` and `Not After`), public key details, and CA signature. Extensions inside the certificate define allowed usages and subject names.
* **SAN (Subject Alternative Name) vs. CN:** Modern clients match hostnames against the certificate's **SAN** field rather than the legacy `Common Name (CN)`. A single certificate can cover multiple domains or wildcard SAN entries (such as `*.example.com`).
* **Chain of Trust & Trust Store:** The client checks that the server's leaf certificate chains through intermediate CAs up to a Root CA in its local Trust Store. Each signature, date range, and constraint along the chain must pass verification.
* **Certificate Lifetimes & Automation:** Under CA/Browser Forum Ballot SC-081v3, maximum public TLS certificate validity dropped from 398 days to **200 days** on March 15, 2026, with reductions to **100 days** in March 2027 and **47 days** in March 2029. Shorter lifetimes shrink exposure windows if a key leaks, making automated renewal via ACME (RFC 8555) critical.
* **CRL, OCSP & OCSP Stapling:** CRLs and OCSP check whether a certificate was revoked before expiry, while **OCSP Stapling** lets the server attach a fresh, CA-signed status proof during the TLS handshake. Stapling avoids extra client lookups to the CA and protects user privacy.
* **CT (Certificate Transparency):** CT requires CAs to log issued certificates in public, append-only logs (RFC 9162). Browsers verify Signed Certificate Timestamps (SCTs) to detect rogue or misissued certificates early.

### 3.6 SNI, ECH, ALPN & HTTP/2 / HTTP/3
* **SNI (Server Name Indication):** Because many domains share one IP address, the server needs the requested hostname before choosing a certificate. SNI sends the target domain inside the TLS `ClientHello` extension.
* **ECH (Encrypted Client Hello — RFC 9849):** Plaintext SNI lets network observers see which domain name you are connecting to. ECH encrypts the inner `ClientHello` (including SNI) using a DNS-published key while showing only a public outer name.
* **ALPN (Application-Layer Protocol Negotiation):** ALPN (RFC 7301) negotiates the application protocol—such as `h2` (HTTP/2) or `http/1.1`—inside the TLS handshake. This saves an extra round-trip after the handshake finishes.
* **HTTP/2 & HTTP/3:** HTTP/2 runs over TLS and TCP, adding multiplexed streams and HPACK header compression on one connection. HTTP/3 runs HTTP over QUIC (UDP) with TLS 1.3 integrated, avoiding TCP head-of-line blocking when packets drop.

---

## 4. Security Guarantees & Transport Defenses

* **End-to-End Protection Goal:** HTTPS aims to keep HTTP data confidential, authentic, and unmodified from client to origin server. Any intermediate hop that terminates TLS creates a trust boundary that must be secured.
* **HSTS (HTTP Strict Transport Security — RFC 6797):** The `Strict-Transport-Security` response header tells browsers to use HTTPS automatically for a domain and block plain HTTP access. It prevents SSL-stripping downgrade attacks after the first visit.
* **CAA (Certificate Authority Authorization — RFC 8659):** A DNS `CAA` record declares which CAs are allowed to issue certificates for a domain. CAs check this record before issuing so unauthorized CAs cannot issue certificates for the domain.
* **mTLS (Mutual TLS):** In standard HTTPS, only the server proves its identity with a certificate; in mTLS, the client also presents a certificate. Organizations use mTLS for zero-trust service-to-service APIs and high-security client access.

---

## 5. Real-World Use Cases

* **Logins, Sessions & Account Security:** HTTPS encrypts passwords, session cookies, and API tokens so eavesdroppers on public Wi-Fi cannot hijack accounts. Setting the `Secure` cookie flag ensures browsers only transmit sensitive cookies over HTTPS.
* **Payments & Regulated Data:** Online checkouts, banking apps, healthcare portals, and financial APIs rely on HTTPS for secrecy and tamper resistance. Strong TLS also supports compliance standards such as PCI-DSS.
* **APIs, Mobile Apps & Microservices:** Mobile clients and distributed microservices use HTTPS to authenticate endpoints and protect JSON/gRPC payloads. Internal service meshes often layer mTLS on top for strict service identity verification.
* **Browser Secure Contexts & Web APIs:** Browsers treat `https://` pages as Secure Contexts and restrict powerful features to them. Geolocation, camera/microphone access, Service Workers, and WebCrypto require HTTPS.
* **Blocking Middlebox Tampering:** HTTPS prevents ISPs, Wi-Fi captive portals, or compromised routers from injecting ads or altering scripts in transit. It also avoids browser "Not Secure" warnings and supports search rankings.

---

## 6. Limitations, Edge Cases & Attack Vectors

* **HTTPS Does Not Mean "Safe" or Legitimate:** HTTPS only proves encryption and domain name matching, not that the site owner is trustworthy. Phishing and malware sites can obtain valid HTTPS certificates too.
* **Metadata Still Leaks:** Observers can still see IP addresses, port numbers, packet sizes, and traffic timing even when HTTP payloads are encrypted. Unless ECH and encrypted DNS are used, DNS lookups and SNI hostnames can also be observed.
* **TLS Termination & Unencrypted Backhaul:** Load balancers, CDNs, and reverse proxies often decrypt TLS at the edge. If the connection between a proxy and origin server uses plain HTTP, traffic on that internal hop is exposed.
* **Enterprise TLS Inspection:** Corporate proxies and security appliances sometimes intercept TLS using a custom root CA installed on managed devices. While used for malware and policy scanning, it creates a local MitM trust point.
* **Downgrade & SSL Stripping:** Supporting outdated TLS/SSL versions or weak ciphers exposes connections to downgrade or cipher attacks. In SSL stripping, an attacker intercepts an initial `http://` request before HTTPS starts and keeps the user on plain HTTP.
* **Compression Side Channels (e.g., BREACH):** Combining compression with secret tokens in responses can leak information through ciphertext length changes. Attackers can measure length shifts across probes to guess secret values.
* **Expired or Misconfigured Certificates:** Expired certificates, wrong SANs, or missing intermediate certificates trigger browser security errors. Shorter certificate lifespans require reliable automation so renewals do not fail and cause outages.

---

## 7. Visual Representations & Examples

### Visual 1: HTTPS Layering Diagram (TCP vs. QUIC)
```text
+-------------------------------------------------------+
|              HTTP Semantics (RFC 9110)                |
|        GET / POST / Headers / Cookies / Status        |
+---------------------------+---------------------------+
|   HTTP/1.1 & HTTP/2       |         HTTP/3            |
|   TLS 1.2 / TLS 1.3       |     QUIC + TLS 1.3        |
+---------------------------+---------------------------+
|         TCP (Port 443)    |       UDP (Port 443)      |
+---------------------------+---------------------------+
|                  IP (IPv4 / IPv6)                     |
+-------------------------------------------------------+
Visual 2: TLS 1.3 Handshake Flow (1-RTT)sequenceDiagram
    autonumber
    participant C as Client (Browser)
    participant S as Server (Web/API)
    C->>S: ClientHello + KeyShare (ECDH/X25519) + SNI + ALPN
    S->>C: ServerHello + KeyShare + Encrypted Extensions + Cert + CertificateVerify + Finished
    C->>S: Verify Cert & Signature + Derive Keys + Finished + Encrypted HTTP Request
    S->>C: Encrypted HTTP Response
Visual 3: PKI Chain of Trust & Validation Flowchart
flowchart TD
    A[Server Presents Leaf Cert + Intermediates] --> B{Hostname Matches SAN?}
    B -- No --> X[Reject: Name Mismatch Error]
    B -- Yes --> C{Valid Dates & Not Expired?}
    C -- No --> X2[Reject: Expired/Not-Yet-Valid Error]
    C -- Yes --> D{Traces to Root CA in Trust Store?}
    D -- No --> X3[Reject: Untrusted Issuer Error]
    D -- Yes --> E{Revocation / OCSP Stapling & CT OK?}
    E -- No --> X4[Reject: Revoked / CT Policy Error]
    E -- Yes --> G[Accept Identity & Derive Session Keys]
Visual 4: Public Certificate Lifetime Schedule (CA/B Forum SC-081v3)
Before 15 Mar 2026 : [============== 398 days ==============]
From   15 Mar 2026 : [======= 200 days =======]              (Active)
From   15 Mar 2027 : [=== 100 days ===]                      (Scheduled)
From   15 Mar 2029 : [= 47 days =]                           (Scheduled)
Visual 5: Practical Examples Combined (Request Flow, OpenSSL Check, HSTS & CAA)
[1. End-to-End Request Flow]
Browser --(DNS lookup)--> IP --(TCP/443 + TLS 1.3 + SNI + ALPN h2)--> Server
Browser <--(Cert Chain + OCSP Staple + Encrypted 200 OK)-- Server

[2. Inspect Live TLS Connection with OpenSSL]
$ openssl s_client -connect example.com:443 -servername example.com -alpn h2
  -> Shows negotiated TLS version (e.g., TLSv1.3), cipher suite, ALPN (h2), and chain verification status.

[3. Enforce HTTPS with HSTS Header]
HTTP/1.1 200 OK
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
  -> Instructs browser to force HTTPS for 1 year across subdomains and allows HSTS preload inclusion.

[4. Restrict Authorized CAs via DNS CAA Record]
example.com.   IN CAA 0 issue "letsencrypt.org"
  -> Tells compliant CAs that only letsencrypt.org is authorized to issue standard certificates for example.com.
  8. Standards & References
RFC 9110: HTTP Semantics — Defines HTTP semantics and how the https URI scheme operates (IETF).

RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3 — Defines the TLS 1.3 handshake, key schedule, and record layer (IETF).

RFC 5280: Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List (CRL) Profile — Defines X.509 certificate structure and path validation (IETF).

RFC 6797: HTTP Strict Transport Security (HSTS) — Defines the Strict-Transport-Security header and downgrade protection behavior (IETF).

RFC 7301: Application-Layer Protocol Negotiation (ALPN) — Defines negotiating application protocols like h2 inside the TLS handshake (IETF).

RFC 8555: Automatic Certificate Management Environment (ACME) — Defines automated certificate issuance, validation, and renewal (IETF).

RFC 8659: DNS Certification Authority Authorization (CAA) — Defines DNS CAA records for restricting certificate issuance to approved CAs (IETF).

RFC 9114: HTTP/3 — Defines HTTP semantics over QUIC and TLS 1.3 (IETF).

RFC 9162: Certificate Transparency Version 2.0 — Defines public append-only certificate logs and SCT verification (IETF).

RFC 9849: TLS Encrypted Client Hello (ECH) — Defines encrypting ClientHello parameters such as SNI to protect client privacy (IETF).

CA/Browser Forum: Baseline Requirements for the Issuance and Management of Publicly-Trusted TLS Server Certificates (including Ballot SC-081v3) — Sets baseline requirements and validity schedules for publicly trusted TLS certificates.